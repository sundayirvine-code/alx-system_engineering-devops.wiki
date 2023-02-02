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

##### MAC ADDRESS   
When a network segment is a collision domain, it means all devices on the segment receive all communication across the entire segment. we need a way to determine the node the transmission was meant for.  
`MAC` - (Media Access Control) address is a globally unique identifier attached to an individual network interface.  
It is a 48 bit number represented by 6 groupings of two hexadecimal numbers. Another way to represent each group of numbers in a MAC address is an octet(any number that can be represented by 8 bits).  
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

##### MULTICAST, UNICAST & BROADCAST (ETHERNET TRANSMISSIONS)    
A unicast transmission is always meant for just one receiving address at the ethernet level. This is done by looking at a special bit in the destination MAC address. If the least significant bit in the octet of the destination address is set to 0, it means that the ethernet frame is only intended for the destination address. The ethernet frame would be sent to all devices on the collision domain but only received and processed by the intended destination.  
If the least significant bit in the first octet of the destination address is set to one, it means that you are dealing with a multicast frame. The ethernet frame would be sent to all devices on the LAN but it will be accepted and discarded based on a criteria other than their own MAC address.  
In broadcast, the ethernet frame is sent to all devices on the LAN. This is accomplished by using a special destination known as a `broadcast address`. The ethernet broadcast address is all Fs. `FF:FF:FF:FF:FF:FF`. These are used so that devices can know more about each other.  

##### DISECTING THE ETHERNET FRAME.  
`Data packet`- an all encompassing word term that represents any single set of binary data sent across a network link.  
It is not tied to any layer or technology.  
Data packets at the ethernet level(Data Link Layer) are called `Ethernet frames`.  
Almost all sections of the ethernet frame are mandatory and of fixed size.  

![patch](https://user-images.githubusercontent.com/86722164/216263772-95c23078-2425-4149-bb85-9a500cd7772a.PNG)

  
###### PREAMBLE  
8 bytes(64 bits) long and can be split into two sections.
- 7 bytes - alternating 1's and 0's.  
  They act partially as a buffer between frames. They can also be used 
  by the network interface to synchronize the internal clock used to 
  regulate the speed at which they send data.
- Last byte(SFD) - Start Frame delimiter.  
  It signals to a receiving device that the preamble is over and that 
  the actual frame contents will now follow.   

###### DESTINATIN MAC ADDRESS   
6 bytes long.  
It is the hardware address of the intended recipient.  

###### SOURCE MAC ADDRESS  
6 bytes long.  
It is the hardware address of where the frame originated.  

###### ETHERTYPE FIELD  
16 bits long.  
It is used to describe the protocol of the contents of the frame.  
Sometimes instead of the Ether type field, you could have what we call a `VLAN` header which indicates the frame is a VLAN frame. If a VLAN header is present, the EtherType field follows it.  
VLAN stand for Virtual LAN. It is a logical grouping of network devices that behave as if they are on their own separate network, even though they may be physically located on the same network segment. VLANs are used to segment a network into smaller, more manageable broadcast domains. They can be used to improve network security, performance, and scalability. VLANs can be used to separate different departments, projects, or applications within an organization. For example, a VLAN can be created for the accounting department, another for the marketing department, and another for the IT department. This allows each department to have its own virtual network segment, with its own broadcast domain and network addresses.  

###### PAYLOAD  
46 - 1500 bytes long   
This is the actual data being transported. This is everything that is not the header. 
It contains the data from higher layers such as the network, transport and application layers.  

###### FRAME CHECK SEQUENCE (FCS)  
4 bytes(32 bit) number that represents a checksum value for the entire frame. It is calculated by performing a cyclical redundancy check against the frame.  
A Cyclical Redundancy Check (CRC) done against a set of data should always return the same checksum value. The receiving end uses it to infer if it received uncorrupted data.  
When a device gets ready to send an ethernet frame, it collects all the above data and performs a CRC against the data and attaches the resulting checksum number as the Frame Check Sequence at the end of a frame.  
This data is then sent across a link and received at the other end where all various fields of the ethernet frame are collected and the receiving side performs a CRC against this data. If the checksum computed by the receiving end doesn't match the checksum in the frame check sequence field, the data is thrown out. Its then up to a protocol on a higher layer to determine if the data should be re-transmitted.  
Ethernet reports data integrity but doesn't do data recovery.  


#### 3. NETWORK (INTERNET) LAYER  
Deals with routing data packets across many different networks as opposed to a single network segment (LAN).  
On a LAN, nodes can communicate with each other through MAC addresses. This works well on small scale as switches can quickly learn the MAC address connected to each of the ports.  
MAC addresses aren't orders in any way so there is no way of knowing where on the planet a certain MAC address might be. at one point in time therefore it is not ideal for communicating across great distances.  
The network layer allows different networks to communicate through devices called `routers`.  
A collection of different networks connected together through routers is called `internetwork` and the famous one being the `internet`.  
The protocol in this layer is the `Internet Protocol (IP)`. It is responsible for getting data from one node to another. 
This layer also deals with the determination of the best path and addressing.  
Network software is divided into:  
 - Client: Initiates a request for data
 - Server: Answers the request for data  
A single node may be running multiple client and server applications e.g. you may run an email and a web browser on your PC at the same time. Your email and web server software might also be running on the same server.  

##### IP ADDRESS  
`12.34.56.78`  
32 bit number made up of 4 octets. Each octet is described in decimal form from 0 - 255. This format is called `dotted decimal notation`.  
IP addresses are distributed in large sections to various organizations and companies instead of being determined by the hardware vendors. e.g. IBM owns every single IP that has the number 9 as its first octet. If an internet router needs to send a data packet to the IP `9.0.0.1`, that router has to know how to get to one of IBM's routers that can the handle the rest of the delivery process.  
IP addresses belong to networks and not devices attached to those networks.  
The LAN is responsible for assigning IP addresses to to devices automatically though a process known as `DHCP` (Dynamic Host Configuration Protocol). An IP address assigned this way is called a `dynamic IP address`. `static IP addresses` must be configured on a node manually. In most cases, static IP addresses are reserved for servers and and networking devices while dynamic IP's are reserved for clients.  

##### IP DATAGRAM & ENCAPSULATION  
Under the IP protocol, a packet is usually referred to as an `IP Datagram`. A highly structured series of fields that are strictly defined.  
The primary sections of an IP datagram include:
- Header
- Payload  

##### HEADER  
Contains a lot of information as compared to the ethernet frame.  
The fields include:  

![patch](https://user-images.githubusercontent.com/86722164/216288482-84b754fc-609e-4538-afd8-025a60bc7240.PNG)

  
###### VERSION FIELD  
4 bits long  
It indicates the version of IP being used. either `IPV4` or `IPV6`.  

###### HEADER LENGTH FIELD  
4 bits long  
Declares how long the the entire header is. This almost always 20 bytes when dealing with IPV4 (minimum length of an IP header).  

###### SERVICE TYPE FIELD  
8 bits long  
It can be used to describe details about the quality of service `(QoS)` technologies. These are services that allow routers to make decisions about which IP datagram may be more important than others.  

###### TOTAL LENGTH FIELD  
16 bits long  
Indicates the total length of the IP datagram its attached to  

###### IDENTIFICATION FIELD  
16 bits long.    
Has a 16 bit number used to group messages together.  
IP datagrams have a fixed size. Since the total length field is 16 bits, the maximum size of a single datagram is `2^16 = 65,536`. If the total amount of data that needs to be sent is larger than what can fit in a single datagram, the network layer needs to split this data up into many individual packets. When this happens, the identification field is used so that the receiving end understands that every packet with the same value in the identification field is part of the same transmission.  

###### FLAG FIELD  
Used to indicate if a datagram is allowed to be fragmented or to indicate that the datagram has already been fragmented.  
`Fragmentation` is the process of taking a single IP datagram and splitting it up into several smaller datagrams.  
Different networks could define deferent sizes of what an IP datagram is allowed to be.  
If a datagram has to cross from a network allowing a larger datagram size to one with a smaller datagram size, the datagram would have to be fragmented into smaller ones.   

###### FRAGMENTATION OFFSET FIELD  '
Contains values used by the receiving end to take all the parts of a fragmented packet and put them back together in the correct order.  

###### TTL (TIME TO LIVE) FIELD  
8 bits long  
Indicates how many router hops a datagram can traverse before its thrown away.  
Every time a datagram reaches a new router, that router decrements the TTL field by one. Once this value reaches 0, the router knows it doesn't have to forward the datagram any further.  
This ensures that if there is a misconfiguration with routing that causes an endless loop, datagrams don't spend all eternity trying to reach the destination.  

###### PROTOCOL FIELD  
8 bits long.  
Contains data about what transport layer protocol is being used. Either `TCP` or `UDP`.  

###### HEADER CHECKSUM FIELD  
A checksum of the contents of the entire IP datagram header. Functions very much like the ethernet checksum field.  
Since the TTL field has to be recomputed at each router that the datagram touches, the checksum field necessarily changes too.  

###### SOURCE IP ADDRESS FIELD  
32 bit field.  
Contains the sender's IP address  
An IP address is 32 bits long   

###### SOURCE IP ADDRESS FIELD  
32 bit field.  
Contains the receiver's IP address  

###### IP OPTIONS FIELD  
Variable in length.  
Its an optional field and is used to set the special characteristics for datagrams primarily used for testing purposes.  

###### PADDING FIELD  
A series of 0's used to ensure that the header is the correct total size since the options field is optional and variable in length.  

The IP datagram forms the data payload section of the ethernet frame (Encapsulation).  
The IP datagram also has a payload section which is the entirety of a `UDP` or `TCP` packet from the transport layer.  

![patch](https://user-images.githubusercontent.com/86722164/216293285-3314a8e2-766f-4b32-b4dd-8ad9eacee516.PNG)  

##### IP ADDRESS CLASSES  
IP addresses can be split into two sections.  
- Network ID
- Host ID  
`Address Class System` is a way of defining how the global IP address space is split up.   

###### CLASS A  
Addresses where the first octet is used for network ID and the last 3 are used for the host ID.  
 Class A addresses have a default subnet mask of 255.0.0.0 and are used for large networks.   

![patch](https://user-images.githubusercontent.com/86722164/216300880-29678806-c471-4407-a388-839739a83020.PNG)


###### CLASS B  
Addresses where the first 2 octets are used for the network ID and the last two are used for the host ID.  
Class B addresses have a default subnet mask of 255.255.0.0 and are used for medium-sized networks.  

![patch](https://user-images.githubusercontent.com/86722164/216301145-fdf4aabe-84c8-4e72-a08b-2d7e495176f8.PNG)


###### CLASS C  
Addresses where the first 3 octets are used for the network ID and the last octet is used for the host ID.  
 Class C addresses have a default subnet mask of 255.255.255.0 and are used for small networks.  

![patch](https://user-images.githubusercontent.com/86722164/216301356-7126dc1f-5b2f-421a-ab9c-04a98e566c63.PNG)


Each address class represents a network of vastly different size. Class A network ha a total of 24 bits of host ID space that provide `2^24 = 16, 777,216` individual addresses. Class C network has only 8 bits of host ID space that provide `2^8 = 256` individual addresses.  
You can tell the address class an IP address belongs to just by looking at it. If the very first bit of an IP address is a 0, it belongs to a class A network. If the first bits are 10, it belongs to a class B and if the first bits are 110, it belongs to a class C etc.  

![patch](https://user-images.githubusercontent.com/86722164/216301990-d13b6ae9-0ba3-4356-acfd-1db3d3fa4073.PNG)  

###### CLASS D  
They are used for multicasting (how a single IP datagram can be sent to an entire network at once)  

###### CLASS D  
They are unassigned and used for testing purposes.  

This class system has been replaced by a system called `CIDER` (Classless Interdomain Routing).  

##### ADDRESS RESOLUTION PROTOCOL (ARP)  
A protocol used to discover the hardware address of a node with a certain IP address.  
Once an IP datagram has been fully formed, it needs to be encapsulated inside an ethernet frame. The transmitting device therefore needs a destination MAC address to complete the ethernet frame header.  
Almost all network connected devices will retain a local `ARP table` i.e. a list of of IP addresses and the MAC addresses associated with them. If some data needs to be sent to a certain IP address, but this destination doesn't have an entry in the ARP table, the node that wants to send data sends a broadcast `ARP message` to the MAC broadcast address `FF:FF:FF:FF:FF:FF`. These kinds of broadcast ARP messages get delivered to all computers on the local network.  
When the network interface that has been assigned the destination IP receives this broadcast, it sends back an `ARP response` that contains the MAC address of the destination device. The transmitting computer knows to put this in the destination MAC address field and the Ethernet frame is ready for delivery. It will also likely store this IP in its local ARP table so that no ARP broadcast is needed again.  
ARP table entries generally expire after a short amount of time to ensure changes in the network are accounted for.  

##### SUBNETTING  
It is the process of taking a large network and splitting it up into many individual and smaller sub-networks (subnets).  
Address classes give us a way to break the global IP space into discrete networks.  
Class A networks for example, provide us with 16,777,216 individual IPs. This is way too many devices to connect to a router. With subnets, you can split your large network up to many smaller networks each with its own `gateway router` serving as the `ingress` and `egress` for each subnet.   

##### SUBNET MASK  
In a world with subnetting, some bits that would normally be used for the host ID are actually used for the `subnet ID`. At the internet level, core routers only care about the network ID and use this to send the datagram along to the appropriate gateway to that network. That gateway router has some additional information that it can use to to send the datagram along to the destination machine or the next router in the path to get there. Finally the host ID is used by the last router to deliver the datagram to the intended recipient machine.  
Subnet IDs are calculated via a `subnet mask`.  
Just like an IP address, subnet masks are 32 bit numbers that are normally written out as 4 octets in decimal.  
A subnet mask is a binary number with 2 sections:  
- Mask - Beginning part that is a string of 1's.(subnet ID)  
  It tells us what we can ignore when computing a host ID. But tells 
  the router what part has the subnet ID
- The part with all 0's tells us what to keep.  

Using:  
IP  = `   9    .   100  .   100  .   100  `  
IP  = `00001001.01100100.01100100.01100100`  
SM  = `11111111.11111111.11111111.00000000`  
SM  = `   255  .   255  .   255  .   0    `

The IP is a class A Network therefore the first octet(9) is used for the network ID leaving us with the last 3 octets.  
Take those 3 octets of the IP and imagine them against the last 3 octets of the mask in binary.  
The numbers in the remaining IP octets that have a corresponding 1 in the subnet mask are the subnet ID while those with a corresponding 0 are the host ID.  
The size of a subnet is entirely defined by its subnet mask. With a subnet mask of `255.255.255.0`, we know that only the last octet is available for host IDs regardless of what size the network and subnet IDs are. In general a subnet can usually contain two less than the total number of host IDs available. For the above subnet mask, only numbers 1-254 are available for assignment to a host as 0 is generally not used and 255 is reserved as a broadcast address for the subnet. This subnet mask has its boundaries at the entire octet  
Example 2:  
Using:  
IP  = `   9    .   100  .   100  .   100  `  
IP  = `00001001.01100100.01100100.01100100`  
SM  = `11111111.11111111.11111111.11100000`  
SM  = `   255  .   255  .   255  .   224  `

This leaves us with 5 bits of host ID address space `2^5 = 32` addresses.  
Since the subnet mask has twenty seven  1's and five 0's, a shorthand way to write the subnet mask would be `/27`.  
The entire IP and subnet mask can be written as `9.100.100.100/27`.  



#### 4. TRANSPORT LAYER  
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


