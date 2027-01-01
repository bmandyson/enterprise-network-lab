Branch VLAN 10 DHCP Overlap With Default VirtualPortGroup0

Issue:

PCs in branch VLAN 10 (192.168.1.0/26, gateway 192.168.1.1) were not getting leases from the HQ DHCP server (10.10.10.135).

Why it happened:

When I checked for duplicate IP addresses across the Layer 3 switches and routers, I caught Packet Tracer's factory 819HG-4G-IOX template putting 192.168.1.1/24 on VirtualPortGroup0 along with a default local DHCP pool. The same leftover VirtualPortGroup0 192.168.1.1/24 entry was also sitting on HQ_Router after reload, creating a connected /24 (AD 0) that swallowed return traffic aimed at branch VLAN 10 (192.168.1.0/26) instead of sending it back across Tunnel0 via OSPF (AD 110).

The fix:

Because the 819HG-4G-IOX template reloaded its factory iox (192.168.3.2/24) and virtual-port defaults on reboot, I replaced both HQ_Router and Branch_Router with ISR4321 routers plus NIM-2T serial modules and kept branch VLAN 10 relaying to 10.10.10.135.

Check after swapping and saving startup config:
• Reloaded both routers to confirm no VirtualPortGroup0 or 192.168.1.1/24 factory route came back.
• Renewed DHCP on a branch VLAN 10 PC and verified it pulled an address in 192.168.1.0/26 with gateway 192.168.1.1 from 10.10.10.135.
