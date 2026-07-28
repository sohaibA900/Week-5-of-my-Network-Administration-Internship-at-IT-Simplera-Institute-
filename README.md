# Week 5 — Enterprise Services Infrastructure Deployment

**Intern:** Sohaib Ahmad — Network Administration Intern
**Supervisor:** Jawad Qayum — Senior Network Administrator (CCNA/CCNP Enterprise)
**Company:** IT-Simplera Institute
**Tool:** Cisco Packet Tracer
**Deadline:** 1 August 2026

## Overview

This project deploys a centralized enterprise services infrastructure supporting three departments (Sales, HR, IT) through a single multiservice server. Services implemented: **DHCP, DNS, HTTP/HTTPS, FTP, TFTP, NTP, Syslog, SNMP.**

## Topology



## IP Addressing

| Segment     | VLAN | Subnet            | Gateway         |
|-------------|------|--------------------|-----------------|
| Sales       | 10   | 192.168.10.0/24    | 192.168.10.1    |
| HR          | 20   | 192.168.20.0/24    | 192.168.20.1    |
| IT          | 30   | 192.168.30.0/24    | 192.168.30.1    |
| Server Farm | —    | 192.168.100.0/24   | 192.168.100.1   |

Server0: `192.168.100.10`

## Files in this repository

| File | Description |
|---|---|
| `Week5_Report.docx` | Full project report — topology, configs, verification, troubleshooting, conclusion |
| `Week5-Topology.pkt` | Cisco Packet Tracer project file |
| `R1-config.txt` | Full running-config for R1 |
| `SW1-config.txt` | Full running-config for SW1 |
| `screenshots/` | Verification screenshots (DHCP, DNS, HTTP/HTTPS, FTP/TFTP, NTP, Syslog, SNMP, ping/traceroute) |

## Services
