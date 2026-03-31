Small Enterprise Network Simulation

Overview:
A hands-on Cisco Packet Tracer project simulating a small enterprise environment with segmented departments, automated addressing, and secure remote management.

Key Technical Features:

VLAN Segmentation: Created 4 distinct VLANs (Sales, Marketing, Management, and Server Farm) to reduce broadcast traffic and improve security.

Router-on-a-Stick (RoaS): Implemented inter-VLAN routing using 802.1Q encapsulation on a single physical link.

DHCP Automation: Configured the Cisco router as a DHCP server with excluded addresses for gateways to automate IP assignment for 30+ potential hosts.

Secure Remote Management (SSH): Disabled insecure Telnet and configured RSA-encrypted SSH access for remote administrative tasks.

Internal Web Services: Hosted a localized HTTP server within a dedicated Server VLAN.

Topology Diagram:
view attached screenshots.

Configuration Snippets:

Note to Recruiter: I utilized CLI-based configuration for all devices to ensure precision and repeatability.

Bash
# Example: Router Sub-interface Configuration
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

# Example: SSH Security Setup
ip domain-name lab.com
crypto key generate rsa (1024 bits)
line vty 0 4
 transport input ssh
