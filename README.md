# SSH Brute Force: Attack, Detection, and Mitigation

## Objective
To simulate a brute force attack on an SSH service, identify the attack patterns in system logs, and implement automated defenses.

## Skills Demonstrated
* **Offensive Security:** Hydra, Network Scanning (Nmap).
* **Defensive Security:** Log Analysis, Fail2Ban configuration.
* **System Admin:** Linux (Debian/Ubuntu), SSH Hardening.

## Tools Used
* **Kali Linux** (Attacker Machine)
* **Metasploitable 3** (Target Machine)
* **Hydra** (Brute forcing tool)
* **Fail2Ban** (IPS/IDS)

## Lab Steps

### 1. Reconnaissance
I used `nmap -sV 192.168.56.101` to identify open SSH ports and service versions on the target machine.
![Nmap Scan](screenshots/01_recon_nmap_scan.png)

### 2. The Attack
I executed a targeted brute force attack using Hydra to identify valid credentials for the SSH service.
Command: `hydra -l vagrant -p vagrant ssh://192.168.56.101`
![Hydra Attack](screenshots/02_attack_hydra_success.png)

### 3. The Discovery (Log Analysis)
I monitored `/var/log/auth.log` on the target machine to identify the influx of failed login attempts and the eventual successful compromise.
![Log Analysis](screenshots/03_defense_log_analysis.png)

### 4. Hardening & Mitigation
Final step involved demonstrating how to mitigate these attacks by configuring `Fail2Ban` with a `maxretry = 3` policy to automatically block offending IPs.