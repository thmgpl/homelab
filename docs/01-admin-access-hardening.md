# 01 – Hardening admin access to OPNsense

**Result:** root SSH to the firewall works only with a YubiKey and a touch, and only from the ADMIN VLAN. Password login over SSH is off. The web GUI runs on HTTPS and answers only on the LAN and the ADMIN VLAN.

## Why I looked at this

Before this, I didn't use SSH on the firewall at all. Everything was done in the web GUI.

That changed when a PHP vulnerability was being exploited all over the world. The OPNsense web GUI runs on PHP, and I installed the fix about a week late, maybe more. So I wanted to check whether anything had happened in that time: I went through the logs and checked whether anything had been planted on the system. I found no signs of a break-in. How I did that check: [02 – Checking OPNsense for signs of a break-in](02-break-in-check.md).

For that I needed a shell, so I turned on SSH with root password login for a short time. That's not something I wanted to leave on, so after the check I moved SSH to a hardware key.

## What I set up

- SSH key stored on a YubiKey 5C NFC (`ed25519-sk` key type)
- Password login turned off, so only the key works
- SSH listens only on the ADMIN VLAN
- The web GUI listens only on the LAN and the ADMIN VLAN
- The web GUI moved from plain HTTP to HTTPS. Until then the root password crossed my network as open text

Every login now needs the YubiKey plugged in and a touch. On Windows a "Sign in with a passkey" prompt pops up first:

![Passkey prompt on Windows](01-passkey-prompt.png)

After the touch, the login goes through:

![SSH login after confirming user presence](01-ssh-login.png)

## How the `-sk` key works

The first time I mostly followed the steps, so here is how it actually works:

- The key is generated with `ssh-keygen -t ed25519-sk`.
- The private key never leaves the YubiKey. The file saved on the PC (`id_ed25519_sk`) is only a handle that points to the key on the YubiKey. Copied to another computer, it's useless without the YubiKey itself.
- The public key (`id_ed25519_sk.pub`) is added to the root user in OPNsense (System → Access → Users → root → Authorized keys).
- On every login the YubiKey has to confirm "user presence", which is the touch. Software on the PC can't use the key without me noticing.

## Settings

System → Settings → Administration → Secure Shell:

- Enable Secure Shell: on
- Permit root user login: on
- Permit password login: **off**
- Listen Interfaces: ADMIN only

![OPNsense SSH settings](01-ssh-settings.png)

## If I lose the YubiKey

The web GUI still uses a normal login and is reachable only from the LAN and the ADMIN VLAN. From there I can turn password login back on for a moment, or add a new key.

If the GUI is unreachable too, the last way in is the VM console in Proxmox. OPNsense runs as a VM there, so I get a local console without SSH or the network.

## What went wrong

**I patched too late.** The key login worked on the first try. The real mistake happened earlier: I installed the security fix about a week late. Nothing came of it this time, but updates on the firewall need a routine, not "when I remember".

**This page was wrong for six weeks.** It said SSH listened only on the ADMIN VLAN. On 26 December I checked the firewall again and SSH was answering on the LAN too. The config history showed it had been like that since the first evening: I had selected both interfaces. On my screenshot I had covered the word "LAN" together with the VLAN number, so the picture hid the mistake.

Password login was already off, so getting in still needed the YubiKey. I removed the LAN and tested it from my PC: the SSH port on the LAN address no longer answers, and on the ADMIN address it does. The screenshot above is the new one.

## Next steps

- Register a second YubiKey as a backup
- Require a PIN on the key as well as a touch (`ssh-keygen -O verify-required`)
- Use a separate admin user instead of root, then turn off root login
- Get notified about new OPNsense updates
