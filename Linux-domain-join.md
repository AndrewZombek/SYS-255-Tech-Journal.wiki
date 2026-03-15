In this lab I joined the Linux web server (web01) to the Active Directory domain andrew.local.
This allows domain users to authenticate to the Linux machine using their Active Directory credentials.

# Steps performed:

Installed required packages:

sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd

Verified DNS configuration:

cat /etc/resolv.conf

Joined the domain:

realm join andrew.local -U administrator

Verified the domain join:

realm list

Tested authentication with a domain user.

# Result:
The Linux server successfully joined the Active Directory domain and domain users can authenticate.
