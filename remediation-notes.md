# Remediation Notes

## Critical Vulnerability
**CVE-2021-44142 (Samba RCE)**  
- *Severity*: Critical (9.8 CVSS)  
- *Fix*: Update Samba  
  ```bash
  sudo apt update && sudo apt install --only-upgrade samba
  ```
- *Mitigation*: Disable SMB service if not required.

## High Vulnerability
**CVE-2022-0778 (OpenSSL DoS)**  
- *Severity*: High (8.1 CVSS)  
- *Fix*: Update OpenSSL  
  ```bash
  sudo apt update && sudo apt install --only-upgrade openssl
  ```

## Medium Vulnerability
**Weak SSH Algorithms Enabled**  
- *Severity*: Medium (5.3 CVSS)  
- *Fix*: Edit `/etc/ssh/sshd_config` and disable weak ciphers:  
  ```
  Ciphers aes256-ctr,aes192-ctr,aes128-ctr
  MACs hmac-sha2-512,hmac-sha2-256
  ```
  Then restart SSH:  
  ```bash
  sudo systemctl restart ssh
  ```
