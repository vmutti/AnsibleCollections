vmutti.k3s.install
==================

Installs a pinned [k3s](https://k3s.io) release (the binary, its matching `install.sh`, the `k3s` systemd unit, `kubectl`/`crictl`/`ctr` symlinks and the `k3s-killall.sh`/`k3s-uninstall.sh` scripts) but leaves k3s **disabled and stopped**. Nothing about the cluster is decided here. Making a node a server or an agent, and giving it a token, happens later at bootstrap, by re-running the kept install script with `K3S_URL`/`K3S_TOKEN` or server flags.

Only acts on hosts in the `host_install_k3s` group.

Requirements
------------

systemd, and a kernel with the memory cgroup controller enabled (Debian's kernels have it on by default, including on the Raspberry Pi; Raspberry Pi OS kernels need `cgroup_enable=memory`). Supported architectures: `x86_64`, `aarch64`, `armv7l`.

Role Variables
--------------

`k3s_version`: k3s release tag to install, default `v1.37.4+k3s1`.

`k3s_install_script_path`: where the release's `install.sh` is kept for bootstrap, default `/usr/local/share/k3s/install.sh`.

`k3s_arch_assets`: maps `ansible_architecture` to the release's binary and checksum file names.

Dependencies
------------

N/A

Example Playbook
----------------

    - hosts: host_install_k3s
      roles:
         - role: vmutti.k3s.install

Bootstrapping later, e.g. an agent:

    K3S_URL=https://server:6443 K3S_TOKEN=... INSTALL_K3S_SKIP_DOWNLOAD=true \
      /usr/local/share/k3s/install.sh agent

License
-------

MIT

Author Information
------------------

Shoshana Makinen, [blog.vmutti.com](https://blog.vmutti.com)
