# Cybersecurity & Penetration Testing Lab Portfolio

Hands-on penetration testing, exploitation, and post-exploitation labs performed in isolated virtual lab environments (Kali Linux, Windows 10, and Metasploitable 2).

> **Disclaimer:** All activities documented in this repository were performed strictly within controlled, isolated lab environments for educational and defensive security purposes only. I do not condone or support unauthorized access or attacks against any systems.

---

## Labs

| # | Lab | Target | Full Report |
|---|-----|--------|-------------|
| 01 | **Windows SMB EternalBlue (MS17-010)** | Windows 7 | [View PDF](./01-windows-smb-eternalblue/Windows7-EternalBlue.pdf) |
| 02 | **SMB Brute-Force & Windows Privilege Escalation** | Windows 10 | [View PDF](./02-windows-smb-bruteforce-privesc/Windows10-SMB-PrivEsc.pdf) |
| 03 | **Metasploitable 2: Distcc Daemon to Root** | Metasploitable 2 | [View PDF](./03-metasploitable2-distcc-root/Metasploitable2-Distcc-Root.pdf) |
| 04 | **Fileless Meterpreter & Process Migration** | Windows 10 | [View PDF](./04-fileless-meterpreter-migration/Fileless-Meterpreter-Migration.pdf) |
| 05 | **Metasploitable 2: Multi-Service Penetration Test (Capstone)** | Metasploitable 2 | [View PDF](./05-metasploitable2-multi-service-pentest/Metasploitable2-Multi-Service-Pentest.pdf) · [Markdown](./05-metasploitable2-multi-service-pentest/Metasploitable2-Multi-Service-Pentest.md) |
---

## Tools & Technologies

- **Reconnaissance:** Bettercap, Nmap, NSE, Searchsploit
- **Exploitation:** Metasploit Framework, FuzzBunch / DoublePulsar, Hydra, Distcc exploit
- **Payloads & Post-Exploitation:** `msfvenom`, Meterpreter, PowerShell reflection, PsExec64, `run_as`, cron / registry persistence
- **Operating Systems:** Kali Linux, Windows 10, Ubuntu 8.04

---

## Defensive Themes Across Labs

- Disable legacy protocols (SMBv1) and patch critical RCE vulnerabilities (MS17-010).
- Enforce strong password policies and account lockouts to prevent SMB brute-force.
- Restrict lateral movement ports (445, 3389, 3632) and remove unnecessary services.
- Monitor persistence mechanisms (Registry Run keys, crontabs, `/tmp` binaries) and in-memory process injection.