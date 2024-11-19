**# Routing**
* Difference between switching and routing tables
* Switching is Layer 2
- *Look at Layer 2 headers and monitor the MAC address
- *Switches keep track of MAC addresses and the ports they are on
- *Will forward packets to the appropriate port based on MAC
* Routing is Layer 3
- *Builds table of Network IDs and the IP of the next router in that direction
- *Inspects packets for NetID of IP address and forwards to next router on the way

* Contents of a routing table
- Network Address: The address of a network
- Subnet Mask: The subnet mask for that network – so it knows how many bits are in the Net ID
- Next Hop: IP address of a neighboring router it can send the packet it to to reach the network
- Interface: Which of the routers own physical interfaces it can send the packet out of to reach the Next Hop
- May also contain other data like distance (how many hops to the network) and preference if there are more than one entries for same route

* Static vs Dynamic Routing
- Static: Routers ask out for certain ip addresses
- Dynamic: Use protocols so that the routers can send routing table information to their neighbors

**# VLANs**
* Definition of VLAN
- A group of devices on one or more LANs that are configured to communicate as if they were attached to the same wire,
- When in fact, they are located on a number of different LAN segments.

* Benefits of VLANs
- VLANs are based on logical instead of physical connections, they are extremely flexible

* VLANs and layer 3
- Traffic cannot pass directly to another VLAN (between broadcast domains) within the switch or between two switches. To interconnect two different VLANs, you must use routers or Layer 3 switches

* Access vs Trunk Ports
- An access port is for end-devices. Can only be assigned a single VLAN
- Trunk ports carry multiple VLANs and are used to connect switches. Allows for the VLANs to span across multiple switches.


**# Wireless Networking**
* Benefits of Wireless Networks
- Scalability, Modular, Cost-effective

* 802.11 Wireless Standards
- Defines the Physical (PHY) layer, How the 1’s and 0’s move through the air
- Defines the Medium Access Control (MAC) Layer, Layer 2 addressing and Collision Avoidance

* Access Point
- transmit/receive unit (transceiver) that interconnects data from the wireless LAN to the wired network.

* SSID
- Service set Identifier
- used to identify what wireless data traffic is allowed to connect to the network.
- The access point uses the SSID to determine if the client is to become a member of the wireless network. 

* WI-FI Channels
- 2.4 GHz, 5 GHz
- 1, 6, and 11
