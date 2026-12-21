# Lab 03: Metasploitable 2 — Distcc Daemon to Root Privilege Escalation

📄 **[View Full Lab Report (PDF)](<./Metasploitable2-Distcc-Root.pdf>)**

## Objective
Identify the vulnerable `distcc` service on Metasploitable 2, obtain a `daemon` command shell, enumerate the legacy Linux 2.6 kernel, exploit the udev/netlink local privilege escalation (`8572.c`), and gain `root` access.

## Summary of Attack Chain
1. **Discovery & Scan:** Identified target (`192.168.124.135`) with Bettercap and Nmap; confirmed `distccd` running on TCP `3632`.
2. **Initial Access:** Used Metasploit `exploit/unix/misc/distcc_exec` with `cmd/unix/reverse` to get a `daemon` shell.
3. **Enumeration:** Identified Ubuntu 8.04 with kernel `2.6.24-16-server`.
4. **Exploit Prep:** Used Searchsploit to locate the `8572.c` local privilege escalation exploit. Renamed/copied it to `8572-sun.c` and created a reverse-shell script named `sun` to avoid conflicting with a `/tmp/run` filename constraint.
5. **Delivery & Compile:** Served files via Apache2 on Kali, downloaded with `wget` into `/tmp`, and compiled with `gcc -o exploit 8572-sun.c`.
6. **Privilege Escalation:** Inspected `/proc/net/netlink` to find privileged PID (`2819`), then executed `./exploit 2819`, triggering the root Netcat reverse shell.
7. **Persistence:** Deployed a Linux Meterpreter ELF payload to `/usr/local/bin/` and added a user crontab entry for recurring execution.

## Tools Used
- Bettercap, Nmap, Searchsploit
- Metasploit (`distcc_exec`, `multi/handler`)
- Netcat, Apache2, `wget`, `gcc`, `crontab`, `msfvenom`

## Defensive Takeaways
- Decommission or restrict `distccd` (TCP 3632) and avoid exposing it to untrusted networks.
- Upgrade legacy kernels (Ubuntu 8.04 / Linux 2.6) vulnerable to udev/netlink privilege escalation.
- Restrict write/exec permissions in `/tmp` (`noexec,nodev,nosuid`).
- Monitor crontabs and unexpected ELF binaries placed in `/usr/local/bin`.