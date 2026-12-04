# Plan: automatic backups of the OPNsense config

**Status:** planned (December 2026)

## Problem

- There is no automatic backup of the router config yet.
- Proxmox snapshots of the OPNsense VM don't work because of the NIC passthrough.
- The config history in OPNsense is kept on the router itself, so a dead disk takes it with it.
- After the move to its own hardware ([plan](opnsense-dedicated-hardware.md)) there won't be a VM at all. The config file will be the only thing to restore from.

## What the backup needs

- Automatic, so it doesn't depend on me remembering
- A copy that lives somewhere other than the router
- Private: `config.xml` holds password hashes, WireGuard keys and certificates, so it never goes to a public place like GitHub
- Nice to have: a history that shows what changed and when

## Limits in my setup

- The GUI and the API listen only on the LAN and the ADMIN VLAN, so a server in another VLAN can't pull the config through the API.
- SSH to the router needs a YubiKey touch ([01](../01-admin-access-hardening.md)), so it can't be automated. I don't want to weaken that just for backups.

So pulling the config from outside is awkward. It's simpler if the router pushes the backup out itself.

## Options

| Option | How it works | For | Against |
|--------|--------------|-----|---------|
| Manual download | System → Configuration → Backups | Already there | Depends on me remembering |
| `os-git-backup` plugin | Every config change becomes a commit in a local git repo, pushed nightly to a remote repo over SSH | Full history with diffs | The config sits in plain text in that repo |
| `os-sftp-backup` plugin | The router uploads the config to an SFTP server | Optional encryption with a password, keeps a set number of copies | Needs an SFTP target, no diffs |
| API script | A script downloads the config through the API | Full control | Blocked by the listen interfaces, and an API key with access to the whole config sits on another machine |

## Direction

Leaning towards `os-git-backup`, with an SSH deploy key that can write only to that one repo.

Open question: where the repo lives. My Forgejo sits in the DEV VLAN, and another person reaches that VLAN over WireGuard. For a file with every secret of the router, I'd rather keep it somewhere only I can reach, or use `os-sftp-backup` with encryption instead.

## Next steps

- Decide where the backup goes
- Install the plugin and set up the key
- Restore a backup on a test OPNsense VM, because a backup I've never restored is just a guess
- Update "Lessons learned" in the README once it runs
