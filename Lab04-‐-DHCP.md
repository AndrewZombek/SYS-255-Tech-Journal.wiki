# Summary: 
This lab configures a Rocky Linux server as a DHCP server. You SSH into dhcp01 from ad01, install DHCP services, edit the dhcpd.conf file, start and enable the service, and configure the firewall. Then you switch WKS01 to DHCP, verify it receives correct network settings, check DHCP logs, and capture DHCP packets in Wireshark. The lab ends with modifying lease times and exploring additional DHCP options.
# Steps:
- SSH into dhcp01
- Disable IE Enhanced Security on AD01.
- Install PuTTY or use PowerShell SSH.
- Connect to dhcp01 using SSH.

- Install DHCP server
Run: sudo dnf install dhcp-server -y
- Configure DHCP
- Become root with sudo -i
- Backup config: cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
- Edit dhcpd.conf using vi
- Add subnet, router, DNS, range, and domain-name
- Start and enable DHCP service
Run:
systemctl start dhcpd
systemctl status dhcpd
systemctl enable dhcpd
- Configure firewall
Run:
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --reload
firewall-cmd --list-al

- Configure WKS01 as DHCP client
- Change NIC from static to DHCP
- Run ipconfig /all
- Verify DHCP server, IP address, gateway, DNS, and domain
- Check DHCP logs on dhcp01
Run: sudo cat /var/log/messages | grep wks01-yourname
- Wireshark capture on WKS01
- Capture on Ethernet0
- Run ipconfig /release then ipconfig /renew
- Filter traffic using udp.port == 67
- Observe the four DHCP messages (DORA)
- Modify lease times
Add to dhcpd.conf:
default-lease-time 3600
max-lease-time 14400
Restart service with systemctl restart dhcpd
