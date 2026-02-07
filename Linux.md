## Overview
- An operating system built by Linus Torvalds (Linus's UNIX)
- Linux itself is technically just a kernel
- multi-user, multi-tasking, networking operating system, with several choices of graphical user environments, office suites, and other applications.
- Stable/Robust yet free
- Open-source
- Family tree of linux distros: https://upload.wikimedia.org/wikipedia/commons/1/1b/Linux_Distribution_Timeline.svg
- Common uses:
	- Server
		- NFS, OpenSSH, HTTPS, NIS, Kerberos, DNS…
	- Network Appliance
		- Firewall
		- IDS
	- Desktop Environments
		- Gnome, Cinnamon
		- XFCE
		- KDE
- Components:
	- The Linux Kernel  
	- Libraries
	- Utilities
	- User Interface

## File permissions
- First Position --> Not a permission; provides context of what item is (file, dir, symbolic link)
- Owner --> applies only the Owner of it
- Group --> applies only the Group that has been assigned to it
- Others --> applies to All Other Users & Groups

- Read --> allow to read file contents
- Write --> allow to write/modify file contents
- Execute --> execute file or view contents of directory
- Positions of Permission Groups with Permission Types: -RWXRWXRWX

- can also use Binary References using 3 integers to set Permission Types
	- R = 4
	- W = 2
	- X = 1
- Ex: Positions of Permission Groups with Permission Types -RWXRWXRWX
- This file’s Permissions Types via Binary would be 777
## Useful Mini-guides
### Configure network interface
1. Run “sudo nmtui”
2. Select “edit a connection”
3. Select your interface
4. Enter in an IP, gateway, DNS server, and search domain.
5. Select “ok”
6. Return to the start menu and select “activate a connection”
7. Deactivate and reactivate the interface you just edited.

### Secure SSH