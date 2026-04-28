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
I initiated the lab by scanning the target IP (**192.168.56.101**) using Nmap. This confirmed that **Port 22** was open and running **OpenSSH 4.7p1**, providing a clear entry point for a brute-force simulation.
![Nmap Scan](screenshots/01_recon_nmap_scan.png)
*Caption: Nmap scan results showing the open SSH service on the target machine.*

### 2. The Attack
Using Hydra, I performed a dictionary attack against the SSH service. The tool successfully cracked the password for the '**vagrant**' user in seconds, highlighting the critical risk of using default or weak credentials in an enterprise environment.
Command: `hydra -l vagrant -p vagrant ssh://192.168.56.101`
![Hydra Attack](screenshots/02_attack_hydra_success.png)
*Caption: Hydra output showing the successful recovery of the 'vagrant' user credentials.*

### 3. The Discovery (Log Analysis)
Switching to a defensive mindset, I analyzed the Metasploitable system logs using `sudo tail -n 20 /var/log/auth.log`. As seen in the screenshot, the system logged multiple **'Failed password'** attempts from my Kali Linux IP, followed by a successful login. This is exactly how a SOC analyst identifies a credential stuffing or brute-force attack.
![Log Analysis](screenshots/03_defense_log_analysis.png)
*Caption: Linux Auth Logs displaying the high volume of failed login attempts during the attack.*

### 4. Hardening & Mitigation
Final step involved demonstrating how to mitigate these attacks by configuring `Fail2Ban` with a `maxretry = 3` policy. This automated defense mechanism monitors logs for the patterns identified in Step 3 and automatically updates the firewall (iptables) to block offending IPs, effectively neutralizing the brute-force threat.