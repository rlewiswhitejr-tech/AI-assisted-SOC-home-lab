🤖 AI + PowerShell Integration in SOC Lab
📌 Overview

This project integrates Artificial Intelligence techniques with PowerShell-based log generation and attack simulation to enhance detection capabilities within a Splunk Enterprise environment.

The goal is to demonstrate how modern SOC analysts can combine automation, scripting, and AI-assisted analysis to improve threat detection and response.

⚙️ PowerShell Usage (Attack Simulation & Log Generation)

PowerShell was used to simulate real-world attacker behavior and generate logs for detection testing.

🔹 Simulate Failed Logins
runas /user:testuser cmd
🔹 Create Test User (Triggers Event ID 4720)
net user testuser P@ssword123! /add
🔹 Delete Test User
net user testuser /delete
🔹 Simulate Suspicious PowerShell Execution
powershell -EncodedCommand SQBFAFgA
🧠 AI Integration (Detection Engineering)

AI was used to:

Generate and optimize Splunk SPL queries
Improve detection logic for:
Brute force attacks
PowerShell abuse
Account creation activity
Assist in log analysis and pattern recognition
Help design a realistic SOC dashboard
🔍 Example AI-Enhanced Detection (PowerShell Abuse)
index=* powershell
| search CommandLine="*EncodedCommand*" OR CommandLine="*IEX*" OR CommandLine="*DownloadString*"
| stats count values(CommandLine) by host user
| sort - count
🚨 Why This Matters (SOC Perspective)

Modern SOC environments are evolving. This project demonstrates:

🔹 Automation → Faster detection and response
🔹 AI-assisted analysis → Improved accuracy in identifying threats
🔹 Real-world simulation → Hands-on experience with attacker techniques
🔹 Detection engineering mindset → Building meaningful alerts, not just collecting logs
💡 Key Takeaway

This lab showcases how combining PowerShell (for realistic attack simulation) and AI (for detection optimization) can significantly improve the effectiveness of a SOC environment.


## MITRE ATT&CK Mapping

| Detection | MITRE Technique | Why It Matters |
|---|---|---|
| Failed login attempts | T1110 - Brute Force | Attackers may try repeated passwords to gain access |
| Successful login after failures | T1078 - Valid Accounts | Could show a compromised account was used |
| Suspicious PowerShell activity | T1059.001 - PowerShell | Attackers commonly use PowerShell for execution |
| ExecutionPolicy Bypass / NoProfile | T1059.001 - PowerShell | May indicate attempts to avoid normal controls |
| Encoded or obfuscated command activity | T1027 - Obfuscated Files or Information | Attackers may hide command intent |
| Special privileges assigned / admin activity | T1068 - Exploitation for Privilege Escalation | May suggest privilege escalation behavior |
| Suspicious external IP activity | T1071 - Application Layer Protocol | Could indicate command-and-control communication |