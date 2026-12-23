# Simulated Network Incident Report: Port Scan

<div align="center">
🔐 TCPDump Network Incident Investigation & Security Hardening

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-red)
![Network](https://img.shields.io/badge/Focus-Network%20Security-blue)
![TCPdump](https://img.shields.io/badge/Tool-TCPDump-orange)
![Linux](https://img.shields.io/badge/Platform-Linux-black)
![Incident](https://img.shields.io/badge/Practice-Incident%20Response-green)
![Status](https://img.shields.io/badge/Status-Completed-success)
</div>





**Type:** Simulated SOC incident-report exercise. No real system was scanned or contained.

**Skills:** Tcpdump filters, TCP flag analysis, IOC identification, MITRE ATT&CK mapping, incident documentation

## Scenario

A simulated internal host received repeated TCP SYN packets from one source to multiple ports in a short period, consistent with network reconnaissance.

| Field | Simulated Value |
| --- | --- |
| Source IP | 10.10.10.25 |
| Destination IP | 10.10.10.10 |
| Target ports | 22 SSH, 80 HTTP, 443 HTTPS, 445 SMB, 3389 RDP |
| Pattern | Repeated SYN, flags [S], no completed sessions shown |

Example simulated traffic:

```text
IP 10.10.10.25.54321 > 10.10.10.10.22: Flags [S]
IP 10.10.10.25.54322 > 10.10.10.10.80: Flags [S]
IP 10.10.10.25.54323 > 10.10.10.10.443: Flags [S]
IP 10.10.10.25.54324 > 10.10.10.10.445: Flags [S]
IP 10.10.10.10.3389: Flags [S]
## Analysis
```

- One source probing many ports suggests service discovery, not normal application traffic.
- Ports 22, 445, and 3389 are high-value remote-access and file-sharing services.
- SYN packets alone do not prove compromise. Authentication logs, host telemetry, and completed connections must be checked before declaring an incident.

## Tcpdump Filters I Would Use
sudo tcpdump -i any -nn host 10.10.10.25
sudo tcpdump -i any -nn 'tcp[tcpflags] & tcp-syn != 0'
sudo tcpdump -i any -nn dst port 22
sudo tcpdump -i any -nn -w capture.pcap host 10.10.10.25
- `-nn` prevents DNS and service-name lookups that slow capture and obscure IPs and ports.
- Saving to `capture.pcap` preserves evidence for Wireshark review.

## MITRE ATT&CK Mapping

Technique	ID	Relevance
Network Service Discovery	T1046	Probing multiple ports to find services
Active Scanning	T1595	Reconnaissance scanning behavior

## Proposed Response

These are proposed actions for a real case, not actions performed in this simulation.

1. Verify source: authorized scanner, asset inventory, change records.
2. Correlate: firewall logs, SSH/RDP/SMB authentication logs, EDR alerts.
3. Contain if unauthorized: block source at firewall, for example `sudo ufw deny from 10.10.10.25`.
4. Harden: disable unused services, restrict 22/445/3389 to trusted networks, key-based SSH.
5. Validate: `sudo ss -tulpn`, `sudo ufw status verbose`, repeat capture and confirm scan traffic stops.
6. Document timeline, IOCs, decision, and escalation.

## IOCs From Scenario

- Source IP: 10.10.10.25, simulated
- Behavior: rapid SYN probes to 22, 80, 443, 445, 3389

## Lessons Learned

Packet data shows behavior, not intent. A SOC analyst must rule out authorized scanning and correlate network evidence with host logs before containment.

## Limitations

Written simulation only. No live capture, pcap file, firewall change, or host investigation was performed. Next step is repeating this workflow on a real sample pcap and adding capture evidence.

Note fix in traffic block when you paste: last line should be `IP 10.10.10.25.54325 > 10.10.10.10.3389: Flags [S]`

Keep unpinned until real pcap version exists. Want me to plan that real pcap lab next using a free sample capture you can analyze on phone, or finish profile pinning first?.
