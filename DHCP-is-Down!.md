# SUMMARY
 
The DHCP server was removed from the environment, causing all DHCP leases to
fail. Workstation wks-assessment lost its IP address and fell back to an APIPA
address (169.254.187.122), preventing it from communicating on the domain.
The fix was to install and configure the DHCP Server role on the existing
Windows Member Server FS01-ANDREW (10.0.5.8), authorize it in Active Directory,
and create a scope matching the original server's network parameters so that
wks-assessment could obtain a valid lease and rejoin the domain.

# STEPS

 
1. Identified the problem by running ipconfig /renew on wks-assessment and observing the error: "unable to contact your DHCP server. Request has timed out."
 
2. Logged into the AD server (VM 125501127 - ad-assessment-andrew.zombek) via the Proxmox console.
 
3. Opened Server Manager and navigated to the DHCP section. Added FS01-ANDREW (10.0.5.8) to DHCP

 
4. Attempted to access DHCP management tools via Tools menu but DHCP did not appear. Resolved this by installing the DHCP Remote Server Administration Tools on the AD server.
 
5. Inside DHCP management, make a scope with default gateway, and parameters of start range 150 - end range 200. 
 

6. Returned to wks-assessment and ran the following to obtain a new lease:
 
      ipconfig /release
      ipconfig /renew
      ipconfig /all
 
7. Confirmed wks-assessment received a valid IP address from FS01-ANDREW
    with correct gateway and DNS settings matching the original configuration.
 

# PROBLEMS

 
Problem 1: DHCP Tools missing from Server Manager Tools menu on AD server.
  - The DHCP management snap-in was not installed on the AD server.
  - Fix: Installed RSAT-DHCP feature via PowerShell using
    Install-WindowsFeature -Name RSAT-DHCP.
 
Problem 2: Event ID 10020 - DHCP service not authorized in Active Directory.
  - Even though the DHCP role was installed on FS01, it was refusing to
    hand out leases because it was not authorized in AD.
  - Fix: Ran Add-DhcpServerInDC on FS01 to authorize it.
 
Problem 3: Could not access FS01 remotely via Server Manager credentials.
  - Server Manager prompted for credentials when trying to manage FS01-ANDREW
    and the correct account format was unclear.
  - Fix: Used domain\administrator format (andrew\administrator) with the
    domain admin password to authenticate successfully.
 
Problem 4: wks-assessment stuck on APIPA address after multiple renew attempts.
  - ipconfig /renew continued to time out until the scope was authorized
    and activated on FS01.
  - Fix: Once authorization and scope activation were completed, running
    ipconfig /release followed by ipconfig /renew successfully obtained
    a lease from FS01-ANDREW.