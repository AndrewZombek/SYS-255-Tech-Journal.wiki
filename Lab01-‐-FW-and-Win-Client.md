
SYS255 – Lab 01: Virtual Firewall and Windows 10 Configuration
Overview
This lab introduced the basics of building a small enterprise network using Proxmox, pfSense, and a Windows 10 workstation. The goal was to configure a functional LAN/WAN environment, verify connectivity, and document the steps taken.
Objectives
- Learn the Proxmox virtualization environment
- Configure pfSense firewall interfaces
- Assign WAN/LAN IP addresses
- Configure a Windows 10 client
- Test connectivity (ping, tracert, browser)
- Document unfamiliar concepts and commands

Firewall Configuration (fw01)
Interface Assignment
- net0 → WAN
- net1 → LAN
- Verified MAC addresses matched between Proxmox and pfSense
- Assigned vtnet0 = WAN, vtnet1 = LAN
WAN Configuration
- IPv4 Address: 10.0.17.1XX
- Subnet Mask: /24
- Gateway: 10.0.17.2
- DNS: 10.0.17.2
- DHCP disabled
- IPv6 disabled
LAN Configuration
- IPv4 Address: 10.0.5.2/24
- No gateway (pfSense is the gateway)
- DHCP disabled
- IPv6 disabled

pfSense GUI Configuration
General Settings
- Hostname: fw01-andrew
- Domain: andrew.local
- Primary DNS: 8.8.8.8
WAN Settings
- Unchecked “Block private networks”
User Settings
- Set root password

Windows Client Configuration (wks01)
System Setup
- Connected VM to LAN segment
- Renamed system to wks01-andrew
- Created new local admin account
PowerShell Commands Executed
whoami
hostname
ipconfig /all
ping -n 1 google.com
tracert -h 3 champlain.edu

# Commands Used
pfSense Shell
ping 8.8.8.8
ping champlain.edu

Windows Powershell
whoami
hostname
ipconfig /all
ping -n 1 google.com
tracert -h 3 champlain.edu


# Issues Encountered & Resolutions
DNS Resolution Failure
- wks01 could not resolve domain names
- Fix: Set 8.8.8.8 as WAN‑only DNS in pfSense
Learning Proxmox
- Needed time to understand VM networking and interface mapping
Understanding pfSense
- Learned how interface assignment, gateways, and DNS interact


