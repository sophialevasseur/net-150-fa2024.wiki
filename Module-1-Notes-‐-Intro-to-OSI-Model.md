## **OSI Model**
* Open Systems Interconnection (OSI)  is a network protocol framework that uses 7 layers
* The 7 layers define the different stages that data must go through to travel from one device to another over a network


## **OSI Layers**
7th. Application Layer

6th. Presentation Layer

5th. Session Layer

4th. Transport Layer

3rd. Network Layer

2nd. Datalink Layer

1st.Physical layer


## **Layer Analogies**
* 7-1 Analogy- All people seem to need data processing
* 1-7  Analogy- Please do not throw sausage pizza away


## **Application Layer (Layer 7)**
* Network: The data that the computer is sending/receiving
* “I would like to view the webpage [www.google.com](http://www.google.com/)”
* Letter:The body of the letter
* “To whom it may concern, I would like to commend your organization for the excellent service I received…”


## **Presentation Layer (Layer 6)**
* Network: Compression, encryption, other encoding
* Letter: Is it in code, abbreviated (texting) 


## **Session Layer (Layer 5)**
* Network: Session set up and tear down
* Letter: tracking number


## **Transport Layer (4)**
* Network: Port numbers tell receiver what application the data is for
* Port 80 - HTTP web traffic
* Port 25 – smtp e-mail
* Port 22 - SSH
* Letter: Internal routing info on envelope
* Suite 36
* Dept. C9


## **Network Layer (3)**
* Network: IP addresses of sender and receiver
* Letter : Street address and zip code of sender and receiver


## **Data ;Link Layer (2)**
* Network: Defines howe the packets get onto the media
* When is it safe to send  - prevent collisions
* Is the recipent ready to recieve
* Letter: How do you get it to the postal service?
* Carrier pick up from your mailbox
* Take it to post office
* Drop it in mailbox


## **Physical Layer (1)**
* Network: Physically sends the bits over media
* Copper wires
* Fiber optic
* Radio waves
* Letter: What service to use
* USPS
* UPS
* FedEx


## **Why OSI Matters**
* Give a visual description of what is going on with a particular system
*  Help narrow down problems
- Is it a physical issue or something with the application 
* Computer Programming 
- When developing an application, which other layers does it need to work with?
* Tech vendors selling new products
- Will often refer to the OSI model to help customers understand which layer their products work with Or whether it works “Across the stack”


## **OSI and Network Protocols**
* You will cover and relevant protocols in depth in NET-215 Network Protocols
* Why use a layered model?
* One universal “protocol” for all data transmission is inefficient
* What happens if the transmission media changes (wired to wireless)
* What happens if the addressing changes (IPv4 to IPv6)
* What happens if a system is running multiple instances of a service (multiple web services on same server)?
* Network developers realized the need to develop modular protocols that focus one aspect of communication at a time
