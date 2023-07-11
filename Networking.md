One of the reasons for the phenomenal growth in networking during the 1980s was the realization that an island consisting of a stand-alone computer made little sense. A few standalone systems were collected together into a network. While this was progress, during the 1990s we have come to realize that this new, bigger island consisting of a single network doesn't make sense either. People are combining multiple networks together into an internetwork, or an internet. An internet is a collection of networks that all use the same protocol suite. 

The easiest way to build an internet is to connect two or more networks with a router.

# Data Layer

NIC

---

All networks transmit data by breaking whatever is moving across the physical layer (files, print jobs, Web pages, and so forth) into discrete chunks called **frames**. A frame is basically a container for a chunk of data moving across a network.

 The NIC creates and sends, as well as receives and reads, these frames. 

The Network Interface Card gives the host a unique identifier.

The 48bit media access control address (**MAC address**) does the job of unique identification. 
* No two NICs ever share the same MAC address—ever. 
* Any company that makes NICs must contact the Institute of Electrical and Electronics Engineers (IEEE) and request a block of MAC addresses, which the company then burns into the ROMs on its NICs. 
* The Mac addrress is often represented in HEX 
* It takes 12 hex characters to represent 48 bits 
* Example Mac address - 00–40–05–60–7D–49 - 
  * the first six digits represent the manufacturer (organizationally unique identifier (OUI)) 
  * the last six digits are the manufacturer’s unique serial number for that NIC - aka the device ID
* every frame sent on a network is received by every NIC, but only the NIC with the matching MAC address will process that particular frame
*  Networks use frames to restrict the amount of data a NIC can send at once, giving all NICs a chance to send data over the network in a reasonable span of time.
* If it doesn’t already know the MAC address, a NIC may send a broadcast onto the network to ask for it. The MAC address of FF-FF-FF-FF-FF-FF is the broadcast address—if a NIC sends a frame using the broadcast address, every single NIC on the network will process that frame. That broadcast frame’s data will contain a request for a system’s MAC address. The system with the MAC address your system is seeking will read the request in the broadcast packet and respond with its MAC address.

# IP Layer

ICMP
---

Internet Contorl Message Protocol [RFC 792 for IPv4](https://datatracker.ietf.org/doc/html/rfc792) and [RFC 4443](https://datatracker.ietf.org/doc/html/rfc4443)
for IPv6 (IMCPv6), is an integral part of the IP protocol, implemented by every IP module. ICMP messages are sent when a datagran cannot reach its destination, when a gateway does not have the buffering capacity to forward a datagram, and when the gateway can direct a host to send traffic on a shorter route. 

* ICMP messages are sent using the IP header. 
* The first octet of the data portion of the datagram is the ICMP type field 

# Transport Layer

TPC
---

TPC/IP [RFC 793](https://www.rfc-editor.org/rfc/rfc793) allows computers of all sizes, from many different computer vendors, running totally different operating systems, to communicate with each other. 

TPC fits in a layered protocol architecture just above basic IP and user or application processes on the other side  

A stream of data sent on a TCP connection is delivered reliably and in order at the destination. Transmission is made reliable via the use of sequence numbers and acknowledgements. The sequence number of the first octet of data in a segment is the segment sequence number. Segments aclso carry an acknowledgement number whic is the sequence number of the next expected data octet in reverse direction. Segments are put on retransmission queue and a timer is started - if acknowledgement is not received before timer runs out - segement is retransmitted, if acknowledgement is received, segment is deleted from queue.

Acknowledgement by TCP does not guarantee that data has been delivered but that receiving TCP takes responsibility to do so. Receiving TCP reports a window to sending TCP. The window specifies the number octets starting with acknowledgement #, that the receiving TCP is prepared to receive.  

TPC requires:

* Basic Data Transfer  - Transfer a continuous stream of octets in each direction through the IP system.A push function is defined so that users can be sure all data they have submitted has been transmitted 
* Reliability - must recover from data that is damaged, lost, duplicated or delivered out of order by IP. Achieved by assigning a sequence number to each octet and requiring an acknowledgement (ACK) from the receiving end. If ACK not received within timeout window data is retransmitted.  Damage is handled by adding checksum to each segment and receiver checking and discarding damaged segments. 
* Flow Control - provides a means for receiver to govern amount of data sent by sender. Achieved by returning a window with every ACK indicating a range of acceptable sequence numbers beyond the last segment successfully received. 
* Multiplexing - allow for many processes within a single host. provides a set of addresses or ports within each host. Concatenated with the network and host address from the internet communication layer, this forms a socket. A pair of sockets uniquely identifies each connection.   
* Connection - The combination reliability and flow control status information for each data stream. This includes sockets, sequence numbers, window sizesetc. Each connection is uniquely identified by a pair of sockets identifying its two sides. When two processes wish to communicate their TCPs first establish a connection (initialize status information on each side) A handshake mechanism with clock-based sequence numbers is used to avoid bad connection initialization  
* Precedence & Security

The TCP/user interface provides for calls made by the user on the TCP to:

* OPEN a connection
* CLOSE a connection
* SEND data
* RECEIVE data
* STATUS about a connection 

To identity the seperate data streams that at TCP may handle, the TCP provides a port identifier


The original limitations of window size scaling were addressed in RFC 7323 in a new TCP window scale option of almost 1GB 

Bandwidth delay product (BDP)(bits) = Bandwidth(bits/second) * RTT(seconds)

RTT = round-trip time 


Sockets 
---

**Network socket** is a software structure within a network node of a computer network that serves as an endpoint for sending and receiving data across the network.



BSD is an [api](http://web.mit.edu/macdev/Development/MITSupportLib/SocketsLib/Documentation/sockets.html)  that relies on other socket communication for data exchange thus, you always need to add TCP and UDP to your project 

It is a C api. The socket function creates a socket that can be used as either a client or a server:

fd = socket(family, type, protocol); 

* Family:
  * AF_INET for IPv4
  * AF_INET6 for IPv6
* Type: 
  * SOCK_STREAM for TCP
  * SOCK_DGRAM for UDP
* Protocol: not used for internet sockets


- [Python socket](https://docs.python.org/3/library/socket.html) provides access to [BSD socket interface](https://www.keil.com/pack/doc/mw6/Network/html/using_network_sockets_bsd.html) 

([does not work with Wasm](https://docs.python.org/3/library/intro.html#wasm-availability))


socket() -  returns a **socket object** whose methods implement the various socket system calls.

- [LibP2P](https://libp2p.io/)

In a p2p network each node typically runs both client and server software. Data is still exchanged over TCP/IP but at the application layer peers are able to communicate directly via logical overlay links - overlays index and peer discover making the p2p independent from the physical network topology. 


**Unstructured p2p network** - devices can be connected randomly. Difficult to fins content. Examples - Napster, Gnutella 

**Structured p2p network** - a virtual layer that puts nodes in a specific structure giving users easy access to content - example - Kademlia

# Layer 7 

HTTP 3
---

* HTTP 0.9 - 1991
* HTTP 1.1 - 1999
* HTTP 2.0 - 2015 - a single TCP connection for multiple, simultaneous requests 
* [HTTP 3](https://datatracker.ietf.org/doc/html/rfc9114) - 2022

HTTP3 - Based on [QUIC(UDP)](https://datatracker.ietf.org/doc/html/rfc9000) instead of TCP (used by HTTP1 & HTTP2).

*  QUIC handles encryption and connection in a single handshake. 
* Zero RTT for connections already established 
* Encryptio by default 
