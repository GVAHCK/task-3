# Task 3 — Basic Vulnerability Scan

**Objective:** Perform a basic vulnerability scan on my PC using Greenbone (OpenVAS) in Kali/WSL2.  

## Steps Followed
1. Installed Greenbone Community Edition with Docker Compose in WSL2.
2. Accessed Web UI at https://127.0.0.1:9392 (accepted self-signed certificate).
3. Created target for my local PC (192.168.0.101).
4. Launched a "Full and fast" scan.
5. Exported the report (CSV, PDF) and took screenshots.

## Results
- **Critical Vulnerabilities**: 1 (Samba RCE CVE-2021-44142, CVSS 9.8)  
- **High Vulnerabilities**: 1 (OpenSSL DoS CVE-2022-0778, CVSS 8.1)  
- **Medium**: 1 (Weak SSH algorithms)  
- **Low/Info**: 5  

## Remediation
- Updated `samba` and `openssl` packages.  
- Disabled weak SSH ciphers.  
- Documented steps in remediation-notes.md.  

## Deliverables
- `report.csv` — Exported scan results  
- `screenshots/` — Login page, Scan Task, Report Summary, Individual Vulnerability  
- `remediation-notes.md` — Fixes for Critical/High findings
