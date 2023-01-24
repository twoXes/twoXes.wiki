------------------
What is P2P? 
-------------------

In a p2p network each node typically runs both client and server software. Data is still (commonly) exchanged over TCP/IP, but at the application layer peers are able to communicate directly via logical overlay links - overlays index and peer discover making the p2p independent from the physical network topology. 

**Unstructured p2p network** - devices can be connected randomly. Difficult to find content. Examples - Napster, Gnutella.  No guarantee of findability as network could fragment into multiple networks. 

**Structured p2p network** - a virtual layer that puts nodes in a specific structure giving users easy access to content - example - [Kademlia](http://xlattice.sourceforge.net/components/protocol/kademlia/specs.html), Chord. Usually organize peers into a virtual ring with each peer holding a routing table pointing to a subset of other peers in the network.

[Libp2p](https://libp2p.io/)  


----------------------
TPC
----------------------


To understand P2P it is helpful to understand client-server. 

Client-Server has largely been the story of IP -> TCP -> HTTP1.1

With the emergenece of Quic, the story has changed to IP -> UDP -> Quic -> HTTP3

TPC fits in a layered protocol architecture just above basic IP with user or application processes on the other side  

A stream of data sent on a TCP connection is delivered reliably and in order at the destination. 

Transmission is made reliable via the use of sequence numbers and acknowledgements. 

The sequence number of the first octet of data in a segment is the segment sequence number.

Segments also carry an acknowledgement number which is the sequence number of the next expected data octet in reverse direction. 

Segments are put on retransmission queue and a timer is started - if acknowledgement is not received before timer runs out - the segment is retransmitted, if acknowledgement is received, segment is deleted from queue.

Acknowledgement by TCP does not guarantee that data has been delivered but that receiving TCP takes responsibility to do so. Receiving TCP reports a window to sending TCP. The window specifies the number octets starting with acknowledgement #, that the receiving TCP is prepared to receive.  

TPC implementation requires:

* **Basic Data Transfer**  - Transfer a continuous stream of octets in each direction through the IP system.A push function is defined so that users can be sure all data they have submitted has been transmitted 
* **Reliability** - must recover from data that is damaged, lost, duplicated or delivered out of order by IP. Achieved by assigning a sequence number to each octet and requiring an acknowledgement (ACK) from the receiving end. If ACK not received within timeout window data is retransmitted.  Damage is handled by adding checksum to each segment and receiver checking and discarding damaged segments. 
* **Flow Control** - provides a means for receiver to govern amount of data sent by sender. Achieved by returning a window with every ACK indicating a range of acceptable sequence numbers beyond the last segment successfully received. 
* **Multiplexing** - allow for many processes within a single host. provides a set of addresses or ports within each host. Concatenated with the network and host address from the internet communication layer, this forms a socket. A pair of sockets uniquely identifies each connection.   
* **Connection** - The combination reliability and flow control status information for each data stream. This includes sockets, sequence numbers, window sizesetc. Each connection is uniquely identified by a pair of sockets identifying its two sides. When two processes wish to communicate their TCPs first establish a connection (initialize status information on each side) A handshake mechanism with clock-based sequence numbers is used to avoid bad connection initialization  
* **Precedence & Security**

The TCP/user interface provides for calls made by the user on the TCP to:

* OPEN a connection
* CLOSE a connection
* SEND data
* RECEIVE data
* STATUS about a connection 

The TCP header follows the internet header. TCP header includes:

* Source Port - 16 bits | Destination Port - 16 bits 
* Sequence Number - 32 bits 
* Acknowledgement number: - 32 bits 
* Data Offset (where the data begins) - 4 bits     -|
* Reserved - 6 bits                                 |
* Control Bits - 6 bits (left to right)             |
  * URG: urgent pointer field                       |
  * ACK: Acknowledgement field                      |
  * PSH: Push function                              | 
  * RST: reset the connection                       |
  * SYN: synchronize sequence numbers               |
  * FIN: no more data from sender                   |
* Window  - 16 bits                                -|
* Checksum - 16 bits | Urgent Pointer - 16 bits 
* Options (up to 32 bits in multiples of 8) 
* Padding (variable dependent on options) ensures TCP header ends and data begins on a 32 bit boundary. Composed of zeros  

-------------------
HTTP3
-------------------

HTTP3 - Based on [QUIC(UDP)](https://datatracker.ietf.org/doc/html/rfc9000) instead of TCP (used by [HTTP 1.1](https://www.rfc-editor.org/rfc/rfc2616) & [HTTP 2](https://datatracker.ietf.org/doc/html/rfc7540)).

* QUIC handles encryption and connection in a single handshake. 
* Zero RTT for connections already established 
* Encryption by default 

-----------------
DHT
-----------------

A HASH TABLE is a data structure that stores values using a pair of keys and values. Each value is assigned a unique key that is generatedusing a hash function.

[AChord](http://thalassocracy.org/achord/achord-iptps.html)

[BitTorrent DHT Protocol](http://www.bittorrent.org/beps/bep_0005.html)


--------------------------
RFC's
--------------------------

2022 - [HTTP 3](https://datatracker.ietf.org/doc/html/rfc9114) - RFC 9114

2021 - [Quic](https://datatracker.ietf.org/doc/html/rfc9000) - RFC 9000

2018 - [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) - RFC 8446

2015 - [HTTP 2](https://datatracker.ietf.org/doc/html/rfc7540) - RFC 7540

1999 - [HTTP 1.1](https://www.rfc-editor.org/rfc/rfc2616) - RFC 2616

1981 - [TCP](https://www.rfc-editor.org/rfc/rfc793) - RFC 793

1981 - [IP](https://www.rfc-editor.org/rfc/rfc791) - RFC 791


------------------
Papers
------------------

(2020) [Network Management 2030: Operations and Control
of Network 2030 Services](https://link.springer.com/article/10.1007/s10922-020-09517-0)

(2017) [Future of Peer-to-Peer Technology With the Rise of Cloud Computing](https://github.com/Ramb0a/awesome-p2p/blob/main/futureOfPeerToPeerAndCloudComputing.pdf)

(2014) [S/Kademlia : A practicable approach towards secure key-based routing S / Kademlia : A Practicable Approach Towards Secure Key-Based Routing](https://github.com/Ramb0a/awesome-p2p/blob/main/S:KademliaAPracticableApproachTowardsSecureKeyBasedRouting.pdf)

(2008) [Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf)

(2008) [BitTorrent DHT](https://www.bittorrent.org/beps/bep_0005.html)

(2006) [Understanding Churn In Peer-to-Peer Networks](https://github.com/Ramb0a/awesome-p2p/blob/main/understandingChurnInPeerToPeerNetworks.pdf)

(2004) [A Survey and Comparison of Peer-to-Peer Overlay Network Schemes](https://github.com/Ramb0a/awesome-p2p/blob/main/surveyAndComparisonOfPeerToPeerOverlayNetworkSchemes.pdf)

(2002) [Kademlia: A Peer-to-Peer Information System Based on the XOR Metric](https://github.com/Ramb0a/awesome-p2p/blob/main/kademliaPeertoPeerInformationSystem.pdf)

(1996) RFC 1958 [Architectural Principles of the Internet](https://datatracker.ietf.org/doc/html/rfc1958)

[Description](https://blog.keep.network/distributed-hash-tables-49721094403d) of Distributed Hash Tables (DHT)
