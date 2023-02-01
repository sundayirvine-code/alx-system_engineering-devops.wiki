### INTRO  
Networking is the practice of connecting computers and devices to share resources and exchange data.  

### OSI MODEL   
Stands for Open System Interconnection Model.  
It is a model that describes how data is transmitted between devices on a network.  
It provides a standard way of thinking about and understanding the different aspects of networking and helps network professionals troubleshoot and optimize their networks.  
Its consists of 7 layers each with a specific function.  

1. PHYSICAL LAYER  
Represents the physical devices that interconnect computers such as cables, connectors and electrical signals.   

2. DATA LINK LAYER  
Deals with the transmission of data frames over a physical network.  
This is where we introduce our first protocols( defining a common way in which signals can be interpreted so that network devices can communicate).  
The protocols include:  
- Ethernet   
- Wireless Technology  
This layer is responsible for getting data to nodes on the same network across a single link.  
  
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
