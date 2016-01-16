# Assumptions
1. User has replaced /boot directory with custom contents (cmdline.txt, initramfs)

# Process

## Discovery Phase
1. Raspberry PI is booted
2. Kernel starts
3. Initramfs starts
4. DHCP lease obtained
5. WLNet Dataview instance identified
6. Configuration Downloaded

## Normal boot
1. Raspberry PI is booted
2. Kernel starts
3. Initramfs starts
4. If VPN is configured, start VPN
5. Boot over NFS
6. Mount local persistent storage, if it doesn't exist, create it.
7. If defaults are not in persistent storage create them and reboot
