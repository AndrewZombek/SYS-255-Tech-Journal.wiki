In this lab, we set up a simple Linux system inside our dhcp01. 
# Lab Order
- Networking dhcp01
- Adding a privileged user
- Networking Test
- DNS Setup
- Remote Access from ad01
- Getting around and sudo
- History

# Commands used

**Networking / system setup**

- nmtui
- hostnamectl set-hostname dhcp01-yourname
- ip a
- ip route
- ping google.com
- ping ad01
- ping fw01

**User and privilege management**

- useradd yourusername
- passwd yourusername
- usermod -aG wheel yourusername
- groups
- sudo
- sudo -i
- exit
- whoami

**SSH access**

- ssh yourusername@dhcp01

**Directory navigation & file system**

- pwd
- cd /home
- ls
- cd ..
- ls -l
- man hier
- cd ~
- mkdir sys255
- cd sys255

**Package management**

- dnf install tree
- sudo dnf install tree

**Command history & hidden files**

- history
- ls
- ls -la
- cat ~/.bash_history

# Problems encountered
root vs normal user problems
