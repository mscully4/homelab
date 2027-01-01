# Movies and TV: Prowlarr, Radarr, Sonarr

How the movie and TV automation in the `torrents` stack is set up, and how to
rebuild it from nothing. Written 2026-12-31 from the live configuration.

## How it fits together

```
Radarr (movies) ─┐                        ┌─> qBittorrent ──(VPN)──> /mnt/nas/downloads/complete/{movies,tv}
                 ├─> Prowlarr (indexers) ─┤                                   │
Sonarr (TV) ─────┘                        │                                   │ hardlink on import
                                          │                                   ▼
                                          └──────────────────────> /mnt/nas/movies, /mnt/nas/tv ──> Plex
```

- **Prowlarr** holds the indexers and pushes them to Radarr and Sonarr.
- **Radarr / Sonarr** decide what to grab, send it to qBittorrent, then import
  the finished files into the Plex library folders.
- **qBittorrent** runs inside **gluetun** (`network_mode: service:gluetun`), so
  all torrent traffic goes over the VPN. If gluetun stops, qBittorrent loses its
  network.
- Imports are **hardlinks**, not copies: a seeding torrent and its Plex copy
  share one set of disk blocks. This only works because the downloads and the
  libraries are on the same filesystem (`/dev/sdc1` at `/mnt/nas`) and the apps
  see them through a single mount (`/mnt/nas:/data`).

| App | Port | URL at home | Container name | Config dir (gitignored) |
|---|---|---|---|---|
| Prowlarr | 9696 | http://ubuntu-server-1.lan:9696 | `torrents_prowlarr` | `torrents/prowlarr/config/` |
| Radarr | 7878 | http://ubuntu-server-1.lan:7878 | `torrents_radarr` | `torrents/radarr/config/` |
| Sonarr | 8989 | http://ubuntu-server-1.lan:8989 | `torrents_sonarr` | `torrents/sonarr/config/` |
| qBittorrent | 8080 | http://ubuntu-server-1.lan:8080 | `torrents_qbittorrent` | `torrents/qbittorrent/config/` |

Over Tailscale, swap the host for `ubuntu-server-1.tail4c1651.ts.net`.

Inside the stack, containers reach each other by service name:
`prowlarr:9696`, `radarr:7878`, `sonarr:8989`, and qBittorrent at
**`gluetun:8080`** (it has no network of its own, so it answers on gluetun's
name).

## Rebuild from scratch

### 1. Host prerequisites

- NAS disk mounted at `/mnt/nas`, with:
  - `/mnt/nas/downloads/{incomplete,complete/{movies,tv,books,audio,video,unsorted}}`
    owned by `1000:1000` (see `torrents/README.md` for the gluetun/qBittorrent setup).
  - `/mnt/nas/movies` and `/mnt/nas/tv` owned by `plex:plex` (uid 999, gid 988),
    mode `2775` (group-writable, setgid so new files keep the `plex` group).
- User `mjscully` (uid 1000) in the `plex` group.
- `torrents/.env` with `PUID=1000`, `PGID=1000`, the VPN settings, and
  `DOWNLOADS_LOCATION=/mnt/nas/downloads`. Copy `.env.example` and fill it in.

Radarr and Sonarr run as `PUID=1000`, `PGID=988` (the `plex` group) so they
can write into the plex-owned library folders. To check permissions and
hardlinks before starting anything:

```bash
docker run --rm --network none -u 1000:988 -v /mnt/nas:/data alpine sh -c '
  echo t > /data/downloads/complete/.t &&
  ln /data/downloads/complete/.t /data/movies/.t &&
  ln /data/downloads/complete/.t /data/tv/.t &&
  rm /data/movies/.t /data/tv/.t /data/downloads/complete/.t && echo OK'
```

### 2. Start the stack

```bash
cd ~/homelab/torrents && docker compose up -d
```

`torrents` is not in `.deploy/compose-allowlist`, so git-deploy updates the
files on merge but doesn't restart the stack. Run `up -d` by hand after any
compose change.

### 3. qBittorrent categories

In qBittorrent (Options → Downloads): incomplete torrents go in
`/downloads/incomplete`, and the default save path is `/downloads`. Categories override the save path.
Create these categories (right-click in the category list → Add):

| Category | Save path |
|---|---|
| `movies` | `/downloads/complete/movies` |
| `tv` | `/downloads/complete/tv` |
| `books` | `/downloads/complete/books` (Shelfmark) |
| `audio` | `/downloads/complete/audio` |

### 4. Prowlarr

1. First visit: set up a login (Forms, required).
2. **Indexers → Add.** Current indexers: The Pirate Bay, Internet Archive,
   LinuxTracker. Only The Pirate Bay carries movies and TV, and it's often down.
   Add more movie/TV indexers here. Prowlarr then syncs them to both apps.
3. **Settings → Apps → +** (add these *after* Radarr and Sonarr are set up, so
   their API keys exist):

   | App | Prowlarr Server | App Server | API Key | Sync Level |
   |---|---|---|---|---|
   | Radarr | `http://prowlarr:9696` | `http://radarr:7878` | Radarr → Settings → General | Full Sync |
   | Sonarr | `http://prowlarr:9696` | `http://sonarr:8989` | Sonarr → Settings → General | Full Sync |

   The default sync categories are fine: movies (2000s) for Radarr, TV (5000s)
   for Sonarr.
4. Prowlarr needs no download client. Radarr and Sonarr talk to qBittorrent
   directly.

### 5. Radarr and Sonarr

Same steps in both. Where they differ, the table shows each app's value.

1. **Settings → General → Security**
   - Authentication Method: **Forms (Login Page)**
   - Authentication Required: **Enabled**. "Disabled for local addresses"
     might not treat Tailscale `100.x` addresses as local.
   - Allowed hosts (every name the app is reached by, **including its own
     service name**, which Prowlarr uses):
     ```
     ubuntu-server-1.lan, ubuntu-server-1, ubuntu-server-1.tail4c1651.ts.net, 192.168.1.164, 100.66.137.62, localhost, radarr
     ```
     In Sonarr, use `sonarr` in place of `radarr`.
2. **Settings → Media Management → Root Folders**

   | Radarr | Sonarr |
   |---|---|
   | `/data/movies` **only** | `/data/tv` **only** |

   Don't add the other app's folder. Radarr would then file movies into the TV
   library.
   Leave **Use Hardlinks instead of Copy** on. It's the default.
3. **Settings → Download Clients → + → qBittorrent**

   | Field | Radarr | Sonarr |
   |---|---|---|
   | Host | `gluetun` | `gluetun` |
   | Port | `8080` | `8080` |
   | Username / Password | qBittorrent WebUI login | same |
   | Category | `movies` | `tv` |

4. **Same page → Remote Path Mappings → +**

   | Host | Remote Path | Local Path |
   |---|---|---|
   | `gluetun` | `/downloads/` | `/data/downloads/` |

   qBittorrent reports files as `/downloads/...` (its own mount). This mapping
   turns that into the path Radarr and Sonarr see. Without it, imports fail
   with "path does not exist".
5. **Import the existing library:** Radarr → Movies → Library Import →
   `/data/movies`. Sonarr → Series → Library Import → `/data/tv`. Check the
   matches before confirming. Plex can't read zipped episodes, so extract
   any archives first.

### 6. Check it works

- Prowlarr → Settings → Apps shows both apps, and the apps list the indexers
  (Settings → Indexers) after **Sync App Indexers**.
- Radarr/Sonarr → Settings → Download Clients → Test passes.
- Grab something small. It should appear in qBittorrent under the right category,
  then in `/mnt/nas/movies` or `/mnt/nas/tv` with a link count of 2
  (`stat -c %h <file>`), then in Plex.

## Backups and restore

The app configs (databases, API keys, settings) are **not in git**. To restore
without redoing the steps above:

- Each app makes scheduled backups under its config dir (`<app>/config/Backups/scheduled/`),
  and you can make one on demand from System → Backup.
- Those live on the same server, so copy them off the machine now and then.
- Restore: start the fresh container, then System → Backup → Restore, and
  upload the zip.

If everything's gone, follow "Rebuild from scratch". API keys will be new,
so re-enter them in Prowlarr → Settings → Apps.

## Troubleshooting

- **Apps have no indexers after adding them in Prowlarr.** Radarr and Sonarr
  test each indexer as it's added. If the indexer is down (The Pirate Bay
  often returns 503), the add times out. Prowlarr logs "Unable to add or update
  indexer". Once it's back, run Prowlarr → Settings → Apps → **Sync App Indexers**.
- **Prowlarr can't reach an app, or gets 400/401.** Check that the app's service name
  (`radarr`, `sonarr`) is in its allowed hosts, and that the API key is current.
- **Import fails with "path does not exist".** The remote path mapping is
  missing, or its host doesn't match the download client's host (`gluetun`).
- **Imports copy instead of hardlink.** Something is mounting downloads and
  library separately again. Both must come through the single `/mnt/nas:/data`
  mount.
- **Permission denied writing to the library.** Check that `/mnt/nas/movies` and `/mnt/nas/tv`
  are `plex:plex` mode `2775`, and that the containers still run with `PGID=988`.
- **Logs:** `docker logs torrents_radarr`, `torrents_sonarr`,
  `torrents_prowlarr`, or System → Logs in each app.
