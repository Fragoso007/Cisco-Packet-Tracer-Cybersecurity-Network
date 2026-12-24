## Network Topology

![Network Topology](screenshots/network-topology.png.png)


## VLAN Configuration

![VLAN Configuration](screenshots/inter-vlan-routing.png)

## DHCP Configuration

![DHCP Configuration](screenshots/dhcp-configuration.png)

## ACL Security

![ACL Configuration](screenshots/acl-configuration.png)

<html>
<body>
<!--StartFragment--><h1><span>Cisco Packet Tracer – Cybersecurity Network Project</span></h1><h2><span>Project Overview</span></h2><p><span>This project demonstrates the design and configuration of an enterprise-style network using Cisco Packet Tracer.</span></p><p><span>The network separates three departments (IT, Finance, and HR) using VLANs and implements DHCP, inter-VLAN routing, and Access Control Lists (ACLs).</span></p><h2><span>Network Topology</span></h2><p><span>The network includes:</span></p><ul><li><p><span>1 Cisco 2911 Router</span></p></li><li><p><span>4 Cisco 2960 Switches</span></p></li><li><p><span>1 DHCP Server</span></p></li><li><p><span>15 PCs across three departments</span></p></li></ul><h2><span>VLAN Configuration</span></h2>

VLAN 10 – IT

Network: 192.168.10.0/24

Gateway: 192.168.10.1

VLAN 20 – Finance

Network: 192.168.20.0/24

Gateway: 192.168.20.1

VLAN 30 – HR

Network: 192.168.30.0/24

Gateway: 192.168.30.1

<h2><span>Technologies and Configurations</span></h2><ul><li><p><span>VLAN segmentation</span></p></li><li><p><span>DHCP configuration</span></p></li><li><p><span>Router-on-a-stick</span></p></li><li><p><span>Inter-VLAN routing</span></p></li><li><p><span>802.1Q trunking</span></p></li><li><p><span>Extended Access Control Lists (ACLs)</span></p></li><li><p><span>Network connectivity testing</span></p></li></ul><h2><span>Security Policies</span></h2><p><span>ACLs were configured to:</span></p><ul><li><p><span>Allow IT to communicate with Finance and HR.</span></p></li><li><p><span>Allow Finance to communicate with IT.</span></p></li><li><p><span>Allow HR to communicate with IT.</span></p></li><li><p><span>Block communication between Finance and HR in both directions.</span></p></li></ul><h2><span>Testing and Results</span></h2><p><span>The following tests were completed successfully:</span></p><ul><li><p><span>All 15 PCs received DHCP configuration.</span></p></li><li><p><span>Connectivity within the departments was verified.</span></p></li><li><p><span>Inter-VLAN communication was verified.</span></p></li><li><p><span>Finance-to-HR communication was blocked.</span></p></li><li><p><span>HR-to-Finance communication was blocked.</span></p></li><li><p><span>All configured security restrictions worked as expected.</span></p></li></ul><h2><span>Project Files</span></h2><ul><li><p><code><span>Cybersecurity_Network_Project_Final.pkt</span></code><span> – Complete Cisco Packet Tracer project.</span></p></li><li><p><code><span>network-topology.png</span></code><span> – Network topology screenshot.</span></p></li></ul><h2><span>Conclusion</span></h2><p><span>This project provided practical experience in network segmentation, IP addressing, DHCP, routing, and network access control using Cisco Packet Tracer.</span></p><!--EndFragment-->
</body>
</html>
