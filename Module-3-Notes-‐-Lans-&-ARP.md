## **Local area network**
* A LAN allows connections of devices on the same local network
* This means that devices on a LAN can only communicate “NIC-to-NIC”
* Network interface card — > NIC
* NICs will only pay attention to packets with its own MAC address as the Destination MAC
* OR - Layer 2 Broadcasts with all FFs in the Destination MAC


## **Lan -  HUBS**
* LANs have evolved from using a linear bus: 
* And then to a “star” bus - which really took the linear model and put it in star from with hubs


## **Hubs**
* Hubs are dumb layer 1 devices
* They do not inspect any packet addresses - just send all packets out all ports
* The NICs will accept or discard based on the MAC


## **LAN devices - switches**
* Most modern LANs use a “switched star” topology
* In these networks, “switches” connect devices
* Switches are layer 2 devices - and inspect packets for mac addresses
* Keep track of which MAC addresses areconnected to which physical ports


## **Switch lookup table**
* SWITCHES STORE MAC addresses and Port information in a table
* Different names for table
* CAM table
* MAC table
* Lookup table


## **How do switches build tables**
* Learn addresses by watching packets
* When switch is first turned on, it acts like a hub until table is built
* When switches don't know a MAC
* Will flood out all ports (like a hub)


## **Hubs vs switches**
Ethernet Hubs
* Layer 1 device - examine only bits
* Whatever comes in one interface is forwarded out to all other interfaces except the one it came in on
* Half duplex interfaces - only one device can send or we have a collision

Ethernet switches
* Layer 2 device - examine ethernet frames
* Mac address table - filter or flood ethernet frames
* Flood - ethernet broadcasts and unknown unicasts 
* Unknown unicast is when the destination MAC addresses is not in the switches in the MAC address table
* Full duplex  interface - can both send and receive at the same time - no collisions


## **How do systems in a LAN find each other mac addresses **
* They ask with ARP
* Address resolution protocol
* NICs only pick up packets with their MAC addresses


## **ARP Cache**
* It would be inefficient to ARP broadcast for the same IP address over and over again
* Operating systems use ARP cache to store the mac address of recently resolved IP addresses
* The ARP command will show info on the cache


## **Mac addresses and default gateway**
* When you send a letter - the address on the envelope (ip address) doesnt change as it goes across the country - but…
* The postal service has to route the mail to each sorting center along the way


## **ARPA and Default Gateway**
* What happens when a system tries to connect to a system on a different network
* The system sends an ARP request to the default gateway 
* The layer 2 header( Source and Destination MAC) is always addressed for direct NIC-NIC communication
* So even if the packet is intended for Google, the destination MAC will always be next to NIC
* As a packet crosses networks - layer 3 header (IP ) stays the same but 
* The layer 2 header (MAC) is re-written as it crosses each router


## **ARP and Broadcast domains**
* How large can networks be
* On modern networks , ARP and other broadcasts will cause problems with more than a few thousand hosts
* One of those reasons we create different networks (zipcode)
