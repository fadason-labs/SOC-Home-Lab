# Lab 01: Nmap Service Scan

## Objective
Identify open ports and running services on a target host and assess risk from a SOC analyst perspective.

## Lab Environment
- Attacker: Kali Linux - 192.168.56.104
- Target: Metasploitable - 192.168.56.101
- Network: VirtualBox Host-only (vboxnet0), isolated from the internet

## Method
1. Verified connectivity: `ping 192.168.56.101` - 0% packet loss
2. Ran service version scan: `nmap -sV 192.168.56.101`

## Results
23 open ports, 977 closed ports. Host is up.

Key services found:
- 21 FTP - vsftpd 2.3.4
- 22 SSH - OpenSSH 4.7p1
- 23 Telnet
- 25 SMTP - Postfix
- 53 DNS - ISC BIND 9.4.2
- 80 HTTP - Apache 2.2.8
- 139/445 SMB - Samba 3.X
- 512 exec, 513 login, 514 shell - r-services
- 1524 bindshell - Metasploitable root shell
- 2049 NFS, 3306 MySQL 5.0.51a, 5432 PostgreSQL 8.3
- 5900 VNC, 6000 X11, 6667 UnrealIRCd, 8180 Tomcat

## Risk Analysis
- Critical: Port 1524 gives a root shell with no authentication. Port 21 vsftpd 2.3.4 is a known backdoored version (CVE-2011-2523).
- High: Telnet (23) and r-services (512-514) use cleartext / trusted-host authentication. Databases (3306, 5432) are exposed directly to the network.
- High: VNC (5900), X11 (6000), NFS (2049) and Samba (139/445) expose remote access and file sharing.
- Medium: Web, SSH, DNS and mail services are running very old, unsupported versions with known vulnerabilities.

## SOC Takeaway
A single host exposing 23 services massively increases attack surface. In production I would alert on the bindshell, Telnet, and exposed databases first, isolate the host, and recommend disabling unused services, patching, and restricting access by firewall.

## Status
Completed. Next: investigate one service in depth and document detection.

## Evidence
![Nmap service scan](../screenshots/image.jpg)
