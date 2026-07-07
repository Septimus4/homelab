# applications stack — Nextcloud + EuroOffice + Paperless

Migrates the NAS's Portainer stack **`applications`** (compose id 8) into a Komodo
GitOps stack, then exposes Nextcloud at **`nextcloud.boredlabs.co`** and turns on
the sharing / office / SFTP features.

- **Runs on:** the NAS (`192.168.50.3`), a Komodo server.
- **Delivery:** Komodo **Git-mode** from `github.com/Septimus4/homelab`
  (the NAS has no `/repo` checkout like host `.2`).
- **Data:** host **bind mounts** on the NAS (see the map at the bottom). The
  migration is data-safe because this compose reuses those exact paths.
- **What I already verified (2026-07-07):** apps `comments`, `files_versions`,
  `groupfolders`, `systemtags`, `files_external` are installed; `spreed` (Talk)
  and the `onlyoffice` connector are **not**; `overwriteprotocol`/`overwritehost`
  are unset; Paperless DB was on `postgres:latest` (18.4) → pinned to `postgres:18`.

> ⚠️ Never run the Portainer copy and the Komodo copy at the same time — they share
> Postgres data dirs and host ports (8010/8020/8021). The cutover **removes** the
> old containers first (data lives in the binds, so this is safe + reversible).

---

## Phase A — Register as a Komodo Git-mode stack  *(Komodo UI, no downtime)*

1. **Git provider:** Komodo → *Settings → Git Providers* → ensure `github.com`
   with an account/token that can read `Septimus4/homelab` (needed if private, and
   avoids rate limits if public).
2. **Extract current secrets** — SSH to the NAS and run:
   ```sh
   docker inspect nextcloud nextcloud-db eurooffice-documentserver \
     applications-db-1 applications-webserver-1 \
     --format '{{range .Config.Env}}{{println .}}{{end}}' \
     | grep -E 'POSTGRES_PASSWORD|DBPASS|SECRET_KEY|ADMIN_PASSWORD|JWT_SECRET'
   ```
   Map them onto the keys in `.env.example`
   (`PAPERLESS_DBPASS` → `PAPERLESS_DB_PASSWORD`, etc.).
3. **Create the Stack** in Komodo:
   - Server = the NAS server.
   - Source = **Git**, repo `Septimus4/homelab`, branch `master`,
     run directory `stacks/nas-applications`, file `compose.yaml`.
   - Environment = paste the keys/values from step 2.
   - **Do not deploy yet.**

## Phase B — Data-safe cutover  *(brief downtime for these apps)*

1. **Back up the databases** (belt-and-suspenders; data dirs are already on disk):
   ```sh
   docker exec nextcloud-db pg_dump -U nextcloud nextcloud > ~/nc-$(date +%F).sql
   docker exec applications-db-1 pg_dump -U paperless paperless > ~/paperless-$(date +%F).sql
   ```
2. **Stop + remove the Portainer containers** (data persists in the binds; Portainer
   can recreate them for rollback):
   ```sh
   docker rm -f nextcloud eurooffice-documentserver nextcloud-db nextcloud-redis \
     applications-webserver-1 applications-db-1 applications-broker-1
   ```
3. **Deploy** the `applications` stack in Komodo (pulls images, `compose up -d`).
4. **Verify:**
   ```sh
   docker ps --format '{{.Names}}\t{{.Status}}'          # 7 containers up
   docker exec -u www-data nextcloud php occ status      # installed: true, no errors
   curl -sI http://192.168.50.3:8020 | head -1           # 302 -> login
   curl -sI http://192.168.50.3:8010 | head -1           # paperless 200/302
   ```
   Log into Nextcloud on the LAN and confirm files/users are intact.

## Phase C — Expose `nextcloud.boredlabs.co`  *(no new port-forward needed)*

`443 → .2` is already forwarded on MikroTik (shared with the other public sites),
so only DNS + the Traefik file-config are required.

1. **Nextcloud overwrite/proxy config** (idempotent; run on the NAS):
   ```sh
   nc(){ docker exec -u www-data nextcloud php occ "$@"; }
   nc config:system:set overwritehost --value=nextcloud.boredlabs.co
   nc config:system:set overwriteprotocol --value=https
   nc config:system:set overwrite.cli.url --value=https://nextcloud.boredlabs.co
   nc config:system:set trusted_proxies 0 --value=192.168.50.2
   nc config:system:set trusted_proxies 1 --value=172.16.0.0/12
   # (nextcloud.boredlabs.co is already in trusted_domains)
   ```
2. **Traefik file-config** — on host `.2` (see header of `traefik-dynamic/nextcloud.yml`):
   ```sh
   docker run --rm -v infra_traefik_dynamic:/d -v "$REPO":/r:ro \
     alpine cp /r/stacks/nas-applications/traefik-dynamic/nextcloud.yml /d/nextcloud.yml
   ```
   Traefik hot-reloads. Requests a `le` (Let's Encrypt) cert automatically.
3. **DNS:** OVH → add `nextcloud.boredlabs.co` pointing at your WAN IP (same target
   as `tak.boredlabs.co`). AdGuard → add a rewrite `nextcloud.boredlabs.co → 192.168.50.2`
   so LAN clients hit Traefik (mirrors `komodo.boredlabs.co`).
4. **Verify:** `https://nextcloud.boredlabs.co` loads externally; the Nextcloud
   *Administration → Overview* security check is clean.

## Phase D — Turn on sharing / office / forum / SFTP

Run `nc(){ docker exec -u www-data nextcloud php occ "$@"; }` first.

- **Public up/download links:** *Admin → Sharing* → enable share API, allow public
  uploads (File Drop), enforce password + set a default expiry on public links.
- **Themes/organization:** already have `groupfolders` + `systemtags` — create themed
  Group folders with per-group ACLs, and use Collaborative Tags. (Versioning is on.)
- **Forum layer (Talk):** `nc app:install spreed && nc app:enable spreed`
  (optionally `deck`, `forms`). Per-file `comments` is already enabled.
- **Office editing:** `nc app:install onlyoffice && nc app:enable onlyoffice`, then
  point it at the EuroOffice server and set the JWT:
  ```sh
  nc config:app:set onlyoffice jwt_secret --value="$EUROOFFICE_JWT_SECRET"
  nc config:app:set onlyoffice DocumentServerInternalUrl --value="http://eurooffice/"
  nc config:app:set onlyoffice StorageUrl --value="http://nextcloud/"
  ```
  For **external** users to edit, the doc server's browser-facing URL must also be
  public — front `eurooffice` (`:8021`) at e.g. `office.boredlabs.co` with a second
  Traefik file-config (copy `nextcloud.yml`, swap host + `url: http://192.168.50.3:8021`),
  then `nc config:app:set onlyoffice DocumentServerUrl --value="https://office.boredlabs.co/"`.
- **SFTP (same files):** enable SSH/SFTP in UGOS, create a NAS shared folder for
  external drops, then in Nextcloud *Admin → External storage* add it as a **Local**
  mount (the `files_external` app is installed) so web + SFTP see one tree.

---

## Rollback
1. Komodo → stack **Down** (removes the new containers; binds/data untouched).
2. Portainer → *Stacks → applications → Deploy/Up* (recreates the originals on the
   same data).
3. If exposure was applied: delete `nextcloud.yml` from the `infra_traefik_dynamic`
   volume and revert the `occ` overwrite settings.

## Bind-mount data map (NAS)
| Service | Host path | Container path |
|---|---|---|
| nextcloud | `/volume1/compose-r1/nextcloud/{html,custom_apps,config,themes,data}` | `/var/www/html[/…]` |
| nextcloud | `/volume2/compose/nextcloud/tmp` | `/tmp` |
| nc-db | `/volume1/compose-r1/nextcloud/postgres` | `/var/lib/postgresql/data` |
| nc-redis | `/volume1/compose-r1/nextcloud/redis` | `/data` |
| eurooffice | `/volume1/compose-r1/eurooffice/data` · `/volume2/compose/eurooffice/{logs,lib}` | `…/Data` · `/var/log/onlyoffice` · `/var/lib/onlyoffice` |
| paperless db | `/volume1/compose-r1/paperless-ngx/postgres` | `/var/lib/postgresql` |
| paperless web | `/volume1/compose-r1/paperless-ngx/{data,media}` · `/volume2/compose/paperless-ngx/{export,consume}` | `/usr/src/paperless/…` |
| paperless broker | `/volume2/compose/paperless-ngx/redis` | `/data` |
