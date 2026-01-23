In this Lab, I built a Windows Active Directory domain environment and tied together AD DS (Active Directory Domain Services) and DNS. This was done with the following process
#
1. Configured AD01 with a static IP and proper hostname
2. Installed and promoted the server to a Domain Controller, creating a brand-new Active Directory forest called Andrew.local
3. Configured DNS so it could resolve hostnames
4. Created Domain User Accounts, One with admin privileges and one without
5. Joined our wks01 to the domain we created
6. Finally, we verified name resolution, authentication, and domain membership using DNS tools and command-line checks.

# Problems
 - Not connecting the wire of AD01 to the LAN, was connected to WAN instead. 
 - fw01 was named fw1 so when commanding it caused problems.
 - Reverse Lookup Zone was not created correctly so had to be fixed. 

# Commands
 - nslookup 10.0.5.2
 - nslookup fw01-Andrew
 - nslookup Andrew.local
 - whoami
 - hostname