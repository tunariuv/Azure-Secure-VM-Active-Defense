# Mini-Project: Secure Cloud Architecture & Active Defense in Azure ☁️🛡️

## 🎯 Project Overview
In this mini-project, I wanted to bridge the gap between theoretical cloud concepts (AZ-900) and practical network security (Cisco CCST Cybersecurity). The goal was to deploy a Linux Virtual Machine in Microsoft Azure, harden it against common internet-borne attacks, and—most importantly—validate those defenses through simulated attacks. 

Instead of just building a server, I built a "fortress" using the principles of **Least Privilege**, **Zero Trust**, and **Active Defense**, while keeping a close eye on resource consumption to prevent abuse like Cryptojacking.

---

## 🏗️ Phase 1: Architecture & Hardening

### 1. The Cloud Perimeter (Azure NSG)
The first line of defense is the Azure Network Security Group (NSG). I applied the **Implicit Deny** principle, blocking all inbound internet traffic by default. I only created one specific whitelist rule allowing SSH (Port 22) access strictly from my personal Admin IP address. 

![Production NSG Rule](images/1-nsg-production.png)

*(Screenshot: Azure NSG showing the single SSH rule restricted to the Admin IP)*

### 2. System-Level Defense (Linux UFW & Fail2Ban)
Even with a strong perimeter, defense-in-depth is crucial. 
* I disabled password-based logins entirely, enforcing **SSH Public Key Authentication** to eliminate the risk of credential stuffing.
* I configured the local `UFW` firewall and installed `Fail2Ban`. 
* Below is the baseline state of the SSH jail before any attacks occurred (0 banned IPs).

![Fail2Ban Baseline](images/2-fail2ban-baseline.png)

*(Screenshot: Terminal showing `fail2ban-client status sshd` with 0 banned IPs)*

### 3. Cloud Monitoring (Azure Alerts)
To detect potential Denial of Service (DoS) attacks or unauthorized Cryptomining malware, I set up an Azure Monitor Alert. The rule is configured to trigger an email notification if the VM's CPU usage spikes above 80% for more than 5 minutes.

![Azure Alert Configuration](images/3-azure-alert-setup.png)

*(Screenshot: The Azure portal showing the CPU > 80% alert configuration)*

---

## ⚔️ Phase 2: Security Validation & Penetration Testing
A security control isn't reliable until it's tested. I simulated two common attack vectors to validate my defenses.

### Test A: Brute-Force Attack Simulation
To validate the local OS defenses under real-world conditions, I temporarily modified a testing NSG rule (Priority 201) to allow inbound SSH traffic from **Any** source (`0.0.0.0/0`). This intentionally bypassed the cloud perimeter to expose the OS-level firewall to the public internet and targeted brute-force attempts.

![NSG Any Rule](images/4-nsg-test-any.png)

*(Screenshot: Azure NSG showing the temporary testing rule set to 'Any')*

1. **The Attack:** From an external untrusted network, I launched multiple rapid, unauthorized SSH connection attempts using invalid credentials.
2. **The Block:** As expected, after exceeding the 5-attempt threshold, the server actively dropped the connection, refusing any further communication.

![Connection Refused](images/5-attack-blocked.png)

*(Screenshot: Terminal from the attacker's perspective showing "Connection timed out" or "Connection refused")*

3. **The Aftermath:** After immediately removing the temporary "Any" rule to secure the cloud perimeter, I logged back in via the trusted Admin IP and checked the `Fail2Ban` logs. The system successfully identified the attacker's IP and permanently banned it at the local firewall level.

![Attacker Banned](images/6-fail2ban-banned.png)

*(Screenshot: Terminal showing the attacker's IP listed in the Fail2Ban Banned IP list)*

### Test B: Resource Exhaustion (CPU Stress Test)
To validate the Azure Monitor alert, I simulated a malware infection that consumes heavy compute resources.

1. **The Stress:** I used the `stress` utility (`stress --cpu 1 --timeout 500`) to intentionally max out the VM's processor for over 6 minutes.

![CPU Stress Test](images/7-cpu-stress.png)

*(Screenshot: Terminal showing the `stress` command running or `htop`/`top` showing 100% CPU usage)*

2. **The Detection:** Exactly as configured, the Azure monitoring system detected the anomaly and fired a Severity 3 alert directly to my email inbox, proving the early-warning system works.

![Alert Email Received](images/8-alert-email.png)

*(Screenshot: The email received from Microsoft Azure confirming the CPU alert fired)*

---

## 💡 Conclusion & Cleanup
This lab successfully demonstrates how to layer security controls—from the cloud provider's network edge down to the OS kernel—and how to actively monitor the environment for anomalies. 

🧹 **Cost Management Note:** Following best practices for cloud cost optimization, the temporary open NSG rules were immediately deleted post-testing, and the Azure Virtual Machine used for this project has been stopped/deleted after the successful completion of the lab.
