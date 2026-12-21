# Lab 01: Windows SMB EternalBlue (MS17-010) Exploitation

📄 **[View Full Lab Report (PDF)](<./Windows7-EternalBlue.pdf>)**

## Objective
Perform local network discovery and port scanning against a Windows 10 target, confirm the MS17-010 (EternalBlue) SMBv1 vulnerability, and exploit it using FuzzBunch and DoublePulsar to achieve remote code execution.

## Summary of Steps
1. Cleared shell history for a clean lab state.
2. Discovered active hosts on the local subnet using **Bettercap** (`net.probe on`, `net.show`).
3. Scanned open ports, service versions, and OS fingerprint using **Nmap**.
4. Confirmed vulnerability to **MS17-010 (CVE-2017-0143)** via Nmap NSE (`--script=vuln`).
5. Initialized a 32-bit Wine environment for **FuzzBunch** and executed the `eternalblue` module against SMB port 445.
6. Verified backdoor installation using **DoublePulsar** (`Ping` returned success for x64 architecture).

## Tools Used
- Bettercap
- Nmap / NSE
- FuzzBunch (`eternalblue`)
- DoublePulsar

## Defensive Takeaways
- Apply Microsoft patch for **MS17-010**.
- Disable **SMBv1** across all Windows hosts.
- Block inbound SMB (TCP 445) from untrusted network segments.
- Monitor for DoublePulsar indicators and anomalous SMBv1 traffic.