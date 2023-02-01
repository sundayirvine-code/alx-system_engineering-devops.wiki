### INTRO  
Networking is the practice of connecting computers and devices to share resources and exchange data.  
A network is a group of interconnected devices, such as computers, servers, and other hardware that can share/ exchange data.  

### TYPES OF NETWORKS   
Networks can be classified based on their size and geographical spread.(scope/ scale) 
LANs(Local Area Networks) are typically found in small areas such as homes or offices while WANs(Wide Area Networks) connect LANs and other networks over large distances.  
- LAN: Local Area Network
- WAN: Wide Area Network
- WLAN: Wireless Local Area Network
- MAN: Metropolitan Area Network
- SCAN: Storage/ System/ Server/ Small Area Network
- CAN: Campus/ Controller/ Cluster Area Network
- PAN: Personal Area Network

LAN and WAN are the two primary and best-known categories of area networks, while the others have emerged with technology advances. 
 
![an](https://user-images.githubusercontent.com/86722164/216000870-fe4ab6e2-029a-42be-b83e-beee8524a292.PNG)  

#### LAN  
A LAN connects network devices over a relatively short distance. An office building, school, or home usually contains a single LAN, though sometimes one building may contain a few small LANs.    
In addition to operating in a limited space, LANs are also typically owned, controlled, and managed by a single person or organization.   
These networks also tend to use certain connectivity technologies, primarily [Ethernet](https://www.lifewire.com/what-is-ethernet-3426740) and [Token Ring](https://www.lifewire.com/what-is-token-ring-817952).

#### WAN  
A WAN spans a large physical distance. The internet is the largest WAN, spanning the Earth.  
A WAN is a geographically-dispersed collection of LANs. A network device called a router connects LANs to a WAN. In IP networking, the router maintains both a LAN address and a WAN address.  
 Most WANs (like the internet) aren't owned by a single organization. Instead, WANs exist under collective or distributed ownership and management.  
WANs tend to use technology like [ATM](https://www.lifewire.com/asynchronous-transfer-mode-817942), [Frame Relay](https://www.lifewire.com/definition-of-frame-relay-817947), and [X.25](https://www.lifewire.com/x-25-816286) for connectivity over the longer distances.  

Residences typically employ one LAN and connect to the internet WAN through an internet service provider (ISP) using a broadband modem. The ISP provides a WAN IP address to the modem.  
All computers on a home LAN can communicate directly with each other but must go through a central [network gateway](https://www.lifewire.com/definition-of-gateway-817891), typically a [broadband router](https://www.lifewire.com/what-is-a-broadband-router-816301), to reach the ISP and beyond.   

#### OTHER TYPES OF NETWORKS  
- Wireless Local Area Network: A LAN based on Wi-Fi wireless network 
  technology.
- Metropolitan Area Network: A network spanning a physical area larger 
  than a LAN but smaller than a WAN, such as a city. A MAN is 
  typically owned and operated by a single entity such as a government 
  body or large corporation.
- Campus Area Network: A network spanning multiple LANs but smaller 
  than a MAN, such as on a university or local business campus.
- Personal Area Network: A network that surrounds an individual. A 
  wireless PAN (WPAN) might be created between Bluetooth devices.
- Storage Area Network: Connects servers to data storage devices 
  through technology like 
[Fibre Channel](https://www.lifewire.com/definition-of-fibre-channel-816326).
- System Area Network (also called Cluster Area Network, or CAN): 
  Links high-performance computers with high-speed connections in a 
  cluster configuration.
- Passive Optical Local Area Network: A POLAN serves fiber by using 
  fiber optic splitters to allow a single
[optical fiber](https://www.lifewire.com/fiber-optic-cable-817874) to serve 
  multiple devices.  

![NET](https://user-images.githubusercontent.com/86722164/216004620-784e8bdd-f7a8-4ad0-9363-52812c2f599e.PNG)  

### THE INTERNET  
The internet is a global network of interconnected computer networks and devices that enables the exchange of information and communication between users. It was initially developed as a research project in the 1960s and has since grown into the world's largest and most widely used computer network.  

The internet provides users with access to a vast array of information and services, including email, file sharing, online shopping, social media, and many others. It operates by using standardized communication protocols, such as TCP/IP (Transmission Control Protocol/Internet Protocol), to transmit data between devices.  

The internet is made up of a vast number of servers, routers, and other computer hardware connected to each other through a variety of physical and wireless communication links, such as fiber-optic cables, satellite connections, and Wi-Fi. This infrastructure enables users to access information and communicate with each other from virtually anywhere in the world.

***


### OSI MODEL   
Stands for Open System Interconnection Model.  
It is a model that describes how data is transmitted between devices on a network.  
It provides a standard way of thinking about and understanding the different aspects of networking and helps network professionals troubleshoot and optimize their networks.  
Its consists of 7 layers each with a specific function.   

 
![o](https://user-images.githubusercontent.com/86722164/216009342-7195db2d-61c1-46e4-a822-20ad81358b7b.PNG)


#### 1. PHYSICAL LAYER  
Represents the physical devices that interconnect computers such as cables, connectors and the means of transmitting bits through them e.g. electrical signals, light or radio signals.  
A bit is the smallest representation of data a computer can understand.  
The physical layer therefore moves bits from one end of a link to the other.  
Once a standard copper cable is connected on both ends of network devices, it carries a constant electrical charge. Bits(1's and 0's) are sent across these network cables by a process called `modulation`.  
Modulation is a way of varying the voltage of of an electrical charge moving across a cable. In computer networks this is referred to as `line coding`. It allows devices on either end of a link to understand that an electrical charge in one state is a zero and in another state is a one.  
  

  ##### NETWORKING CABLES  
  ###### Twisted pair cables  
    
![job](https://user-images.githubusercontent.com/86722164/216047278-78315e2d-b8b6-4a74-9d7f-b97c82865b54.PNG)

  It is the most common type of cabling used for connecting computing 
  devices
  It features a pair of copper wires that are twisted together. These 
  pairs act as a single conduit for information. Their twisted nature 
  helps guard against `electromagnetic interference` and `crosstalk` 
  from neighboring pairs.   
  A standard `cat6` cable has 8 wires consisting of 4 twisted pairs 
  inside a single `jacket`.  
  The number of pairs used depends on the transmission technology  
  being used. These cables allow for `duplex` communication. This is 
  the concept that information can flow in both directions across a 
  cable like in a phone call.  
  In `simplex` communication, the flow of information is 
  unidirectional.  
  To ensure duplex communication, one or two pairs of the twisted 
  copper is reserved for communicating in one direction and one or two 
  pairs for the other direction.  
  In `full duplex` communication, devices on each end of the 
  networking link can communicate with each other at the exact same 
  time.  
  In `half duplex`, communication is possible in both directions but 
  only one device at a time. 

  ##### NETWORK PORTS AND PATCH PANELS  
  The final step of how our physical layer works takes place at the 
  end points of the network links.  
  Twisted pair cables are terminated with a plug that takes the 
  individual internal wires and exposes them. The most common plug is 
  called `RJ45` (Registered Jack).  
  
![job](https://user-images.githubusercontent.com/86722164/216049376-1e7c04f5-d2df-4ef3-8957-bcea7eb3ccea.PNG)

  Network ports are directly attached to the devices that make up the 
  the network.  
  Switches would have many network ports because their purpose is to 
  connect many devices but servers and desktops usually have one or 
  two.  
  Most network ports have two small LEDs. One is the link light and 
  the other is the activity light. The link light will be lit when a 
  cable is properly connected to two devices that are both powered 
  on. The activity LED will flash when data is actively transmitted 
  across the cable. On switches sometimes the same LED is used for 
  both the link and activity status.  
  Sometimes a network port isn't directly connected to a network device. These ports are generally connected to the network via cables ran through walls that eventually end at a patch panel. i.e. a device containing many network ports but does no other work.  

![patch](https://user-images.githubusercontent.com/86722164/216054626-7d1e47c5-4725-4b0b-b424-b6ee73e9a1ac.PNG)  

Additional cables are run from the patch panel to switches, routers to provide network access to computers at the other end of those links.


#### 2. DATA LINK LAYER  
Deals with the transmission of data frames over a physical network.  
This is where we introduce our first protocols( defining a common way in which signals can be interpreted so that network devices can communicate).  
The protocols include:
 - Ethernet   
 - Wireless Technology  
 
This layer is responsible for getting data to nodes on the same network across a single link.  
Ethernet is the protocol most widely used to send data across individual links.  
The data link layer abstracts away the need for any other layers to care about the physical layer and what hardware is in use.  
The Ethernet protocol uses a technique called Carrier Sense Multiple Access with Collision Detection `CSMA/CD` to solve the problem of a `collision domain`. A collision domain is a network segment where only one device can speak at a time because all data in the domain is sent to all domains connected to it.  
It is used to determine when all the communication channels are clear and when a device is free to transmit data. When two or more computers try to send data at the same time, the computers detect the collision and stop sending data. Each device involved in the collision then waits a random interval of time before trying to send data again.   

MAC ADDRESS   
When a network segment is a collision domain, it means all devices on the segment receive all communication across the entire segment. we need a way to determine the node the transmission was meant for.  
`MAC` - (Media Access Control) address is a globally unique identifier attached to an individual network interface.  
It is a 48 bit number represented by 6 groupings of two hexadecimal numbers. Anoher way to represent each group of numbers in a MAC address is an octet(any number that can be represented by 8 bits).  
It is split into 2 sections:
  - `OUI`(Organizationally Unique Identifier): First 3 octets. They 
    are assigned to individual hardware manufactures by 
    `IEEE`(Institute of Electrical and Electronics Engineers). This is 
    used to identify manufactures.
  -  Vendor Assigned: Assigned by the manufacturer on condition that 
    they assign each possible address once to keep all MAC addresses 
    globally unique.  

![patch](https://user-images.githubusercontent.com/86722164/216063540-d80a5208-9129-48a8-b3df-ee2d481c01c7.PNG)  

Ethernet uses MAC addresses to ensure that the data it sends has both an address for the machine that sent the transmission and the the one the transmission was intended for.  

MULTICAST, UNICAST & BROADCAST

  
3. NETWORK (INTERNET) LAYER  
Deals with routing data packets across different networks.  
It allows different networks to communicate through devices called `routers`.  
A collection of different networks connected together through routers is called `internetwork` and the famous one being the `internet`.  
The protocol in this layer is the `Internet Protocol (IP)`. It is responsible for getting data from one node to another. 
This layer also deals with the determination of the best path and addressing.  
Network software is divided into:  
 - Client: Initiates a request for data
 - Server: Answers the request for data  
A single node may be running multiple client and server applications e.g. you may run an email and a web browser on your PC at the same time. Your email and web server software might also be running on the same server.  
 
4. TRANSPORT LAYER  
Sorts out which client and server programs are supposed to get the data. It ensures data gets to the right applications running on the nodes.  
It does Segmentation, acknowledgement and multiplexing  
Protocols include:  
  - TCP: Transmission Control Protocol. 
  - UDP: User Datagram Protocol  
TCP provides mechanisms that ensure data reliably delivered while UDP does not.   

5. SESSION LAYER  
Establishes, maintains, and terminates connections between applications.   

6. PRESENTATION LAYER  
Deals with the format of data(translation of data) such as encryption and compression, character encoding, decryption, to ensure that data can be properly understood by the applications at either end.   

7. APPLICATION LAYER.  
Deals with the end-user applications and processes such as email, file transfer, and web browsing.  
Protocols include:
 - HTTP: Hypertext Transfer Protocol
 - FTP: File Transfer Protocol
 - SMTP: Simple Mail Transfer Protocol.


![osi](https://user-images.githubusercontent.com/86722164/215997558-0932843c-1f03-4662-9be4-1246f7d5e02a.PNG)  


