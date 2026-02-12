SHORT SUMMARY

In this lab, we configured Active Directory Domain Services (AD DS) and Group Policy. We created a new Organizational Unit (OU) structure called SYS255 with child OUs for Accounts, Computers, and Groups. We added users (Alice, Bob, Charlie), created a security group (custom-desktop), and moved WKS01 into the new Computers OU.

We then created and configured two Group Policy Objects (GPOs). The first was a user policy (sys255-desktop) that removed the Recycle Bin from the desktop for specific users (Alice and Bob) using security filtering. The second was a computer policy (DisableLastLogin) that prevented the last logged-in user from being displayed on the login screen. We verified both policies using gpupdate and gpresult.

SHORT STEPS

Open Active Directory Users and Computers.

Create a new OU named SYS255.

Inside SYS255, create child OUs:

Accounts

Computers

Groups

In SYS255\Accounts, create users:

Alice

Bob

Charlie

Move WKS01 from the default Computers container to SYS255\Computers.

In SYS255\Groups, create a global security group named custom-desktop.

Add Alice and Bob to custom-desktop (do not add Charlie).

User Group Policy (Remove Recycle Bin):

Open Group Policy Management.

Create a new GPO named sys255-desktop linked to the SYS255 OU.

Edit the GPO.

Under User Configuration, enable “Remove Recycle Bin icon from desktop.”

In Security Filtering:

Add custom-desktop.

Remove Authenticated Users.

Add Domain Computers.

Under Delegation → Advanced:

Set Authenticated Users to Deny “Apply Group Policy.”

Log in to WKS01 as Alice to verify the Recycle Bin is removed.

Run gpresult /r to confirm policy application.

Computer Group Policy (Disable Last Login):

Create a new GPO named DisableLastLogin linked to SYS255\Computers.

Set Security Filtering to Domain Computers only.

Edit the GPO.

Enable “Do not display last user name.”

On WKS01, run:

gpupdate /force

gpresult /scope computer /r

Log out and verify the last logged-in user is no longer shown.