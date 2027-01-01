Branch Internet NAT and default config collision

Issue:

PCs in branch VLAN 10 (192.168.1.10) couldn't get internet traffic to go straight out the branch serial link (203.0.113.6) with NAT, while traffic to HQ 10.10.10.xx went across Tunnel0 without being translated.

Why it happened:

Packet Tracer's factory 819HG-4G-IOX template kept reloading default settings on reboot, including iox (192.168.3.2/24), VirtualPortGroup0 (192.168.1.1/24), and a leftover static NAT rule for port 8443. The same VirtualPortGroup0 192.168.1.1/24 entry on HQ_Router created another connected /24 (AD 0) that pulled return traffic aimed at branch VLAN 10 (192.168.1.0/26) into HQ_Router instead of sending it back across Tunnel0 via OSPF (AD 110).

The fix:

I swapped both Branch_Router and HQ_Router from 819HG-4G-IOX to ISR4321 routers with NIM-2T serial modules so those factory defaults would not come back after a reload. I kept Server-PT ip add 8.8.8.8 and used 8.8.8.1 for ISP_Router default gateway. I used NAT (ACL) matching 192.168.1.0/24 with PAT overload on Branch_Router's outside serial link facing 203.0.113.5 (more in configs/branch-router.cfg).

Check after swapping and saving startup config:

• Reloaded both routers to confirm none of the factory iox, VirtualPortGroup0, or port 8443 NAT lines came back.
• Pinged 8.8.8.8 from 192.168.1.10 and got 4/4 replies at TTL=126
• Checked show ip nat translations and saw 192.168.1.10 translated to 203.0.113.6 across ICMP IDs 53 through 56 (Hits: 4). Packet Tracer leaves the Dynamic mappings line blank even while PAT is working, so I verified with the active entries instead.
• Pinged 10.10.10.10 from 192.168.1.10 and got 4/4 replies at TTL=125 (3 router hops: across Tunnel0 into HQ).
