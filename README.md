# Nmap Scanning Techniques Comparison Lab

## Overview

This project compares multiple Nmap scanning techniques against a Metasploitable target in a controlled lab environment.

The exercise focused on TCP Connect scanning, SYN scanning, and Aggressive scanning, with packet-level validation performed through Wireshark.

The goal was to understand how each scan behaves on the network, how TCP flags differ, and how service and OS fingerprinting are exposed during reconnaissance.

## Environment

- Attacker: Kali Linux
- Target: Metasploitable 2
- Tools: Nmap, Wireshark, Netcat

## Activities Performed

- TCP Connect scan on ports 1-1023
- SYN scan to observe half-open behavior
- Aggressive scan for OS, version, script, and traceroute detection
- Packet inspection in Wireshark
- Verification of open services and TCP flags

## Key Findings

- TCP Connect scan completed the full three-way handshake.
- SYN scan identified open ports without fully establishing the connection.
- Aggressive scan revealed Linux 2.6.x and legacy services such as vsftpd 2.3.4, Apache 2.2.8, Samba 3.0.20, and OpenSSH 4.7p1.
- Wireshark confirmed the expected TCP flag behavior for each scan type.

## Skills Demonstrated

- Network reconnaissance
- Port scanning
- Service enumeration
- OS fingerprinting
- Packet analysis
- TCP/IP understanding
- Security assessment

## Outcome

The lab successfully demonstrated the differences between TCP Connect, SYN, and Aggressive scans, and validated the results through Wireshark analysis.
## Author

Nouman J Nizami
