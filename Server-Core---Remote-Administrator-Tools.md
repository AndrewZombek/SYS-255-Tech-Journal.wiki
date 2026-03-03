# Summary 
In this lab, I configured a Windows Server Core machine (FS01) as a file server, joined it to my Active Directory domain, and managed it remotely from my domain controller (AD02) using Remote Server Administration Tools (RSAT). I then created a shared folder with group-based permissions and used Group Policy to automatically map a network drive for authorized users.
# Key Concepts
- What is Windows Server Core?
Server Core is a minimal installation option for Windows Server that has no GUI (no desktop, no Start menu). You manage it entirely through the command line or remotely. It has a smaller attack surface, uses fewer resources, and is common in enterprise environments where servers are managed remotely rather than logged into directly.
 - What is RSAT?
Remote Server Administration Tools (RSAT) is a feature you install on a Windows Server or workstation that lets you manage other servers without logging into them directly. In this lab, I installed RSAT on AD02 so I could manage FS01's file services from there — the way it would be done in a real enterprise environment.
 - NTFS Permissions vs. Share Permissions
This is one of the most important and commonly misunderstood concepts in Windows administration:
NTFS PermissionsShare PermissionsApplies toLocal AND remote accessRemote (network) access onlySet onThe file/folder itselfThe share objectWhen both existMost restrictive winsMost restrictive wins
Key rule: If you give a user Full Control on the share but Read-only on NTFS, they get Read-only. Both layers must allow access for it to work. This is why it's common practice to set Share Permissions to "Everyone - Full Control" and control access entirely through NTFS permissions.
 - What is a Security Group?
A Security Group in Active Directory is a collection of users that can be assigned permissions as a unit. Instead of assigning permissions to each user individually, you assign them to the group and add users to it. In this lab, I created a Sales-Users group and added Alice to it (not Bob), then granted the group access to the Sales share.
 - What is Group Policy (GPO)?
Group Policy is a feature of Active Directory that lets administrators push settings and configurations to users and computers across the domain automatically. A Group Policy Object (GPO) contains a set of rules. In this lab, I used GPO with item-level targeting to automatically map the S:\ drive to \\fs01-andrew\sales — but only for users in the Sales-Users group.
 - What is Item-Level Targeting?
Item-level targeting lets you apply a Group Policy Preference to only a subset of users or computers based on criteria like group membership, IP address, OS version, etc. Without it, a drive mapping GPO would apply to everyone. With it, I was able to scope the S:\ drive mapping to only members of Sales-Users.