vmutti.samba.install
====================

Installs a standalone Samba server on hosts in the `host_install_samba` group, and publishes the shares listed in `samba_shares`.

- SMB 3.1.1 only, with signing and encryption required. No guest access, NetBIOS or printing.
- Only `samba_allowed_networks` can connect, enforced by both nftables and Samba.
- Shares must live on `samba_storage_mount`. The role stops if it isn't mounted, and smbd won't start without it.

Requirements
------------

Debian-based distro. `samba_storage_mount` must already be mounted (see `vmutti.storage.mount`).

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml), where each variable is documented. You will normally set `samba_allowed_networks` and `samba_shares`:

    samba_allowed_networks:
      - 192.168.67.0/24
    samba_shares:
      - name: storage
        path: /mnt/storage/shares/storage

The role takes over `/etc/nftables.conf`. Set `samba_firewall_enabled: false` if the host's firewall is managed elsewhere.

Adding a user
-------------

The role doesn't manage users. On the server, create an account that can't log in to a shell, then give it a Samba password (you're prompted, so it stays out of shell history):

    sudo useradd --uid 3001 --no-create-home --shell /usr/sbin/nologin --groups samba-users alice
    sudo smbpasswd -a alice

Give each user their own uid, and write it down. Files on the volume record their owner by number, so reuse the same uids if the server is ever rebuilt.

    sudo smbpasswd alice        # change the password
    sudo smbpasswd -d alice     # disable (-e to re-enable)
    sudo pdbedit -L             # list users
    sudo smbpasswd -x alice && sudo userdel alice   # remove

Adding a share
--------------

Add an entry to `samba_shares` and rerun the role. It creates the directory, updates `smb.conf` and restarts smbd, which briefly disconnects clients:

    samba_shares:
      - name: storage
        path: /mnt/storage/shares/storage
      - name: private
        path: /mnt/storage/shares/private
        valid_users: [alice]
      - name: media
        path: /mnt/storage/shares/media
        read_only: true
        write_list: [alice]

Users named in `valid_users` or `write_list` must also be in `samba_group`, which owns the files.

License
-------

MIT

Author Information
------------------

Shoshana Makinen, [blog.vmutti.com](https://blog.vmutti.com)
