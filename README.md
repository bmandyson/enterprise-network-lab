## Enterprise Multi-Site Lab Summary
![Enterprise Multi-Site Topology](topology-screenshot.png)
### Topology & Addressing
* **Main site VLANs:** Segmented user and guest networks into `/26` subnets (`10.10.10.0/26` for VLAN 10, `10.10.10.64/26` for VLAN 20, and `10.10.10.128/26` for VLAN 30), with centralized DHCP served from `10.10.10.135`.
* **Branch site VLANs:** Configured router-on-a-stick subinterfaces on `Branch_Router` for VLAN 10 (`192.168.1.0/26`, gateway `192.168.1.1`), VLAN 20 (`192.168.1.64/26`), and native/management VLAN 99 (`192.168.1.128/26`), relaying DHCP requests to `10.10.10.135`.
* **WAN & GRE overlay:** Connected the branch and main sites over a GRE tunnel (`Tunnel0` / `Tunnel10` on `10.10.255.0/30`) alongside a gateway of last resort (`203.0.113.5`).

### Routing, Filtering & Troubleshooting
* **ACL review (`Block-GUESTS`):** Verified `/26` wildcard masks (`0.0.0.63`) covering VLAN 10 and VLAN 20 plus UDP `bootps`/`bootpc` (`67`/`68`) rules for DHCP server `10.10.10.135`, and confirmed an unassigned host IP (`10.10.10.11`) accounted for failed pings when gateway `10.10.10.1` replied.
* **OSPF adjacency diagnostics:** Checked Router IDs (`10.10.10.193` on `M-Switch0` and `203.0.113.1` on `Router2`), Area 0 `BROADCAST` network type, and Hello/Dead timers (`10`/`40`), isolating a 40-second neighbor flap tied to advertising `Tunnel10` inside Area 0.
* **Duplicate IP cleanup on `Branch_Router`:** Identified and removed the built-in Cisco IOx default configuration (`192.168.3.0/24` block and conflicting `192.168.1.1` overlap) that collided with the branch VLAN 10 gateway, while narrowing down remaining branch VLAN 10 DHCP behavior.

### SSHv2 & Device Hardening
* **Credential hashing & obfuscation:** Configured a hashed privileged EXEC secret, enabled reversible password obfuscation for plain-text config passwords, and replaced raw hex input with a local user account (`MNDY`) stored with a hashed secret.
* **VTY access control:** Restricted virtual terminal lines (`0`–`15`, adjusting for router line ranges where needed) to authenticate against the local user database and accept SSH only, disabling Telnet.
* **Per-device SSHv2 setup:** Ordered global hardening settings before VTY line configuration for clean rollouts, paired with unique hostnames, an IP domain name, 1024-bit (or larger) RSA key pairs, and explicit SSHv2 enforcement on each router and switch.


- **Topology file:** [`lab/enterprise-network-lab.pkt`](lab/enterprise-network-lab.pkt)
- **Packet Tracer version:** 9.0.0.0810
