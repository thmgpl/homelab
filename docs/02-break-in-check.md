# 02 – Checking OPNsense for signs of a break-in after a late patch

**Result:** I installed a critical PHP fix about a week late, so I checked the firewall for a break-in. The GUI was never reachable from the internet, the checksums of the system and all packages were correct, and I found nothing that wasn't mine.

## What happened

In October 2026 two critical bugs in PHP itself were published, known as PHP2Shell (CVE-2026-109618 and CVE-2026-109619). They let someone run code on the server without logging in, and within days they were being exploited on a large scale.

The OPNsense web GUI runs on PHP. I installed the fix about a week after it came out (PHP 8.5.11 → 8.5.12 on the 26.7 branch), so I wanted to know whether anything had happened in that time.

## How exposed was I

Before digging through logs, I checked what could even reach the GUI from the internet:

- WireGuard, which doesn't answer anything without a valid key
- a port forward to the Minecraft server, which sits in the isolated DMZ
- no WAN rule or port forward to the GUI itself

So the GUI was not reachable from the internet.

Inside the network it was less obvious, because the GUI listened on all interfaces. My VLAN rules block private addresses, so the router's private addresses were out of reach from HOME, IOT and GUEST. But the router also has a public address, and that one isn't private, so those rules didn't cover it. I tried that path from a phone in the HOME VLAN and the page didn't open, but I kept no log of that test, so I don't count it as proof. Today the GUI no longer listens on that address.

## What I checked

1. Configuration history (System → Configuration → History), looking for changes I didn't make
2. Users and SSH keys, looking for new accounts or keys
3. Cron jobs
4. Running processes, especially shells started by PHP or the web server
5. Listening ports and active connections (`sockstat`)
6. Recently changed files
7. Web GUI logs, looking for requests from public IPs
8. The built-in health audit (System → Firmware), which compares installed files with the checksums of the official packages

Commands I used in the shell:

```
awk -F: '$3==0' /etc/passwd              # accounts with root rights
cat /root/.ssh/authorized_keys            # SSH keys
cat /etc/crontab; ls -la /var/cron/tabs/  # cron jobs
ps -axwwo pid,ppid,user,etime,command     # shells started by php-cgi or lighttpd
sockstat -46l; sockstat -46c              # listening ports, active connections
find /usr/local/www -type f -newermt <first attack day> -ls
```

## What I found

Everything was clean:

- **Config history:** the last change was from before the first known attacks, and every change came from the ADMIN VLAN. Any change made through the GUI or the API leaves an entry here, so this was the strongest evidence.
- **System files:** the health audit showed correct checksums for the kernel, the base system and all packages. A web shell hidden in one of the GUI's own files would have shown up here.
- **Users and access:** only `root`, no SSH keys at all, and only one WireGuard peer, my own phone.
- **WAN:** only the WireGuard port and the Minecraft port forward to the DMZ. The GUI was never reachable from the internet.
- **Logins:** all from my own devices.

The only thing that looked odd at first was a group of files with new timestamps. They matched an update I had run myself a few days before.

## If something had turned up

The plan was not to clean it by hand. A router you can't trust gets reinstalled and restored from a config backup made before the attack window. After that, all passwords and keys change, including the VPN keys.

## What went wrong

The update itself took a few minutes. The problem was the delay: a critical, actively exploited bug sat unpatched on my firewall for about a week.

## What changed afterwards

- SSH only with a YubiKey, GUI on HTTPS and only on the LAN and ADMIN VLAN: [01 – Hardening admin access](01-admin-access-hardening.md)
- A review of my firewall rules. It found a floating rule that let internet traffic out before most of my VLAN rules were read. The fix is planned.

## Next steps

- Get notified about OPNsense security updates instead of finding out by accident
- Keep regular config backups, so there is always a known-good copy to restore: [plan](plans/config-backups.md)
