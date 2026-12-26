# Plan: moving OPNsense to its own hardware

**Status:** planned (December 2026)

## Problem

OPNsense runs as a VM on the same Proxmox host as Home Assistant, Frigate and everything else. That means:

- every Proxmox restart (updates, hardware changes) takes the whole home network down, internet included
- one hardware problem with the host means no internet, no cameras and no smart home at the same time
- I can't play with the lab without thinking about who at home is using the internet right now

The router is the one thing that should never depend on my experiments.

## Options

1. **Keep everything on one host.** Simplest and cheapest, but the problem stays.
2. **A small dedicated box just for OPNsense.** The router becomes independent from the lab. Proxmox can restart and nobody at home notices.
3. **Split further:** OPNsense, Home Assistant and Frigate each on its own small box. Most independent, but more devices to power, update and back up.

## Direction

Leaning towards option 2: a used Fujitsu Futro S930 with a PCIe network card, just for OPNsense. It's cheap and low-power. Whether Home Assistant and Frigate also move out is still open.

## To sort out before the move

- **Network card:** an Intel-based card with good FreeBSD support
- **Config migration:** export the config from the VM and import it on the new box; the interface names will change, so the assignments need to be remapped
- **Fallback:** keep the old VM shut down but ready for a while, in case something goes wrong
- **Downtime:** plan the switch for a time when nobody at home needs the internet
- **Power:** put the new box on the UPS together with the switches

When it's done, this turns into a write-up about how the migration actually went.
