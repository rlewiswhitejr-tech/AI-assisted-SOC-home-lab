
🛡️ AI-Assisted SOC Home Lab Report

Ronald White Jr.
Graduate Student – Cybersecurity, North Carolina A&T State University

1. Executive Summary

This project demonstrates the development of an AI-assisted Security Operations Center (SOC) home lab designed to simulate real-world cybersecurity monitoring, detection, and analysis. The lab integrates log analysis, Splunk dashboards, Python-based automation, and MITRE ATT&CK mapping to identify and visualize potential threats.

The primary objective was to build practical, hands-on experience in detecting suspicious activity such as brute-force login attempts, PowerShell misuse, and privilege escalation within a controlled environment. By leveraging AI to accelerate detection development and analysis, this project reflects how modern SOC teams enhance efficiency while maintaining analytical accuracy.

2. Objective

The goal of this project was to:

Develop a functional SOC home lab environment
Simulate and detect common cyber threats
Build dashboards for real-time visibility
Apply MITRE ATT&CK framework to detections
Use AI to assist with log analysis, scripting, and detection engineering
3. Tools and Technologies
Splunk – Log ingestion, search, and dashboard visualization
Python – Automation and log analysis
Windows Event Logs – Security and PowerShell logging
AI-assisted tools – Detection logic generation and analysis support
MITRE ATT&CK Framework – Threat classification
4. Lab Architecture

The SOC home lab consists of:

A Windows system generating security logs
Splunk configured to ingest and analyze logs
Custom detection rules built using Splunk SPL
A Python automation tool to parse logs and generate alerts
Dashboards visualizing security events and trends
5. Detection Use Cases
5.1 Brute Force Login Detection
Monitored repeated failed login attempts (Event ID 4625)
Triggered alerts when thresholds were exceeded

MITRE Mapping:

T1110 – Brute Force
5.2 Successful Login After Failures
Identified successful logins (4624) following multiple failures
Indicates potential credential compromise

MITRE Mapping:

T1078 – Valid Accounts
5.3 Suspicious PowerShell Activity
Detected usage of PowerShell with unusual flags (e.g., bypass, no profile)
Monitored script execution behavior

MITRE Mapping:

T1059.001 – PowerShell
5.4 Encoded or Obfuscated Commands
Identified encoded or hidden command execution patterns

MITRE Mapping:

T1027 – Obfuscated Files or Information
5.5 Privilege Escalation Indicators
Monitored Event ID 4672 for elevated privileges

MITRE Mapping:

T1068 – Privilege Escalation
5.6 External Communication / Download Activity
Detected PowerShell-based download behavior

MITRE Mapping:

T1105 – Ingress Tool Transfer
6. Dashboard Development

A centralized Splunk dashboard was created to visualize security activity, including:

PowerShell activity by host
Suspicious command execution
Brute-force login attempts
Timeline of security events
MITRE ATT&CK technique distribution

These dashboards provide real-time visibility into system behavior and help prioritize potential threats.

7. Automation Component

A Python-based SOC automation tool was developed to:

Parse log files
Identify suspicious patterns
Generate alerts in CSV and JSON format
Map detections to MITRE ATT&CK techniques

This demonstrates the ability to automate repetitive SOC tasks and improve detection efficiency.

8. Use of AI

AI was integrated into this project to:

Assist in developing detection logic
Explain log events and security behaviors
Accelerate troubleshooting and scripting
Enhance understanding of cybersecurity concepts

AI was used as a support tool, while maintaining full understanding and control over all detections and outputs.

9. Key Findings
Repeated failed login attempts are a strong indicator of brute-force attacks
PowerShell remains a common method for executing suspicious activity
Encoded commands are often used to obscure malicious intent
Privilege escalation events require immediate attention
Visualization through dashboards improves situational awareness
10. Challenges
Initial difficulty with log ingestion into Splunk
Understanding Windows Event IDs and their significance
Troubleshooting searches returning no results
Learning proper dashboard design and visualization

These challenges were resolved through iterative testing, research, and AI-assisted troubleshooting.

11. Conclusion

This project successfully demonstrates the creation of a functional SOC home lab capable of detecting, analyzing, and visualizing cybersecurity threats. By combining Splunk, Python automation, and AI-assisted analysis, the lab reflects real-world SOC workflows and practices.

The experience gained through this project strengthens skills in threat detection, log analysis, incident awareness, and security operations—directly aligning with the responsibilities of a cybersecurity analyst.
