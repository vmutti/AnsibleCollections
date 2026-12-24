vmutti.metal.deploy
===================

Takes a machine freshly flashed with a PackerImages bare-metal image, which boots onto its platform's fixed bootstrap address, and turns it into the inventory host it was flashed for:

| `metal_platform` | Images | Bootstrap address |
|---|---|---|
| `raspi` | `debian-raspi`, `trinnyvale-debian-raspi` (Pi 3), `debian-raspi5`, `trinnyvale-debian-raspi5` (Pi 5) | `192.168.1.250` |
| `amd64` | `debian-amd64`, `trinnyvale-debian-amd64` | `192.168.1.251` |

1. connects on the bootstrap address (host key checking off: every new machine has that address and the image's host keys)
2. works out which NIC it answered on (`eth0` on a Pi; hardware-dependent on a PC)
3. grows the root partition and filesystem to fill the SD card or SSD
4. regenerates the SSH host keys and `/etc/machine-id`, which every machine from the same image would otherwise share (once per flash)
5. sets the hostname to the inventory hostname's first label, with the full inventory hostname as its FQDN in `/etc/hosts`
6. replaces the image's bootstrap networking (an ifupdown stanza on raspi images, systemd-networkd on amd64 ones) with a static ifupdown stanza for that NIC and the host's `ansible_host`, and writes `/etc/resolv.conf`
7. removes the controller's stale `known_hosts` entries for the host
8. reboots and waits for the machine to come back on its own address with its new name

Requirements
------------

The machine must be booted from a PackerImages bare-metal image and reachable on its platform's bootstrap address, with the `ansible` user's key in your SSH agent. Deploy one machine per platform at a time, because every fresh machine of a platform uses the same bootstrap address. amd64 images put the bootstrap address on every wired NIC, so connect only one until the deploy has run. `growpart` comes from `cloud-guest-utils`, which the images install.

Role Variables
--------------

`metal_platform`: `raspi` or `amd64`, which picks the bootstrap address from `metal_bootstrap_ips`. Set it per host in the inventory.

`metal_bootstrap_ips`: each platform's bootstrap address. Keep them in sync with `raspi_bootstrap_address` in PackerImages `layers/distros/debian-raspi-initial` and `amd64_bootstrap_address` in `layers/distros/debian-amd64-initial`. `metal_bootstrap_ip` overrides the address for one host.

`metal_ip`: the machine's static address, default `{{ ansible_host }}`.

`metal_prefix`, `metal_gateway`: default `24` and `192.168.1.1`.

`metal_dns_servers`, `metal_dns_search`: default `[192.168.1.1]` and `[]`.

`metal_hostname`: default the inventory hostname up to its first dot. `metal_fqdn`: default the inventory hostname.

`metal_interface`: the NIC to configure, default empty, meaning the one holding the bootstrap address.

`metal_grow_rootfs`, `metal_regenerate_identity`, `metal_forget_known_hosts`: toggle those steps, all default `true`.

`metal_bootstrap_timeout`, `metal_reboot_timeout`: seconds to wait for the machine before and after the reboot, default `600` and `900`.

Dependencies
------------

N/A

Example Playbook
----------------

Use the collection's playbook:

    ansible-playbook vmutti.metal.deploy -e metal_host=node1.prod.Trinnyvale.local.vmutti.com

License
-------

MIT

Author Information
------------------

Shoshana Makinen, [blog.vmutti.com](https://blog.vmutti.com)
