vmutti.jellyfin.install
========================

Adds Jellyfin's official apt repository, installs the `jellyfin` package (which pulls in `jellyfin-server`, `jellyfin-web`, and `jellyfin-ffmpeg`), enables/starts the `jellyfin` service, and optionally configures hardware-accelerated (VAAPI) transcoding. Redirects Jellyfin's persistent data/config/cache/logs onto `/mnt/storage`, and optionally installs and starts `qbittorrent-nox` alongside it, also persisted on `/mnt/storage`.

Requirements
------------

Debian-based distro with apt (Debian, Ubuntu, or Kali — Kali is treated as Debian bookworm since Jellyfin does not publish a `kali-rolling` repo). The target host must be a member of the `host_install_jellyfin` group.

`/mnt/storage` (or wherever `jellyfin_storage_root`/`jellyfin_qbittorrent_storage_root` point) must already be mounted before this role runs — see `vmutti.storage.mount`.

Role Variables
--------------

`jellyfin_hardware_acceleration_enabled`: whether to install VAAPI drivers and add the `jellyfin` system user to the groups needed for hardware transcoding, default `false`.

`jellyfin_hardware_acceleration_packages`: apt packages installed when hardware acceleration is enabled, default `intel-media-va-driver-non-free`, `vainfo`. Override this for AMD (`mesa-va-drivers`) or Nvidia GPUs.

`jellyfin_hardware_acceleration_groups`: groups the `jellyfin` system user is added to when hardware acceleration is enabled, default `video`, `render`. These grant access to `/dev/dri` for VAAPI.

`jellyfin_storage_root`: where Jellyfin's persistent state lives, default `/mnt/storage/jellyfin`. `jellyfin_data_dir`, `jellyfin_config_dir`, `jellyfin_cache_dir`, `jellyfin_log_dir` default to `data`/`config`/`cache`/`log` under it and can be overridden individually.

`jellyfin_qbittorrent_install_enabled`: whether to also install and start `qbittorrent-nox`, default `true`.

`jellyfin_qbittorrent_user`: the system user `qbittorrent-nox` runs as (and whose home is `jellyfin_qbittorrent_storage_root`), default `qbittorrent`.

`jellyfin_qbittorrent_webui_port`: qBittorrent's WebUI port, default `8080`. Only takes effect the first time the role runs — see Notes below.

`jellyfin_qbittorrent_storage_root`: where qBittorrent's profile (config + data) and downloads live, default `/mnt/storage/qbittorrent`. `jellyfin_qbittorrent_downloads_dir`, `jellyfin_qbittorrent_incomplete_dir` default to `downloads`/`incomplete` under it.

`jellyfin_qbittorrent_media_group`: shared system group both `jellyfin` and `jellyfin_qbittorrent_user` are added to, default `media`. Only `jellyfin_qbittorrent_downloads_dir` is owned by this group (setgid, mode `2770`) so Jellyfin can read finished downloads without either service running as the other's user; `qBittorrent.conf`/`jellyfin_qbittorrent_incomplete_dir` stay private to `jellyfin_qbittorrent_user`.

Dependencies
------------

N/A

Example Playbook
-----------------

    - hosts: host_install_jellyfin
      vars:
        jellyfin_hardware_acceleration_enabled: true
      roles:
         - role: vmutti.jellyfin.install

Notes
-----

- Jellyfin listens on `8096` (HTTP) and `8920` (HTTPS) by default, plus `1900/udp` and `7359/udp` for network discovery. qBittorrent's WebUI listens on `jellyfin_qbittorrent_webui_port` (default `8080`) and it also opens a torrenting port dynamically. This role does not manage firewall rules; open the relevant ports for the target host's firewall/security group as appropriate.
- Initial server setup (Jellyfin's admin account/libraries/transcoding settings, qBittorrent's WebUI password) is completed through each app's web UI on first run and is intentionally left out of this role. qBittorrent prints a temporary WebUI password to its journal (`journalctl -u qbittorrent-nox@<jellyfin_qbittorrent_user>`) the first time it starts with no password set.
- If `jellyfin_hardware_acceleration_enabled` changes after the service is already running, the `jellyfin` service should be restarted for the new group membership to take effect.
- Files already present under `jellyfin_qbittorrent_downloads_dir` from before `jellyfin_qbittorrent_media_group` existed are recursively re-grouped (ownership only, not permissions) each run; on a host with a very large downloads directory this adds a full recursive stat to every run.
- `qBittorrent.conf` is only seeded with `jellyfin_qbittorrent_downloads_dir`/`jellyfin_qbittorrent_incomplete_dir`/`jellyfin_qbittorrent_webui_port` once, before qBittorrent's first start — after that, qBittorrent owns the file (WebUI credentials, session ports, RSS feeds, ...) and this role won't touch it again, so changing those variables after the fact has no effect; edit the file directly (or through the WebUI) instead.

License
-------

MIT

Author Information
------------------

Shoshana Makinen, [blog.vmutti.com](https://blog.vmutti.com)
