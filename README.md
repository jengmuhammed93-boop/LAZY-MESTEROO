# LAZY-MESTEROO
For BATCH file ides ,sharing of batch skills and more feel free to join; )  BUT BATCH FILE ONLY! &lt;3 am not that available always 
# Learning Cybersecurity Multi-Tool — lazy mesteroo

**Purpose:**  
A beginner-friendly, **non-destructive** toolset (BAT and PowerShell) for learning Windows system and network diagnostics in a lab environment.

> ⚠️ **Important legal & safety note**  
> Use this repository **only** for learning on machines you own or in an isolated lab. **Do not** use these tools to scan, probe, or access systems you do not have explicit permission to test. Unauthorized access is illegal and unethical.

## Included files
- `learning-tool-bat-lazy-mesteroo.bat` — Batch menu tool (Windows).
- `learning-tool-lazy-mesteroo.ps1` — PowerShell port (cleaner UI).
- `learning-resources/` — Local folder for your PDFs, notes, or lab instructions (auto-created).

## What the tools do (safe commands only)
- `whoami`, `systeminfo` — basic system identity and details.
- `ipconfig /all` — network adapter and IP info.
- `netstat -ano` — active network connections and PIDs.
- `ping` — latency/basic reachability.
- `tracert` — path packets take to a host.
- `nslookup` — DNS resolution.
- `arp -a` — local ARP table.
- `sc query type= service` — Windows services listing.
- `tasklist` — running processes.

All commands are **read-only diagnostics** (no port scanning, no exploitation, no brute forcing).

## Quick start (Windows)
1. Download or clone this repo.
2. For the BAT script: double-click `learning-tool-bat-lazy-mesteroo.bat`.
3. For PowerShell:
   - Open PowerShell.
   - `cd` into the repo folder.
   - If needed: `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Bypass -Force`
   - Run: `.\learning-tool-lazy-mesteroo.ps1`

## Lab setup (recommended)
- Use VirtualBox or VMware.
- Create at least two VMs:
  - `Attacker-Lab` (where you run the tools).
  - `Target-Lab` (an intentionally vulnerable VM *only* for learning — e.g., intentionally misconfigured VM in an isolated host-only network).
- Use host-only or internal network settings to ensure isolation from the internet.
- Never connect lab VMs to production networks or the open internet during experimentation.

## Publishing & contribution guidance
- Include clear README and license (MIT recommended).
- Add `CONTRIBUTING.md` describing ethical rules (no offensive code).
- Accept contributions that add *educational* material only.
- If sharing publicly, remind users in README about legal/ethical use.

## License
This repository is provided for educational purposes. Use under the [MIT License](LICENSE) or choose a permissive license and clearly state "Educational use only".

## Learning next steps
- Read about TCP/IP, DNS, and OS internals.
- Practice in controlled environments like TryHackMe or OverTheWire (only with their legal labs).
- Learn defensive skills: secure configuration, patching, monitoring, and incident response.

---
Stay safe, stay ethical, and let me know if you want:
- a short `CONTRIBUTING.md` and `LICENSE` file I can generate for you now, or  
- a short lab exercise sheet (step-by-step tasks for a beginner to practice in VM).  
Which should I make next?

