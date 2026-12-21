# Lab 02: Windows SMB Brute-Force & Privilege Escalation

📄 **[View Full Lab Report (PDF)](./Quiz2-SMB-Brute-Force-PrivEsc.pdf)**

## Objective
Enumerate a Windows 10 target, brute-force SMB credentials, gain initial access, bypass Windows Defender exclusions, enable RDP, establish persistence, and escalate privileges from a low-privileged user (`tia`) to `Administrator` and `NT AUTHORITY\SYSTEM`.

## Summary of Attack Chain
1. **Recon:** Used Bettercap and Nmap to identify target host and SMB service (`445/tcp`).
2. **Wordlists:** Generated password lists with **Crunch**.
3. **Brute-Force:** Used **Hydra** (CLI and Xhydra GUI) against SMB to recover valid credentials (including `Administrator` and `tia`).
4. **Initial Access:** Used Metasploit `exploit/windows/smb/psexec` with Administrator credentials.
5. **Payload Delivery & AV Bypass:** Uploaded `meterpreter.exe` and added a Windows Defender exclusion via PowerShell before re-enabling protection.
6. **RDP & Persistence:** Enabled RDP via `post/windows/manage/enable_rdp`, logged in with `rdesktop`, and added a Registry `Run` key persistence entry for the low-privileged user.
7. **Reboot & Session:** Rebooted target, logged in as `tia`, and caught the persistence callback.
8. **Privilege Escalation:** Used `post/windows/manage/run_as` to escalate to `Administrator`, then used Sysinternals **PsExec64** (`-s` flag) after `getsystem` hung, achieving `NT AUTHORITY\SYSTEM`.

## Tools Used
- Bettercap, Nmap
- Crunch, Hydra / Xhydra
- Metasploit (`psexec`, `multi/handler`, `enable_rdp`, `run_as`)
- `msfvenom`, `rdesktop`, Registry Editor, Sysinternals PsExec64

## Defensive Takeaways
- Enforce strong password complexity and account lockout policies.
- Restrict and monitor SMB (445) and RDP (3389) internally.
- Enable Defender Tamper Protection and prevent unauthorized exclusion modifications.
- Audit Registry `Run` keys and monitor for PsExec service artifacts.