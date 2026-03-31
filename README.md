#Enterprise Network Simulation: Inter-VLAN Routing & Security

Objective: To design and implement a scalable, secure enterprise network with segmented departments and centralized services using Cisco IOS.

Core Features
Segmentation: 4 VLANs (Sales, Marketing, Management, Servers) to isolate traffic and improve security.

Routing: Router-on-a-Stick (RoaS) configuration for inter-departmental communication.

Automation: Dynamic IP allocation via Router-based DHCP pools.

Security: SSH v2 enabled with RSA 1024-bit encryption for remote management, replacing insecure Telnet.

Services: Dedicated Server VLAN hosting an internal HTTP web server.

Verification & Proof of Concept
Inter-VLAN Connectivity: Successfully routed traffic from VLAN 10 (PC0) to VLAN 100 (Server), confirmed by HTTP page load and 0% packet loss on pings.

Routing Table: Verified active sub-interfaces for gateways 192.168.10.1, .20.1, .30.1, and .100.1.

Trunking: Confirmed 802.1Q encapsulation on Switch port Fa0/4.

Configuration Snippets:

Note to Recruiter: I utilized CLI-based configuration for all devices to ensure precision and repeatability.

Bash
Example: Router Sub-interface Configuration
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

Example: SSH Security Setup
ip domain-name lab.com
crypto key generate rsa (1024 bits)
line vty 0 4
 transport input ssh
