# Jellyfin on UGREEN NAS (UGOS Pro) — Docker stack

[Français](README.fr.md)

A ready-to-paste Docker stack for **Jellyfin** on UGREEN DXP NAS running UGOS Pro, with **Intel Quick Sync
hardware transcoding** and **transcoding in RAM**, plus the reasons behind each setting.

Tested on a DXP6800 Pro (Intel Core i5-1235U, 8 GB RAM, RAID 5 + NVMe SSD cache), with Portainer and the
UGOS Docker app.

> Unofficial project, not affiliated with UGREEN or Jellyfin.

## Install

1. Create the folders, e.g. `/volume1/docker/jellyfin/config` and `/volume1/docker/jellyfin/cache`.
2. Over SSH, find:
   - your user and group ids: `id` → e.g. `uid=1000(you) gid=10(...)`;
   - the groups of the GPU: `ls -ln /dev/dri` → the 4th column of `card0` and `renderD128` (44 and 105 on UGOS).
3. Copy [`docker-compose.yml`](docker-compose.yml), adapt the lines marked `ADAPT` (ids, GPU groups, time
   zone, folders).
4. Deploy it:
   - **Portainer**: Stacks → Add stack → paste → Deploy the stack;
   - **UGOS Docker app**: Project → Create → paste → Deploy.
5. Open `http://NAS-IP:8096` and follow the setup wizard.
6. In **Dashboard → Playback → Transcoding**:
   - *Hardware acceleration*: **Intel QuickSync (QSV)**, device `/dev/dri/renderD128`;
   - *Enable hardware decoding for*: tick H264, HEVC, MPEG2, VC1, VP8, VP9, HEVC 10bit, VP9 10bit
     (and AV1 on Intel 11th gen or newer);
   - *Enable hardware encoding*: on;
   - *Enable tone mapping*: on, if you play HDR videos on SDR screens;
   - *Transcode path*: `/transcode`;
   - *Throttle transcodes* and *Delete segments*: on (see below).

## Why these settings

### Transcoding in RAM (`tmpfs`)
```yaml
tmpfs:
  - /transcode:size=2g,mode=1777
```
When Jellyfin transcodes, it writes video segments continuously. By default they go to the cache folder, i.e.
to the NAS volume:
- with an **SSD cache**, they wear the SSDs and fill the cache with throw-away data that is later copied to the
  hard drives for nothing;
- without cache, they keep the **hard drives** busy (noise, no spin-down).

A `tmpfs` is a folder in RAM: faster, no wear, no disk activity, and it is empty after each restart.

- **`size`** is a limit, not a reservation: RAM is only used while something is transcoding. If the folder is
  full, playback stops, so keep a margin: **2g with 8 GB of RAM**, **3g maximum with 16 GB or more**. If Plex and
  Jellyfin both run with 8 GB, keep 2g each.
- **`mode=1777` is required.** Docker creates the tmpfs owned by `root` with mode 755. Jellyfin runs as your
  user (`user: 1000:10`), so it cannot write to it: every playback that needs a transcode fails, and the
  container may even stop. 1777 means "everyone can write, everyone can only delete their own files" (same
  as `/tmp`).
- **Throttle transcodes** makes Jellyfin transcode only a little ahead of what is being watched, and **Delete
  segments** removes the segments already played. Together they keep the folder small, which matters when it
  lives in RAM.
- Then tell Jellyfin to use it: *Transcode path* = `/transcode`.

### Hardware transcoding (`/dev/dri` + `group_add`)
```yaml
devices:
  - /dev/dri:/dev/dri
group_add:
  - "44"
  - "105"
```
DXP models have an Intel CPU with an integrated GPU (Quick Sync). Passing `/dev/dri` lets Jellyfin decode and
encode video on the GPU: a 4K HEVC transcode takes a few % of CPU instead of saturating it.

The official image has no automatic permission setup: Jellyfin runs as your user, who is not allowed to use
the GPU. `group_add` adds the groups that own `/dev/dri/card0` (`video`) and `/dev/dri/renderD128`
(`render`). The numbers can differ from one system to another: check them with `ls -ln /dev/dri`. If they
are wrong, Jellyfin falls back to the CPU or the playback fails with an FFmpeg error.

### `user: "1000:10"`
The official Jellyfin image has no `PUID`/`PGID` variables: `user:` runs it directly with your ids, so the
files it creates belong to you and it can read your shared folders. On UGOS, the first user is usually `1000`
and the group `10` — check with `id`. Keep the quotes: without them YAML may read `1000:10` as a number.

### `network_mode: host`
Client auto-discovery and DLNA use broadcasts on the LAN, which only work with the host network. The web UI
answers on port 8096 without any port mapping.

### Optional: metadata on another share
Posters, backdrops and actor images can grow to tens of GB. The commented `/metadata` volume moves them out of
`/config` (then set *Dashboard → General → Metadata path* = `/metadata`), e.g. to keep the backups of
`/volume1/docker` small.

### Optional: no automatic updates
If you use Watchtower, the commented label keeps Jellyfin out of automatic updates. A major Jellyfin version
migrates the database and can break plugins: update by hand after reading the release notes, and back up
`/config` first.

## Good to know: Jellyfin night tasks and noisy drives

Some Jellyfin scheduled tasks read whole video files: *Extract chapter images*, *Generate trickplay images*,
*Scan media library*... By default several of them run at night. Right after adding or migrating a big
library, this means drives seeking and fans spinning for hours.

If that bothers you: **Dashboard → Scheduled tasks**, move their triggers to daytime, or turn off chapter
images and trickplay in each library's settings if you don't use them.

If the drives of your NAS seek every few seconds because of the SSD cache, see
[ugos-bcache-monitor](https://github.com/werewolf004/ugos-bcache-monitor).

## Security
Keep Jellyfin, UGOS and Portainer on your local network. For remote access, use a VPN (WireGuard,
Tailscale...) or a reverse proxy with HTTPS — never a plain port forward of 8096.

## License
MIT — see [LICENSE](LICENSE).
