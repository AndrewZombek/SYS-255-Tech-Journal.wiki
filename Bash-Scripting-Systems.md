# Summary
This lab introduced bash scripting fundamentals on a Linux server. Tasks covered parsing system files with awk, writing loop-based scripts, building a ping sweeper, performing DNS lookups with nslookup, using input parameters, and running network scans with nmap. All work was done via SSH on a Rocky Linux VM in a Proxmox environment.

# Steps
 - Deliverable 1 — AWK Parsing (/etc/group)

SSH into the Linux server as a named user and elevate to root
Used a one-liner with awk to parse /etc/group and display the first, third, and fourth fields
Piped output through grep to filter for the wheel group, showing sudo users

 - Deliverable 2 — AWK Parsing (/etc/passwd)

Extended the previous awk one-liner to parse /etc/passwd
Displayed each user's username, UID, GID, home directory, and shell in a labeled format

 - Deliverable 3 — Ping Sweeper (loop.sh)

Wrote a bash script using a for loop to iterate through IPs 192.168.4.1–10
Used ping -c 1 to send a single ping to each host
Filtered out failed pings using exit code checking ($?) and /dev/null redirection
Made the script executable with chmod +x and ran it with ./loop.sh

 - Deliverable 4 — NSLookup Script (nslu.sh)

Wrote a bash script to loop through 10.0.5.1–254
Ran nslookup on each IP and filtered output with grep "name =" and awk to extract just the DNS hostname
Only printed IPs that successfully resolved to a name
Had to install bind-utils first (sudo dnf install bind-utils -y) since nslookup was not installed by default

 - Deliverable 5 — Input Parameters

Modified loop.sh to replace the hardcoded IP prefix with $1 (a command-line input parameter)
Script is now run as ./loop.sh 192.168.4, making the prefix flexible
Demonstrated both the script syntax and output in screenshots

 - Deliverable 6 — nmap Script

Installed nmap with sudo dnf install nmap -y
Wrote a script that prompts the user for nmap parameters using read
Script runs nmap $params 10.0.5.0/24 with the user-supplied flags
Ran a quick scan using the -F flag against the 10.0.5.0/24 network


# Problems Encountered
 - nslookup Not Installed

Running nslookup returned command not found
Attempted systemctl install nslookup which does not work — systemctl is not a package manager
Fix: installed the correct package with sudo dnf install bind-utils -y

 - nslu.sh Produced No Output

Script ran without errors but returned nothing
Cause: no PTR (reverse DNS) records existed for the 10.0.5.x range on the DNS server, so no hostnames could be resolved
Fix: explicitly specified the AD/DNS server IP in the nslookup call and confirmed DNS server address via cat /etc/resolv.conf

 - Ping Sweeper Showed "Name or service not known"

loop.sh printed ping errors instead of clean output
Cause: script was not suppressing stderr or filtering failed results
Fix: redirected output with > /dev/null 2>&1 and used && to only echo hosts that responded