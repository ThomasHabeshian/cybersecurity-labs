# Lab 04: Fileless Meterpreter Upgrade & In-Memory Process Migration

📄 **[View Full Lab Report (PDF)](./Fileless-Meterpreter-Migration.pdf)**

## Objective
Upgrade a session to Meterpreter without dropping a binary to disk by using a PowerShell reflection payload (`psh-reflection`), executing it entirely in memory, and migrating the session into a stable Windows system process.

## Summary of Steps
1. **Payload Generation:** Used `msfvenom` with `-f psh-reflection` to generate a PowerShell reflective Meterpreter payload (`payload.ps1`).
2. **Hosting:** Served `payload.ps1` over HTTP from Kali using `python3 -m http.server 80`.
3. **Listener:** Configured Metasploit `multi/handler` with matching `LHOST` and `LPORT`.
4. **Fileless Execution:** Invoked PowerShell with hidden window and execution policy bypass (`-NoP -NonI -W Hidden -Exec Bypass`) using `IEX` and `Net.WebClient.DownloadString` to load and run the script directly in memory.
5. **Process Migration:** Used `getpid`, `ps`, and `migrate` to inject the Meterpreter session into a core system process (`services.exe`), reducing visibility in Task Manager and eliminating disk artifacts.

## Tools Used
- `msfvenom` (`psh-reflection`)
- Metasploit `multi/handler`
- PowerShell (`Invoke-Expression`, `WebClient`)
- Meterpreter (`migrate`)

## Defensive Takeaways
- Enable PowerShell Script Block Logging and Module Logging to detect `IEX` / download strings.
- Enforce Constrained Language Mode and AppLocker/WDAC.
- Keep AMSI and EDR memory-scanning active to detect reflective loading and cross-process injection.
- Monitor unusual network connections or process migrations tied to core system processes like `services.exe`.