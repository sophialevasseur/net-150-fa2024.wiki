## **Why Routing**
* Routers are devices that transfer packets between different networks
* IP networks use the Net ID portion of the IP address to identify the specific network
* Routers inspect the Layer 3 header of packets
* Makes decisions based on the IP network address information in the packet


## **Switching and routing tables**
* Switching is layer 2
* Look at layer 2 headers and monitor the mac address
* Switches keep track of MAC addresses and the ports they are on
* Router is layer 3
* Builds table of network ID and the IP of the next router in that direction
* Does not need to know the whole path 


## **Routing tables**
At a minimum, router tables need to have:
* Network addresses: the address of a network
* Subnet mask
* Next hop
* Interface
* May also contain other data like distance and preference if there are more than one entries for the same hop


## **Default route**
* Routers can add a default route to their able
* This route will be used by default if the destination network is not in the table
* This is commonly used to send all internet traffic to ISP
* The way, routers on a network like Champlain only need to know the internal Champlain network


## **How are routing tables built**
* Direct connection: automatically added to table
* Static:
* Network admins can type them into the router configuration 
* Does not scale well
* Dynamic
* Use protocols so that the routers can send routing table information to their neighbors