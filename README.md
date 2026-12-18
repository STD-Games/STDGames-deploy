# STDGames deployment

Two Docker stacks, usually on two machines, each reachable only over HTTPS:

| Stack | Folder | Runs | Clients use it for |
| --- | --- | --- | --- |
| **Main host** | `main/` | Caddy + **stdgames-server** | game metadata, images, configs (`STDG_SERVER`), the **admin panel** at `/admin/` |
| **Games host** | `games/` | Caddy + **gamefetch** (+ optional **gamefs**) | game downloads, sshfs; it has the disks and the bandwidth |

```
launcher ──HTTPS──► main host  (configs, metadata, images)
launcher ──HTTPS──► games host (downloads; address from the server's defaults/global.toml)
admin    ──HTTPS──► main host /admin/ ──HTTPS + admin key──► games host /admin/v1/
admin    ──HTTPS (upload ticket)─────────────────────────► games host (game files go straight there)
```

In each stack Caddy is the only container with published ports (80, 443).
The Rust servers speak plain HTTP on the stack's private Docker network only.

`single-host/` runs everything behind one Caddy on one machine (gamefetch under
`/fetch/`): handy for tests and small setups.

## Install the games host

```sh
cd games
cp .env.example .env
docker compose run --rm gamefetch admin-key   # prints a key: GAMEFETCH_ADMIN_KEY
$EDITOR .env      # STDG_DOMAIN, STDG_TLS, GAMEFETCH_ADMIN_KEY, GAMEFETCH_ADMIN_ORIGIN, STDG_ALLOWED_IP, STDG_GAMES_DIR
mkdir -p games && sudo chown 10001 games      # STDG_GAMES_DIR, writable by gamefetch
docker compose up -d                          # add --profile gamefs for sshfs
curl https://dl.example.org/healthz           # ok
```

## Who may download

Players need no token, password or key: the games host checks their IP address.
`STDG_ALLOWED_IP` in its `.env` lists the IPs and CIDRs allowed, for both
gamefetch (downloads) and gamefs (sshfs). `*` allows everyone.

```sh
$EDITOR .env             # STDG_ALLOWED_IP=198.51.100.0/24 203.0.113.7
docker compose up -d     # add --profile gamefs if you use it
```

- Everyone behind an allowed address (a school, a home router) gets in.
- A refused launcher shows the address to add; so does
  `docker compose logs gamefetch`.
- Use the address the games host sees. With rootless Docker, or IPv6 clients on
  an IPv4-only Docker network, that is Docker's own gateway (`172.…`) for
  everyone: don't allow it, fix the network (IPv4 only, or IPv6 enabled in
  Docker).
- The admin panel's uploads and API keep their own key and tickets, and are
  not limited to these addresses.

## Install the main host

```sh
cd main
cp .env.example .env
$EDITOR .env      # STDG_DOMAIN, STDG_TLS, IGDB_*, STEAM_KEY,
                  # STDG_GAMEFETCH_URL=https://<games host>, STDG_GAMEFETCH_ADMIN_KEY=<same key>
docker compose up -d
docker compose exec server stdgames-server admin add --name me   # first admin, asks a password
curl https://stdgames.example.org/healthz     # ok
```

Then open `https://stdgames.example.org/admin/` and log in. The panel has no
default account. It stays off (404) until the first `admin add`.

Point launchers at the games host: in the server's `defaults/global.toml`
(editable in the panel, under Configs), set
`[download] server = "https://dl.example.org"`.

`docker compose build` builds the images from the sibling checkouts
(`../../server`, `../../gamefetch`, `../../Gamefs`) instead of pulling them
from `ghcr.io/std-games/`.

## Admin panel

- **Games:** every `games/*.toml` with its cover. Clicking a game opens it in a
  TOML editor. Each save is checked, and older versions can be restored.
- **Configs:** the other files (`defaults/`, `emulators/`, `clients/`), using
  the same editor.
- **Builds:** for a game, you can:
  - upload a folder from the browser (resumable, sent straight to the games
    host);
  - or pick a folder you copied into `STDG_GAMES_DIR` with rsync (better for
    huge games);
  - then publish it, or clean old versions.

Security in short:
- accounts are created by CLI only and passwords are hashed with Argon2;
- cookies are `Secure`, `HttpOnly` and `SameSite=Strict`, and requests are
  checked against forgery (CSRF);
- logins are rate-limited, and the pages run under a strict CSP.

The browser never sees the admin key: uploads use short-lived tickets signed
for one upload. To restrict who can reach the panel, set `STDG_ADMIN_ALLOW`
(main host) and `STDG_ADMIN_FROM` (games host, the main host's IP).

See `server/docs/admin.md` and `gamefetch/docs/api.md` for details.

The CLI still works on the games host:

```sh
docker compose exec gamefetch gamefetch publish --game repo --version 2026-12-09 /data/import/REPO
```

## TLS modes

| `STDG_TLS` | For | Certificates |
| --- | --- | --- |
| `acme` (default) | a public domain pointing at the machine, ports 80 and 443 open | Let's Encrypt, renewed by Caddy |
| `internal` | a LAN, or no domain | Caddy's own CA; clients need its root certificate |

In `internal` mode, copy the root certificate out after the first start:

```sh
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt .
chmod 644 root.crt   # Caddy writes it owner-only; the server container runs as uid 10001
```

- **Launchers:** `STDG_SERVER_CA=root.crt` for the main host, and
  `[download] ca_file` for the games host.
- **Main host trusting a LAN games host:** copy the games host's `root.crt` to
  `main/certs/games-root.crt` and set
  `STDG_GAMEFETCH_CA=/certs/games-root.crt`.

The root stays the same as long as the `caddy_data` volume is kept.

## Settings

Each `.env.example` lists every setting with comments. The main ones:

| Stack | Variable | What |
| --- | --- | --- |
| both | `STDG_DOMAIN`, `STDG_TLS`, `STDG_ACME_EMAIL` | name and certificates |
| both | `STDG_HTTP_PORT`, `STDG_HTTPS_PORT` | host ports, when 80/443 are taken (tests only: ACME needs 80/443) |
| main | `IGDB_ID`, `IGDB_SECRET`, `STEAM_KEY`, `STDG_SERVER_LANG` | metadata |
| main | `STDG_GAMEFETCH_URL`, `STDG_GAMEFETCH_ADMIN_KEY`, `STDG_GAMEFETCH_CA` | panel → games host |
| main | `STDG_ADMIN_ALLOW` | IPs/CIDRs allowed on `/admin` (default: all) |
| games | `GAMEFETCH_ADMIN_KEY` | turns gamefetch's admin API on |
| games | `GAMEFETCH_ADMIN_ORIGIN` | the main host's `https://` origin (browser uploads) |
| games | `STDG_ADMIN_FROM` | IPs allowed on gamefetch's admin API (default: all) |
| games | `STDG_ALLOWED_IP` | players' IPs/CIDRs, for downloads and sshfs (required) |
| games | `STDG_GAMES_DIR` | game folders: uploads, rsync, gamefs share |

## Backups

Named Docker volumes, prefixed `stdgames-main_` or `stdgames-games_`:

| Volume | Holds |
| --- | --- |
| `caddy_data` | certificates, ACME account, the LAN root CA |
| `server_config`, `server_history` | launcher configs and their old versions |
| `server_admin` | admin accounts |
| `server_resources` | metadata and image cache (can be re-fetched) |
| `gamefetch_library` | published games |
| `gamefs_*` | SSH host keys, the admin's authorized keys |

Plus the `STDG_GAMES_DIR` host folder. To back up a volume:

```sh
docker run --rm -v stdgames-games_gamefetch_library:/v:ro -v "$PWD":/out debian:trixie-slim \
  tar -C /v -czf /out/gamefetch_library.tgz .
```

## Updating

```sh
docker compose pull && docker compose up -d
```

`latest` is the newest build of each repo's main branch: its CI publishes the
image on every push. To stay on one version, set the `STDG_*_IMAGE` variables
in `.env` to a `:vX.Y.Z` or `:sha-<commit>` tag.
