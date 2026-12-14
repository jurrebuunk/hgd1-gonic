# hgd1-gonic

[gonic](https://github.com/sentriz/gonic), a Subsonic music server, at
**https://music.buunk.org** on the hgd1 k3s cluster, over WARP only. It
streams the folder **Music/Albums** in Cloudreve: edit the library in
Cloudreve, and gonic has the change within about 15 minutes (sync every
5 min, then the file watcher or the 10-minute scan).

Flux deploys `deploy/` from this repo; hgd1-k8s points Flux here
(`apps/gonic.yaml`) and holds the internal name (`infrastructure/coredns`).

| Part | What |
| --- | --- |
| `gonic.yaml` | One pod: gonic, Litestream, rclone sync, admin-password; Service; internal Ingress |
| `litestream.yml` | gonic's SQLite database, streamed to `s3://gonic/db` |
| `webdav.sops.yaml` | Cloudreve WebDAV account (read-only, rooted at `Music`) |
| `s3.sops.yaml` | Key of the S3 user `gonic` (bucket `gonic`, 5 GB quota) |
| `admin.sops.yaml` | Password of gonic's `admin` user |

## How it works

Cloudreve keeps its folder tree in its database. The S3 bucket only has
blobs named `uploads/<uid>/<path>/<uuid>_<name>` that don't follow renames,
so gonic reads a copy instead:

```
Cloudreve Music/Albums ─WebDAV─> rclone (start + every 5 min) ─> emptyDir /music ─> gonic
                                         s3://gonic/db  <─ Litestream ─ /data/gonic.db
                                  s3://gonic/playlists <─ rclone ─ /playlists
```

- **Only `Albums` is indexed.** Other folders in `Music` stay out of gonic.
  `*.ytdl`, `*.part` and hidden files are skipped.
- **Nothing on the node matters.** The music is a copy; the database and
  playlists come back from S3 when the pod starts (init containers
  `restore-db`, `restore-files`). One replica, `Recreate`: SQLite has one
  writer.
- WebDAV goes to `cloudreve.cloudreve.svc` inside the cluster, not through the tunnel.

## Access

- `music.buunk.org` is a private hostname route on the tunnel
  `hgd1-internal` (no DNS record), internal Traefik, Let's Encrypt.
- Who gets in is decided in Keycloak: the Gateway rules let groups `admins`
  (1100) and `family` (2050) through to every internal app; nothing here.
- **Accounts are gonic's own** (Subsonic apps can't do OIDC). `admin`'s
  password is in `admin.sops.yaml`; make other users at
  https://music.buunk.org/admin. On a new database gonic creates
  `admin`/`admin`; the `admin-password` container replaces it within
  seconds.
- Apps: server `https://music.buunk.org`, your gonic user and password
  (e.g. Symfonium, Substreamer, Feishin, Tempo).

## Operate

```sh
kubectl -n gonic logs deploy/gonic -c sync        # last music sync
kubectl -n gonic logs deploy/gonic -c litestream  # replication
kubectl -n gonic rollout restart deploy/gonic     # full re-sync + restore
```

Changing a secret: `SOPS_AGE_KEY_CMD="ssh-to-age -private-key -i ~/.ssh/id_ed25519" sops deploy/<x>.sops.yaml`.
