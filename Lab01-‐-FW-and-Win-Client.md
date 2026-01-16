
SYS255 – Lab 01: Virtual Firewall and Windows 10 Configuration
Overview
Configuring A firewall in Proxmox and workstation. This lab is helpful for building a foundation when starting to use Proxmox.

When starting, we setup a second network device which is a LAN. Along with that we obtain a MAC address. 
Then we power on the console of fw01. This allows us to put in a sequence of code to assign our WAN and LAN interfaces.
Next we set an interface IP address in the console. 
Then we enter the wk01 and set it to our name.
Then you make yourself an admin inside of the workstation
After doing so you check by using the whoami and hostname commands
Then you set up the IP network settings with your IP address and the default gateway
Then you set up Pf sense by typing the gateway into your google and setting up the wizard with hostname, domain and primary DNS
Finally finish with the deliverables and make sure everything worked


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


