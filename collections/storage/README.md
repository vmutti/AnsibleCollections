# vmutti.storage

Manages ZFS pools, and formats and mounts a host's disk drives by device path, filesystem label or UUID. Used for both a libvirt hypervisor's own physical disks and a libvirt guest's attached data volumes — see `vmutti.libvirt`.

## Roles

- [zfs](roles/zfs/README.md) — installs ZFS and creates a host's configured `zfs_pools` (vdevs, datasets, encryption, L2ARC cache), optionally migrating an existing filesystem into a dataset once
- [mount](roles/mount/README.md) — formats (if needed) and mounts a host's configured `disk_mounts` on boot

## License

MIT
