# Plan

## The problem: Cloudreve's bucket is not a folder tree

Cloudreve keeps the folder tree in its database. The S3 bucket `cloudreve`
holds blobs named by the storage policy `main`:

    dir  uploads/{uid}/{path}
    file {uuid}_{originname}

A file keeps the key it was uploaded under. Renaming it or moving it to another
folder in Cloudreve only changes the database. So the bucket has `<uuid>_` in
every file name and, after any edit, folders that no longer match. gonic can't
read the bucket directly.

## Proposal: sync Cloudreve's WebDAV to a volume, gonic reads the volume

```
Cloudreve /Music ──WebDAV──> rclone sync (every 5 min) ──> PVC music ──> gonic ──> Subsonic clients
                                                                         └── PVC data (gonic db, playlists, cache)
```

- **Source of truth:** `/Music` in Cloudreve. Edits are made there (web UI,
  desktop sync, or WebDAV from the laptop).
- **WebDAV account:** a Cloudreve WebDAV account rooted at `/Music/Albums`,
  **read-only**, made in Cloudreve's UI. Its password goes into
  `deploy/webdav.sops.yaml`.
- **Sync:** an `rclone sync` sidecar in the gonic pod copies the tree to the
  `music` volume, deleting what was deleted in Cloudreve. Only the changes
  move. It reaches Cloudreve in the cluster (`cloudreve.cloudreve.svc`), not
  through the tunnel.
- **gonic:** upstream image `sentriz/gonic:<version>@<digest>`, no own image.
  It mounts `music` read-only, scans every 10 minutes and on file changes,
  and keeps its SQLite db, playlists and cache on a `data` volume.
- **Storage:** both volumes on local-path, which ties the pod to one node.
  The music volume is only a copy: losing it costs one full sync (about 330 MB
  now). Back up `data` (users, play counts, playlists) to S3 with an rclone
  sidecar, as hgd1-hermes does.
- **Egress:** `components/egress/default` from hgd1-k8s, plus a rule for the
  Cloudreve service.

### Options not chosen

| Option | Why not |
| --- | --- |
| gonic reads the S3 bucket (rclone/s3fs mount) | Keys carry `<uuid>_` and don't follow renames or moves, as above |
| rclone **mount** of WebDAV in the pod | Needs FUSE (privileged), every scan walks WebDAV, and gonic's file watcher sees nothing |
| A separate storage policy for Music | Cloudreve still doesn't move blobs when files move |
| Music outside Cloudreve, on an NFS/SMB share | Gives up editing it in Cloudreve, which is the point |

## Folder layout check (Cloudreve /Music, 2026-12-14)

    Music/
      yt-dlp-command.txt
      Albums/
        flake.nix, flake.lock
        <Album>/<Artist> - <Title>.mp3     (26 albums, 103 mp3, ~330 MB)

gonic is fine with this. It doesn't need `Artist/Album`: each folder that has
audio files is an album in folder browsing. Point it at `Music` and it shows
`Albums` as the top folder. Point it at `Music/Albums` and the albums are at the top.

What to clean up:

1. **11 `*.ytdl` files** are left over from yt-dlp downloads that were cut off
   (BLACK PILL, CALITHE, EGO, MAXILLA, SERAPH ×5, SLAYER ×2). Delete them.
   The sync can also skip them (`--exclude "*.ytdl" --exclude "*.part"`).
2. **`Albums/flake.nix` and `flake.lock`** belong with the download tooling, not
   the library. Move them out of `Music`.
3. **Tags** (yt-dlp `--add-metadata`) have `artist`, `album`, `title` and
   `date`, but no `albumartist` and no track number. Browsing by tags groups by
   album artist (falling back to the artist), so albums with collabs or
   mixed artists (CALITHE, I Kiss Your Lips, …) split into several albums, and
   tracks sort by title. Either use **folder browsing** in clients, or add
   `albumartist` (and track numbers) with beets, Picard or
   gonic-library-manager.
4. **Cover art** is embedded by `--embed-thumbnail`. A `cover.jpg` in each
   album folder is the surest way to get a cover in every client.

## Decisions (2026-12-14)

- **Access:** WARP only. Hostname route `music.buunk.org` on the
  hgd1-internal tunnel (works on every vnet, also on the phone). The Gateway
  rule allows Jurre only. Not on the hub, no Keycloak.
- **Accounts:** gonic's own users. The admin password goes in a sops Secret.
- **Library root:** `Music/Albums`. Only that folder is synced and indexed,
  so other folders in `Music` (tools, drafts, playlists) stay out of gonic.
  More roots can be added later (gonic takes several `-music-path`s).
- **gonic-library-manager** is deprecated and won't be used. Edits happen
  in Cloudreve.

## Steps

1. Clean up the library (above).
2. Make the read-only Cloudreve WebDAV account for `/Music/Albums`.
3. `deploy/`: namespace, gonic Deployment with the rclone sync and backup
   sidecars, PVCs, Service, sops Secrets, egress.
4. hgd1-k8s: `apps/gonic.yaml` (Flux), internal Traefik ingress, CoreDNS
   rewrite, hostname route on hgd1-internal, Gateway rule.
5. Test with a Subsonic client (e.g. Symfonium, Substreamer, Feishin): edit
   in Cloudreve, wait for the sync and scan, and check that the change shows.
