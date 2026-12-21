# Cybersecurity & Penetration Testing Lab Portfolio

Hands-on penetration testing, exploitation, and post-exploitation labs performed in isolated virtual lab environments (Kali Linux, Windows 10, and Metasploitable 2).

> **Disclaimer:** All activities documented in this repository were performed strictly within controlled, isolated lab environments for educational and defensive security purposes only. I do not condone or support unauthorized access or attacks against any systems.

---

## Labs Included

| # | Lab | Target | Key Techniques |
|---|-----|--------|----------------|
| 01 | [Windows SMB EternalBlue (MS17-010)](./01-windows-smb-eternalblue/) | Windows 10 | Bettercap, Nmap NSE, FuzzBunch, DoublePulsar, SMBv1 RCE |
| 02 | [Windows SMB Bruteforce & Privilege Escalation](./02-windows-smb-bruteforce-privesc/) | Windows 10 | Hydra SMB brute-force, Metasploit PsExec, Defender exclusions, RDP, Registry persistence, `run_as`, PsExec64 → SYSTEM |
| 03 | [Metasploitable 2 Distcc → Root](./03-metasploitable2-distcc-root/) | Metasploitable 2 (Ubuntu 8.04) | Distcc daemon shell, kernel 2.6 udev exploit (`8572.c`), cron persistence |
| 04 | [Fileless Meterpreter & Process Migration](./04-fileless-meterpreter-migration/) | Windows 10 | PowerShell reflection (`psh-reflection`), in-memory execution, process migration |
| 05 | [Hoaxshell, AMSI Bypass & C# Loader](./05-hoaxshell-amsi-loader/) | Windows 10 | HTTP C2, SMB PowerShell obfuscation, XOR shellcode, C# loader, AMSI patch, Scheduled Task persistence, `svchost.exe` migration |

---

## Core Tools & Technologies

- **Reconnaissance:** Bettercap, Nmap, NSE scripts, Searchsploit
- **Exploitation:** Metasploit Framework, FuzzBunch / DoublePulsar, Hydra, Distcc exploit (`exploit/unix/misc/distcc_exec`)
- **Payload Generation:** `msfvenom` (EXE, raw shellcode, `psh-reflection`, ELF), Crunch
- **Post-Exploitation:** Meterpreter, `run_as`, PsExec64, PowerShell reflection, `schtasks`, crontab
- **Operating Systems:** Kali Linux, Windows 10, Ubuntu 8.04 (Metasploitable 2)

---

## Defensive Themes Across the Labs

1. **Legacy Protocol Removal:** Disable SMBv1 and patch MS17-010.
2. **Credential Hygiene:** Enforce strong passwords, account lockout policies, and remove default/weak administrator passwords.
3. **Least Privilege & Segmentation:** Do not reuse administrator credentials over SMB; restrict SMB (445), RDP (3389), and Distcc (3632) to trusted hosts.
4. **Endpoint Hardening:** Enable AMSI, PowerShell Script Block Logging, Constrained Language Mode, and WDAC/AppLocker to reduce fileless execution and in-memory loader abuse.
5. **Persistence Monitoring:** Audit Registry `Run` keys, Scheduled Tasks (`ONSTART`), `/tmp` binaries, and user crontabs.