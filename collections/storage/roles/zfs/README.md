vmutti.storage.zfs
==================

Installs ZFS and creates a host's configured ZFS pools, their datasets and cache (L2ARC) devices. It can also migrate an existing non-ZFS filesystem's contents into a dataset, once, and hand that filesystem's mount point over to the dataset.

Does nothing at all (ZFS isn't even installed) on a host with no `zfs_pools`.

Requirements
------------

Debian. Installs `zfs-dkms`/`zfsutils-linux` from Debian's `contrib` component, which it enables. Uses `community.general.zfs`, `community.general.modprobe` and `ansible.posix.mount`.

Role Variables
--------------

`zfs_pools` (default `[]`):

    zfs_pools:
      - name: tank
        mountpoint: none              # pool root dataset; omit for the ZFS default (/tank)
        options:                      # zpool create -o
          ashift: 12
        properties:                   # zpool create -O (inherited by every dataset)
          compression: lz4
          atime: "off"                # quote on/off, or YAML turns them into booleans
        encryption:                   # omit for an unencrypted pool
          keyfile: /etc/zfs/keys/tank.key   # default /etc/zfs/keys/<name>.key
          algorithm: aes-256-gcm            # default
        vdevs:
          - type: raidz1              # stripe (default) | mirror | raidz1 | raidz2 | raidz3 | ...
            devices:
              - /dev/disk/by-id/ata-DISK_A
              - /dev/disk/by-id/ata-DISK_B
              - /dev/disk/by-id/ata-DISK_C
        cache:                        # L2ARC devices, added after datasets
          - /dev/disk/by-id/nvme-SSD
        cache_force: false            # pass -f to zpool add (needed if the device has an old filesystem signature)
        datasets:
          - name: vms                 # -> tank/vms
            mountpoint: /var/lib/vms
            properties:               # zfs create -o / zfs set
              recordsize: "65536"     # use exact byte values, so re-runs don't show as changed
            owner: root               # optional, for the mountpoint directory
            group: root
            mode: "0755"
            migrate_from:             # optional one-time migration, see below
              uuid: 29c727fe-9dc7-4301-853f-91baa51277cb
              fstype: ext4            # only used if the old fs has to be mounted for the copy
              shutdown_domains:       # libvirt domains to shut down during the copy and start afterwards
                - vm1.example.com
              stop_services: []       # systemd services to stop during the copy and start afterwards

Always use stable `/dev/disk/by-id/...` paths for devices, not `/dev/sdX`.

Other variables:

- `zfs_install` (default `true`): install ZFS packages.
- `zfs_enable_debian_contrib` (default `true`): add a `contrib` apt source.
- `zfs_kernel_headers_package` (default `linux-headers-amd64`): headers metapackage, so DKMS can rebuild for future kernels.
- `zfs_arc_max_bytes` (default `0`, i.e. the OpenZFS default): cap the ARC (in-RAM cache). Worth setting on hypervisors so the ARC doesn't compete with guests for memory.
- `zfs_migration_staging_dir` (default `/mnt/zfs-migrate`).

Safety
------

- Pools are created without `-f`, so `zpool create` refuses any disk that still has a filesystem or old pool label on it. Wipe a disk by hand (`wipefs -a`) if you really mean to reuse it.
- An existing pool's vdevs are never changed. The role only creates a pool when it doesn't exist yet, and only adds cache devices that aren't already in it. It refuses to add a cache device that's mounted.
- A dataset is never mounted over another filesystem that's still mounted at its mountpoint. Unmount that filesystem first, or use `migrate_from`.

Encryption
----------

With `encryption` set, a random raw 32-byte key is generated at `keyfile` (if the pool doesn't exist yet) and the pool's root dataset is created encrypted with `keylocation=file://<keyfile>`, so every dataset inherits it. `zfs-load-key-pool@<pool>.service` loads the key at boot, after import and before `zfs-mount.service`. Keep the key file on an encrypted root filesystem.

**Back up the key file.** Without it the pool can't be unlocked. If the pool exists but the key file is missing, the role stops rather than generating a new key.

One-time migration (`migrate_from`)
-----------------------------------

Copies an existing filesystem (by UUID) into the dataset and takes over the dataset's `mountpoint`:

1. Uses the old filesystem where it's mounted at `mountpoint`. If nothing is mounted there, it mounts the filesystem read-only under the staging dir.
2. Creates the dataset mounted under the staging dir.
3. Shuts down `shutdown_domains` and stops `stop_services`.
4. Copies with `rsync -aHAXS --numeric-ids`, keeping sparse files (e.g. qcow2) sparse, then runs a dry-run rsync and fails if anything still differs.
5. Unmounts the old filesystem and removes its `/etc/fstab` entry. **Its data is left untouched**, as a rollback copy.
6. Moves the dataset to `mountpoint` and sets the ZFS user property `vmutti:migrated=yes` on it.
7. Starts the domains and services again, even if a step failed.

Because completion is recorded on the dataset itself, the migration runs once per dataset. If it fails partway, re-running is safe. Remove the old filesystem from `disk_mounts` in the same change, or `vmutti.storage.mount` will mount it again.

Run this role before `vmutti.storage.mount` and before anything that writes into the datasets.

Example Playbook
----------------

    - hosts: all
      roles:
         - role: vmutti.storage.zfs
         - role: vmutti.storage.mount

License
-------

MIT

Author Information
------------------

Shoshana Makinen, [blog.vmutti.com](https://blog.vmutti.com)
