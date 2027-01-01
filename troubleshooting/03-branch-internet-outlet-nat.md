Branch Internet NAT and Tunnel0 Traffic

Issue:

A PC in branch VLAN 10 (192.168.1.10) could not ping 8.8.8.8 out the branch serial link (203.0.113.6) with NAT. and could not communicate to HQ (10.10.10.10) over Tunnel0.

Why it happened:

The default 819HG-4G-IOX config collided with the 192.168.1.0/26 network on both Branch_Router and HQ_Router. After a reload, that default IOX setup brought back VirtualPortGroup0 (192.168.1.1/24), iox (192.168.3.2/24), and a default static NAT rule for port 8443. Having 192.168.1.1/24 connected on both HQ and Branch routers (AD 0) broke return routes for branch VLAN 10 (192.168.1.0/26) instead of letting OSPF (AD 110) send traffic back over Tunnel0.

The fix:

I swapped Branch_Router and HQ_Router from 819HG-4G-IOX to ISR4321 routers with NIM-2T serial modules so the default IOX config would not come back on reload. I kept Server-PT (8.8.8.8) using 8.8.8.1 on ISP_Router as its default gateway, and used NAT (ACL) for 192.168.1.0/24 with PAT overload on the outside serial link facing 203.0.113.5 (exact interface name is in configs/branch-router.cfg).

Check after swapping and saving startup config:

• Reloaded both routers to view the running config and make sure the default IOX, VirtualPortGroup0, and port 8443 NAT lines stayed gone.
• Pinged 8.8.8.8 from 192.168.1.10 and got 4/4 replies at TTL=126 (2 router hops: Branch_Router to ISP_Router).
• Checked show ip nat translations and saw 192.168.1.10 translated to 203.0.113.6 on ICMP IDs 53 through 56 (Hits: 4). Packet Tracer leaves the Dynamic mappings line blank even while PAT works, so I checked the active entries instead.
• Pinged 10.10.10.10 from 192.168.1.10 and got 4/4 replies at TTL=125 (3 router hops: over Tunnel0 into HQ).
