# Incedent-Report

## 🔐 TCPDump Network Incident Investigation & Security Hardening

"Cybersecurity" (https://img.shields.io/badge/Domain-Cybersecurity-red)
"Network Security" (https://img.shields.io/badge/Focus-Network%20Security-blue)
"TCPDump" (https://img.shields.io/badge/Tool-TCPDump-orange)
"Linux" (https://img.shields.io/badge/Platform-Linux-black)
"Incident Response" (https://img.shields.io/badge/Practice-Incident%20Response-green)
"Status" (https://img.shields.io/badge/Status-Completed-success)

### 📌 Project Overview

This project demonstrates a simulated network security incident investigation using TCPDump, followed by a structured security hardening process.

The objective was to capture and analyze network traffic, identify suspicious communication patterns, investigate potential indicators of compromise, determine the likely attack behavior, and apply security-hardening measures to reduce the attack surface.

The project follows a simplified SOC/Incident Response workflow:

Network Traffic
      ↓
Packet Capture
      ↓
TCPDump Analysis
      ↓
Suspicious Activity Detection
      ↓
Incident Investigation
      ↓
Risk Assessment
      ↓
Security Hardening
      ↓
Validation
      ↓
Incident Report

---

##🎯 Objectives

The primary objectives were to:

- Capture network traffic using TCPDump.
- Analyze TCP/IP communication.
- Identify suspicious network behavior.
- Investigate unusual connections and ports.
- Identify potential Indicators of Compromise (IOCs).
- Reconstruct the incident timeline.
- Assess the potential security impact.
- Apply Linux security-hardening techniques.
- Validate that hardening measures were effective.
- Document the investigation using a professional incident-response format.

---

##🧪 Lab Environment

Component| Configuration
Operating System| Ubuntu Linux
Network Analysis| TCPDump
Packet Analysis| TCPDump / Wireshark
Firewall| UFW
Log Analysis| Linux system logs
Attack Simulation| Controlled lab environment
Virtualization| VirtualBox/VMware
Network| Isolated lab network

«⚠️ Disclaimer: All malicious or suspicious activity described in this project was performed in an authorized and isolated laboratory environment. No real-world systems were targeted.»

---

##🚨 Simulated Incident

Incident ID

"IR-2026-001"

Incident Type

Suspicious Network Communication

Severity

Medium

Status

Contained / Remediated

Attack Vector

Network-based reconnaissance and unauthorized connection attempts.

Affected Asset

Linux-based laboratory server.

---

##📝 Executive Summary

During routine network monitoring, unusual TCP connection activity was identified against a Linux server in the laboratory environment.

TCPDump was used to capture and analyze the traffic. The investigation identified repeated connection attempts against multiple TCP ports originating from a suspicious internal laboratory host.

Further analysis indicated reconnaissance behavior consistent with network/service discovery.

The affected system was subsequently hardened by reducing unnecessary exposed services, strengthening firewall rules, reviewing listening ports, improving SSH configuration, and validating the resulting security posture.

No real-world system or unauthorized production environment was involved.

---

##🔎 Detection

The investigation began after observing an unusual increase in TCP connection attempts.

A TCPDump capture was initiated:

sudo tcpdump -i any -nn

To capture traffic to a file:

sudo tcpdump -i any -nn -w incident_capture.pcap

Traffic was then reviewed for unusual source/destination relationships, repeated connection attempts, and unexpected ports.

---

##🖥️ TCPDump Investigation

###1. Identify Network Interfaces

ip addr

Example:

1: lo
2: eth0

The relevant interface was selected for packet capture.

---

###2. Capture TCP Traffic

sudo tcpdump -i eth0 tcp

This filters the capture to TCP traffic.

---

###3. Monitor Specific Ports

Example:

sudo tcpdump -i eth0 'tcp port 22'

Multiple ports:

sudo tcpdump -i eth0 'tcp port 22 or tcp port 80 or tcp port 443'

---

###4. Investigate SYN Packets

A SYN packet can indicate the beginning of a TCP connection.

sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'

Repeated SYN attempts against multiple destination ports can indicate reconnaissance or scanning activity.

---

##🔬 Example Traffic Analysis

Example simulated traffic:

10.10.10.25 → 10.10.10.10:22
10.10.10.25 → 10.10.10.10:80
10.10.10.25 → 10.10.10.10:443
10.10.10.25 → 10.10.10.10:8080
10.10.10.25 → 10.10.10.10:3306

Observation

The same source host attempted connections to several services on the target host.

This behavior was classified as:

Potential network reconnaissance / service discovery

The activity required additional investigation before determining whether it represented malicious behavior.

---

##🧭 Investigation Methodology

The investigation followed these stages:

Phase 1 — Identification

- Detected unusual TCP traffic.
- Identified source and destination addresses.
- Recorded timestamps.
- Identified destination ports.

Phase 2 — Analysis

- Examined TCP flags.
- Compared connection frequency.
- Identified repeated connection attempts.
- Reviewed listening services.
- Correlated packet activity with system logs.

Phase 3 — Assessment

The activity was evaluated against normal expected laboratory traffic.

Indicators suggesting reconnaissance included:

- Multiple destination ports.
- Repeated connection attempts.
- Short intervals between requests.
- Unexpected source-to-server communication.

Phase 4 — Containment

The suspicious source was isolated within the laboratory environment.

Firewall restrictions were reviewed and unnecessary exposed services were blocked.

Phase 5 — Hardening

The server's attack surface was reduced through service and configuration hardening.

---

##🧰 Security Hardening

###1. Review Listening Services

sudo ss -tulnp

Example output:

LISTEN 0 128 0.0.0.0:22
LISTEN 0 128 0.0.0.0:80

Unexpected services were investigated.

---

###🔥 2. Configure UFW

Check firewall status:

sudo ufw status verbose

Enable UFW:

sudo ufw enable

Set restrictive defaults:

sudo ufw default deny incoming
sudo ufw default allow outgoing

Allow SSH:

sudo ufw allow 22/tcp

Allow HTTP:

sudo ufw allow 80/tcp

Allow HTTPS:

sudo ufw allow 443/tcp

Verify:

sudo ufw status numbered

«Only expose services that are actually required.»

---

###🔐 3. SSH Hardening

Review SSH configuration:

sudo nano /etc/ssh/sshd_config

Recommended security controls include:

PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3

After making configuration changes:

sudo sshd -t

If the configuration passes validation:

sudo systemctl restart ssh

«Before disabling password authentication, ensure that working SSH-key authentication has already been configured.»

---

###👤 4. User Account Review

List local users:

cut -d: -f1 /etc/passwd

Review privileged accounts:

getent group sudo

Remove unnecessary accounts and ensure users have only the privileges required for their responsibilities.

---

###📦 5. System Updates

Update package information:

sudo apt update

Upgrade installed packages:

sudo apt upgrade

Security updates help reduce exposure to known vulnerabilities.

---

###🧹 6. Disable Unnecessary Services

Identify active services:

systemctl --type=service --state=running

If an unnecessary service is identified:

sudo systemctl stop <service>

Disable it from automatically starting:

sudo systemctl disable <service>

---

###📊 7. Review Authentication Logs

Ubuntu authentication logs can be examined with:

sudo tail -f /var/log/auth.log

Search for failed authentication:

sudo grep "Failed password" /var/log/auth.log

This helps identify potential brute-force activity.

---

##🛡️ MITRE ATT&CK Mapping

The simulated activity can be mapped to relevant MITRE ATT&CK concepts.

Activity| ATT&CK Concept
Network reconnaissance| Network Service Scanning
Service enumeration| Network Service Scanning
Repeated authentication attempts| Brute Force
Unauthorized access attempt| Valid Accounts / Credential Access investigation

The exact ATT&CK mapping should be based on the evidence collected rather than assumed from the packet capture alone.

---

##📅 Incident Timeline

09:10 — Unusual network activity detected
09:12 — TCPDump capture initiated
09:15 — Multiple TCP connection attempts identified
09:19 — Source and destination hosts identified
09:24 — Destination ports analyzed
09:30 — Listening services reviewed
09:38 — Suspicious activity classified as reconnaissance
09:45 — Firewall rules reviewed
09:52 — Unnecessary exposure reduced
10:05 — SSH configuration reviewed
10:20 — System updates performed
10:35 — Post-hardening traffic captured
10:45 — Security posture validated
11:00 — Incident marked contained

---

##📈 Before vs After Hardening

Security Area| Before| After
Firewall| Inconsistent rules| UFW policy enforced
Exposed Services| Multiple| Reduced
SSH| Default configuration| Hardened
Root Login| Reviewed| Disabled
Authentication| Reviewed| SSH keys preferred
System Updates| Pending| Updated
Network Monitoring| Manual| TCPDump-based investigation
Logging| Basic| Reviewed during investigation

---

##🔍 Validation

After hardening, network traffic was captured again:

sudo tcpdump -i eth0 -nn

Firewall rules were verified:

sudo ufw status verbose

Listening ports were reviewed:

sudo ss -tulnp

SSH configuration was validated:

sudo sshd -t

The goal was to confirm that:

- Unnecessary ports were no longer exposed.
- Required services remained accessible.
- Firewall policies were active.
- SSH security controls were functioning.
- Suspicious traffic was reduced or blocked.

---

##📌 Indicators of Compromise

For a real incident, the following indicators would be documented:

Source IP:
[LAB-IP]

Destination IP:
[LAB-IP]

Destination Ports:
[PORTS]

Timestamp:
[UTC TIMESTAMP]

Protocol:
TCP

Packet Capture:
incident_capture.pcap

Related Host:
[LAB-HOSTNAME]

«Do not publish real client IP addresses, credentials, internal hostnames, proprietary logs, or other sensitive information in a public repository.»

---

##🧠 Key Findings

The investigation demonstrated that:

1. Network traffic can provide valuable evidence during incident response.
2. TCP connection patterns can reveal potential reconnaissance behavior.
3. Reviewing listening services helps identify unnecessary attack surface.
4. Firewall policies should follow the principle of least privilege.
5. SSH should be hardened against unauthorized access.
6. Packet capture should be correlated with host-level logs for stronger conclusions.
7. Security hardening should be followed by validation.

---

##🛠️ Tools Used

- TCPDump — Network packet capture and analysis
- Wireshark — Packet visualization and deeper protocol analysis
- Linux — Investigation and hardening environment
- UFW — Host-based firewall
- ss — Network socket and listening-port investigation
- systemctl — Service management
- grep — Log analysis
- MITRE ATT&CK — Threat behavior mapping
- VirtualBox/VMware — Isolated lab environment

---

##📂 Project Structure

tcpdump-incident-response/
│
├── README.md
│
├── incident-report/
│   └── incident-report.pdf
│
├── captures/
│   └── incident_capture.pcap
│
├── evidence/
│   ├── tcpdump-output.png
│   ├── wireshark-analysis.png
│   ├── firewall-rules.png
│   ├── listening-ports.png
│   └── authentication-logs.png
│
├── hardening/
│   ├── ssh-hardening.md
│   ├── firewall-hardening.md
│   └── service-hardening.md
│
└── documentation/
    ├── timeline.md
    ├── findings.md
    └── remediation.md

---

##📸 Evidence

Add screenshots from your own authorized lab environment.

Recommended evidence:

TCPDump Capture

"TCPDump Capture" (evidence/tcpdump-output.png)

Wireshark Analysis

"Wireshark Analysis" (evidence/wireshark-analysis.png)

Firewall Configuration

"Firewall Rules" (evidence/firewall-rules.png)

Listening Services

"Listening Ports" (evidence/listening-ports.png)

---

##🎓 Skills Demonstrated

This project demonstrates practical experience with:

Network Security

- TCP/IP analysis
- Network traffic monitoring
- Port analysis
- Packet capture
- Network reconnaissance detection

Incident Response

- Incident identification
- Evidence collection
- Timeline reconstruction
- IOC identification
- Impact assessment
- Containment
- Remediation
- Validation

Linux Security

- SSH hardening
- Firewall configuration
- Service management
- Authentication-log analysis
- Attack-surface reduction

Security Operations

- Alert investigation
- Log correlation
- Threat assessment
- Security documentation
- MITRE ATT&CK mapping

---

##💡 Lessons Learned

This investigation reinforced the importance of combining network-level visibility with host-level security controls.

TCPDump provides lightweight and powerful visibility into network communications, but packet data alone does not always prove malicious intent. Network evidence should therefore be correlated with authentication logs, running services, system activity, and other available telemetry.

Security hardening is also most effective when it follows an evidence-based assessment of the system's actual attack surface.

---

##🚀 Future Improvements

Future versions of this project could include:

- Suricata IDS integration
- Zeek network monitoring
- Splunk/ELK SIEM integration
- Automated IOC extraction
- Python-based packet analysis
- Automated firewall response
- Centralized log collection
- MITRE ATT&CK dashboard
- Real-time alerting
- Detection engineering rules

---

##⚠️ Ethical & Legal Notice

This project was created for educational and authorized cybersecurity testing purposes.

All scanning, packet capture, attack simulation, and security testing should be performed only against systems you own or have explicit permission to test.

Never use these techniques against unauthorized systems or networks.

---

##👨‍💻 Author

Yoggys Digital Graph

Cybersecurity | Network Security | Threat Analysis | Graphic Design

GitHub:
"https://github.com/Yoggys-Graph"

Portfolio:
"https://yoggys-graph.github.io/Dre-Portfolio/"

---

##⭐ Portfolio Value

This project demonstrates the ability to move beyond simply running cybersecurity tools and instead follow a complete security workflow:

        DETECT
           ↓
      INVESTIGATE
           ↓
        ANALYZE
           ↓
       IDENTIFY
           ↓
       CONTAIN
           ↓
       HARDEN
           ↓
       VALIDATE
           ↓
       DOCUMENT

This is the type of workflow expected from a SOC Analyst / Cybersecurity Analyst working with network security incidents.