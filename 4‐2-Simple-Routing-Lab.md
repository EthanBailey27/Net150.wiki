
In this lab, I explored the configuration of a simple routed network using Packet Tracer. The primary objectives were to observe Layer 2 header changes as a packet traverses a router and to understand the significance of the default gateway in networking.

To begin with, I assigned specific IP addresses and subnet masks to three PCs within the network. The subnet mask, such as 255.255.255.0, determines the network portion of an IP address and the host portion. It helps in identifying which part of an IP address is the network ID and which part is the host ID.

Setting the gateway address on a workstation in Packet Tracer involved navigating to the Config tab of the PC, selecting 'Settings,' and entering the gateway IP in the designated field while ensuring the 'Static' button was selected. The gateway IP serves as the entry and exit point for traffic leaving or entering a network.

Next, I configured the interfaces of a multilayer switch to match the gateway IPs defined for each PC. This step involved assigning specific IPs to each interface, such as FastEthernet0/1, FastEthernet0/2, and FastEthernet0/3, with corresponding gateway IPs like 192.168.1.1, 192.168.2.1, and 192.168.3.1, respectively. Each interface required its unique address due to their distinct nature.

After configuring the network, I tested the connectivity by pinging PC1 and PC2 from PC0. Successful pings indicated that the network setup was correct, and communication between devices was functioning as expected.

Transitioning to Packet Tracer Simulation Mode, I clicked on the Simulation button to enter the simulation environment. To filter the types of packets displayed, I clicked on the 'Show All/None' button, accessed the 'Edit Filters' option, and checked the ICMP box in the IPv4 tab. This allowed me to focus on specific packet types, such as ICMP packets, during simulation.

During the simulation, I observed that the Destination MAC address of the packet arriving at the switch matched the Source MAC address of the packet leaving the switch. This symmetry in MAC addresses occurs because the switch forwards packets based on MAC addresses within the same network segment, ensuring efficient data transmission within the local network.

Overall, this lab provided valuable insights into configuring a simple routed network, understanding the role of gateways, and simulating network traffic to analyze packet behavior in a controlled environment.

![Souce and destnation](https://github.com/EthanBailey27/Net150/assets/143431574/9ca70a46-4321-4cf0-b593-64ce68bcc78e)
![pings](https://github.com/EthanBailey27/Net150/assets/143431574/d8c194e9-00d1-49e2-9f9f-b0d6d1876910)

