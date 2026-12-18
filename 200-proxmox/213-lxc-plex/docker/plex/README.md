# Plex Media Server

Streams movies, series, and music from the NFS media share to all devices on the network (and remotely).

## Access

| Interface | URL |
|-----------|-----|
| Web UI | `http://192.168.1.203:32400/web` |

## Volume mounts

| Container path | Host path | Purpose |
|----------------|-----------|---------|
| `/config` | `./config` | Plex database, metadata, preferences |
| `/run/plex-temp` | `./plex-temp` | Plex temp files (`TMPDIR`), on local disk |
| `/movies` | `/mnt/nfs/media/Movies` | Movie library |
| `/series` | `/mnt/nfs/media/Series` | TV series library |
| `/music` | `/mnt/nfs/media/Music` | Music library |

## Notes

- Runs with `network_mode: host` — required for Plex local network discovery (GDM)
- Hardware transcoding enabled via `/dev/dri` device passthrough (Intel/AMD iGPU)
- `privileged: true` is set for full hardware access
- Libraries should point to `/movies`, `/series`, `/music` inside the container

## Temp files

The linuxserver image sets `TMPDIR=/run/plex-temp`. Without a volume there, Plex's temp files are
written into the container's own layer. On this LXC Docker runs on fuse-overlayfs, so that is
slow and grows the fuse-overlayfs process's memory. The audio converter (EasyAudioEncoder) leaves
millions of small `loudness-*.tmp` files there during playback that converts audio, and Plex
deletes them one by one at startup. In December 2026 that filled the 6 GB LXC: Plex hung, could
not be stopped, and the container had to be removed with the LXC restarted.

`./plex-temp` keeps those files on the LXC's local disk. Do not point it at NFS, and do not use a
tmpfs: the files can reach several GB.

Create the folder owned by the container user before the first start:

```sh
mkdir -p plex-temp && chown 1000:1000 plex-temp
```

