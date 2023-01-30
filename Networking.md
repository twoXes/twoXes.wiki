TPC
---

TPC is [RFC 793](https://www.rfc-editor.org/rfc/rfc793) 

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

HTTPS
----
TCP
---
IP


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
