## **The Mac Adress **
* 6 byte
* 48 bits
* 12 hex dec digits
* 6 pairs of 2 - > ex: aa:bb:cc:11:22:33
* String of 48 1s and 0s
* First 6 show vendor 
* Second 6 show manufacturers
* Mac address provide physical address for the nic


## **Hexadecimal refresher**
* 16 digits
* 0-9
* 10-15 = A-F
* 8 bit byte is frequently shown as a pair of hexadecimal (hex) digits
* Network address configuration:
* Network ID
* Host ID
* Mac Address


## **IP address**
* 32 bit number
* Displayed as 4 8 bit number with dots inbetween
* xxx.xxx.xxx.xxx
* First three are the network ID, host ID is the last 8 bits 
* Only remains 1 if both are 1


## **Network Addressing**
* 3 components to a computers network address:
* Network ID: First part of IP Address
* Think ZIP Code
* Host ID: Second part of IP Address
* Think street address
* MAC Address: Unique to every network adapter
* Also like a street address


## **Network Addressing: IP Address**
* 32-bit number
* Typically displayed as four 8-bit numbers with dots in between called dotted decimal notation
* Each 8-bit number is called an octet
* Binary IP Address: 10000001101010100001001011011100
* Translated to dotted decimal: 129.170.18.220
* IP Address includes both the Network ID (zip code) and Host ID (street address)
* Net ID is always at the beginning of the address

* Tricky bit:
* IP address is always 32 bits but…
* Net ID can be different lengths – anywhere from 8 to 30 bits.
* Host ID is whatever is left over
* Subnet Mask – defines how many bits are in the Net ID
* An organization “owns” 129.170.0.0/16
* This means they can assign any IP address from 129.170.0.1 to 129.170.255.254
* Subnet Masks also written in dotted decimal
* /16 is also 255.255.0.0
* /24 is 255.255.255.0
* Basically – all 1’s for the Network ID


## **OSI and Addressing**
* As we discussed last week – network addresses are added to data in the appropriate “header”
* Layer 3 (Lavender) would have the IP addresses of sender and receiver
* Layer 2 (light green) would have the MAC addresses of the current (source) and next hop (destination)
* We can see this “decoded” in Wireshark


## **Wireshark and Network Analysis**
* Popular tool for “capturing” network traffic
* Also called “sniffing”
* Captures all traffic to and from local host
* Will parse packet “headers” and display the info in an organized way
* Can filter results to show specific sessions, protocols, hosts etc.


## **Running Wireshark**
* View interfaces under “capture”
* Will show you which NIC is processing traffic
* Start Capture – let it run for a bit – stop capture
* View results:
* What type of activity are you seeing?
* Can you interpret the different layers of the OSI model?