Ok, now we have the floppy images, getting a system up and running on an emulator should be a piece of cake, right?

Wrong. There seem to be hurdles all over, but with patience they are surmountable. Here's a shortcut through some of them.

### Booting
Even booting off of the first boot floppy turns out to be a challenge. VirtualBox tries, but for some reason the bootloader fails. Presumably it makes assumptions about the underlying hardware that are incompatible with the virtual machine VirtualBox presents. Interestingly (in case you are the curious type), the 1.2M and 1.44 boot floppies behave differently, maybe because of the floppy size, maybe because they are of different age (the 1.2M floppies are from late 1992 or early 1993, the 1.44M floppies are from 1994), but both fail.

On QEMU it's different. The floppies are simply rejected as non-bootable. Unless we add the `-no-boot-chk` option on the QEMU command line. Or - and this is for the curious too - you put the 'standard' boot signature `55AA` in the last two bytes of the boot sector. Somehow Consensys missed that, not completely, but they placed the signature 4 bytes early. Use a hex editor like Hex Fiend to fix it, or simply use the QEMU command line option.

That done, the system boots and configures fine. Notice though that you need to provide a hard disk image for the installation. `qemu-img -create` is good for that, but make that image small, otherwise Consensys will refuse to use it. Sounds weird - and it is, but remember, this is old stuff from a world (technically) very different from ours.

What happens is that when QEMU starts and finds an empty hd image, it assigns CHS-values (Cylinders-Heads-Sectors) depending on the size. Consensys Unix assumes that if the disk claims to have more than 16 heads, something is very wrong. So my first attempt at creating an image, using 512M as the size, failed. Not knowing at the time that I could just reduce the size (to say 200M), I found a working disk image with a partition table telling QEMU that the number of heads was 16. Then I let the Consensys installation vipe the image and start as from scratch.

This command is a good start:
```
qemu-img create -f raw q120m.img 120M
```
We're now ready to boot and start the installation:
```
qemu-system-i386 -no-fd-bootchk -boot order=ac -machine isapc -hda q120m.img -fda Boot/Boot1of3.dd
```
Using the QEMU UI to switch floppies, the installation runs smoothly through the so called Foundation Set (~10 floppies) and a couple more. After that - and long before the installation is complete, the first step is finished and Consensys offers to reboot to continue the process.

This is where the next surprise pops out of the hat like a rabbit. Boot fails:

<img width="720" alt="Skjermbilde 2024-12-10 kl  10 31 49" src="https://github.com/user-attachments/assets/455951d4-48cf-41f7-99ed-58f79e730d2c" />

How about that? I don't have an answer for that yet. I chose to push that one under the carpet for now because there was another way: Convert the disk image to VirtualBox vdi format and boot under VirtualBox. Which turns out to work just fine.

So here we are, needing QEMU to create and populate the disk image, the VirtualBox to use it.

The image boots and the installation process continues. At some point during the process I hit the wrong key and the process terminated which immediately sent the system into 'prepare for a running system' mode. A long (depending on the speed of your system) unattended process which ends with a reboot and a graphic, Motif-based login prompt. I probably chose to make GUI the default user interface during the process:

<img width="644" alt="Skjermbilde 2024-12-12 kl  11 57 31" src="https://github.com/user-attachments/assets/5f69ceee-a5ef-469e-bdd1-c24f43381993" />

Which is fine except I have not been able to get the mouse interface to work, so after logging in I am stuck with this:

<img width="645" alt="Skjermbilde 2024-12-12 kl  09 42 30" src="https://github.com/user-attachments/assets/54a44fb4-a746-4a80-b54c-fcb0768eadc4" />

With no mouse available, the solution is to choose exit in the GUI login dialog - navigating with tab and selecting with the space bar. Which gives a 'normal' CLI login prompt. That said, it is in fact possible to navigate the GUI from the keyboard. It takes some practice, but the combination of the arrow keys, tab/shift-tab, space bar (select) and the single characters denoted by the underscore in the menus - it can be done, at least in the OpenLook GUI.

It's not a pleasure however, and there is now way to get a mouse working inside VirtualBox. That plus the fact that networking is not available, makes VB less than optimal as a platform. Which means we really need to figure out what the problem is with QEMU and disk access. If that can be fixed, we'll have a working graphic subsystem (as PS/2 mouse support is available in QEMU).

Networking however, remain a permanent headache. Consensys Unix supports a number of MCA and ISA interfaces (see below), but now of them are available in QEMU. which means the system remains off line. Good ideas welcome! 

<img width="650" alt="Skjermbilde 2024-12-12 kl  18 38 36" src="https://github.com/user-attachments/assets/8e95a205-2246-497b-a606-07356ac944b6" />

**TBC**

## Hardware support
With no documentation available, installation of a system provides significant clarity as to the system components, hardware support and other capabilities. Here's a number of observations made so far - most of it typical for SVR4 distributions:
### Software
* X11, including development libraries, Motif and OpenLook GUI packages
* Textual graphics libraries
* Adobe Type Manager
* Windowing Korn Shell
* Berkeley (BSD) tools
* Software development tools: C compiler suite, debugger, software packager, Motif/OpenLook development toolkits (MoOLIT)
* Extensive man-page collections for all kinds of tools, file formats, scripts, hardware support and more
* Extensive administration tools 

### Networking

Networking software
 * Full TCP/IP implementation, no DHCP
 * Subsystems: NFS, RFS, RPC, DFS, Networked Graphics (dtnet)
 * Standard (early 90s) Internet tools/daemons - telnet, ftp, r-tools, ping, arp, ifconfig, ... no ssh, no HTTP

Networking hardware support
* Token ring (which interface and bus has not been investigated)
* Ethernet interfaces: 3C503 (ISA), 3C507 (ISA), 3C523 (MCA), WD8003 (ISA), WD EtherCard Plus/A (MCA), Intel EtherExpress 16 (ISA), Intel iMX-LAN/586 (unknown card/bus type)
