# vmutti.metal

Puts [PackerImages](https://github.com/vmutti/PackerImages) bare-metal images onto real hardware: Raspberry Pi images (`debian-raspi`, `trinnyvale-debian-raspi` for the Pi 3; `debian-raspi5`, `trinnyvale-debian-raspi5` for the Pi 5) and x86-64 images (`debian-amd64`, `trinnyvale-debian-amd64`).

## Playbooks

- `vmutti.metal.deploy`: runs the deploy role against the one machine named by `-e metal_host=<inventory hostname>`

## Roles

- [deploy](roles/deploy/README.md): moves a freshly flashed machine from its image's bootstrap address to its inventory-configured IP address and hostname

## License

MIT
