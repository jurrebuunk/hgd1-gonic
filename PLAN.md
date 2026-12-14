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

## Design (as built)

See README.md. Changed from the first proposal: the music copy is an
emptyDir (a cache), and gonic's state is not on a volume: gonic supports
only SQLite (`-db-path`, no Postgres), so Litestream streams the database to
`s3://gonic/db` and rclone copies playlists to `s3://gonic/playlists`, as
the cluster's rule says (never a single non-replicated volume on
local-path). Access is decided in Keycloak (groups admins and family, Gateway
rules 1100/2050), not by a per-app Gateway rule.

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
  hgd1-internal tunnel (works on every vnet, also on the phone). Everyone
  Keycloak lets onto WARP (admins, family) gets in. Not on the hub, no
  Keycloak login.
- **Accounts:** gonic's own users. The admin password goes in a sops Secret.
- **Library root:** `Music/Albums`. Only that folder is synced and indexed,
  so other folders in `Music` (tools, drafts, playlists) stay out of gonic.
  More roots can be added later (gonic takes several `-music-path`s).
- **gonic-library-manager** is deprecated and won't be used. Edits happen
  in Cloudreve.

## Steps

- [x] Read-only Cloudreve WebDAV account (rooted at `Music`; the sync reads `Albums`).
- [x] `deploy/`, S3 user and bucket `gonic`.
- [x] hgd1-k8s: `apps/gonic.yaml`, CoreDNS rewrite (PR #15); hostname
      route `music.buunk.org` on hgd1-internal.
- [x] Live 2026-12-14: 26 albums, 103 tracks; restore from S3 tested (second pod).
- [ ] Clean up the library: `Albums/flake.nix` and `flake.lock`; the
      `*.ytdl` files (the sync skips them anyway).
- [ ] Test with a Subsonic app on the phone: edit in Cloudreve, check the
      change shows.
