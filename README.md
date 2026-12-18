
# Passive and Active Network Assessment – Lab 07

## Overview
This lab explores the differences between passive and active network assessment and compares outside (non-credentialed) and inside (credentialed) network visibility.

## Tools Used
- Kali Linux
- Wireshark
- Nmap
- Metasploitable

## Lab Activities

### 1. Passive Assessment
- Captured network traffic using Wireshark.
- Observed ICMP echo requests and replies.
- No scanning probes were sent from Kali.

### 2. Active Assessment
- Captured traffic while performing an Nmap TCP scan.
- Observed TCP packets generated during scanning.
- Identified 12 open TCP ports.

### 3. Outside Assessment
- Performed service detection using Nmap.
- Saved scan results in a text file.
- Identified available services on the target.

### 4. Inside Assessment
- Compared outside assessment results with the internal view from Lab 06.
- Observed how internal access provides additional system information.

## Key Findings
- Passive assessment observes existing network traffic without actively probing the target.
- Active assessment sends probes to identify hosts, ports, and services.
- Internal access can provide additional configuration and security information.

## Repository Contents
- `lab7.pdf` – Completed Lab 07 report with screenshots, observations, and conclusion.

## Disclaimer
This lab was conducted in a controlled virtual lab environment for educational purposes. Only scan systems you own or have explicit permission to assess.
