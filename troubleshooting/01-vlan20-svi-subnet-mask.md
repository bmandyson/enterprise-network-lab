
VLAN 20 Inter-VLAN Routing Fix on M-switch0

Issue:

Hosts on VLAN 20 (10.10.10.64/26) could ping other hosts inside VLAN 20, but pings to VLAN 10 (10.10.10.0/26) and VLAN 30 (10.10.10.128/26) failed.

Why it happened:

Checking interface Vlan20 on M-switch0 showed a /24 mask (255.255.255.0) instead of /26 (255.255.255.192). With /24, 10.10.10.66/24 overlapped both VLAN 10 and VLAN 30, so M-switch0 treated those subnets as directly connected on Vlan20 and sent ARP requests out Vlan20 instead of routing between SVIs.
text

The fix:

M-switch0# configure terminal
M-switch0(config)# interface Vlan20
M-switch0(config-if)# ip address 10.10.10.66 255.255.255.192
M-switch0(config-if)# end
M-switch0# wr

After updating the mask:
• show ip route connected showed three separate /26 blocks: 10.10.10.0/26 (Vlan10), 10.10.10.64/26 (Vlan20), and 10.10.10.128/26 (Vlan30).
• show standby brief showed HSRP group 20 peering on virtual IP 10.10.10.65 with M-SW1 (10.10.10.67/26).
• Pings from VLAN 20 reached 10.10.10.1 and 10.10.10.129 without drops.
