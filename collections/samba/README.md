# vmutti.samba

Installs a standalone Samba file server and publishes the shares listed in inventory.

## Roles

- [install](roles/install/README.md) — installs and configures Samba, its shares and the host firewall

## install.sh

The older `install.sh` is separate from the role: it installs Samba and restores a backed-up `~/configs/samba/config.tar.gz`. Don't run it on a host managed by the role, since it overwrites `smb.conf`.

## License

MIT
