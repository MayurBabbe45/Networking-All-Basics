# Networking Notes

## Quick Commands

- Check public IP address:
```bash
curl ifconfig.me -s
```

## Ports

- Total ports = 2^16 = 65535
- HTTP = 80
- 0 - 1023 reserved for system use
- 1024 - 49151 application use
- MongoDB = 27017
- SQL Server = 1433
- User / dynamic range = 49152 - 65535

## Speed Units

- 1 kbps = 1,000 bits per second
- 1 Mbps = 1,000,000 bits per second
- 1 Gbps = 1,000,000,000 bits per second

## Connection Types

- Physical: optical fiber cable, coaxial cable
- Wireless: Bluetooth, WiFi, 5G, 4G, 3G, 2G, 1G

## Network Scales

- LAN: Local Area Network, e.g. a home or office using Ethernet or WiFi
- MAN: Metropolitan Area Network, spans a city
- WAN: Wide Area Network, spans a country, often using optical fiber
  - SONET
  - Frame Relay: used to connect LANs to WANs

## Modem / Router

![alt text](image.png)

**Modem**

- Converts analog signals to digital signals
- Converts digital signals to analog signals
- Helps connect to the internet

## Topologies

1. Bus topology
2. Star topology
3. Ring topology
4. Tree topology — combination of star and bus
5. Mesh topology — every computer is connected to every other computer

## OSI Model (Open Systems Interconnection)

- A standard way for two or more computers to communicate
- 7 layers:
  1. Application layer
  2. Presentation layer
  3. Session layer
  4. Transport layer
  5. Network layer
  6. Data link layer
  7. Physical layer

### Layer 7: Application Layer

1. Plain-English Summary
   - The layer the user interacts with directly.
   - Acts as the window between software (browser, email client) and the network.

2. Key Technical Details
   - Core Function: Provides network services directly to software applications.
   - Data Unit: Data.
   - Key Protocols: HTTP/HTTPS, SMTP/IMAP, FTP, DNS.
   - Note: This layer is not the application itself, but the protocols the application uses.

3. Interview Talking Point

> "At Layer 7, my focus is on the protocols that allow software to interface with the network. Whether it is securing web traffic via HTTPS or ensuring robust API communication, this layer is the immediate bridge between the user's actions and the underlying infrastructure."

---

### Layer 6: Presentation Layer

1. Plain-English Summary
   - The network's universal translator.
   - Translates, encrypts, and compresses data between the Application layer and the Transport layer.

2. Key Technical Details
   - Core Function: Data translation, encryption/decryption, compression.
   - Data Unit: Data.
   - Key Formats/Protocols: SSL/TLS, JSON, XML, JPEG, MPEG.
   - ssl/tls : ssl = secure socket layer , tls = transport layer security
   - Note: TLS encryption is conceptually part of this layer.

3. Interview Talking Point

> "Layer 6 is critical for data integrity and security. This is where I would ensure that payloads are properly serialized into standard formats like JSON, and where TLS encryption is applied to protect data in transit from interception."

---

### Layer 5: Session Layer

1. Plain-English Summary
   - The session manager for communication between devices.
   - Opens, maintains, and closes sessions.

2. Key Technical Details
   - Core Function: Establishing, maintaining, terminating sessions.
   - Data Unit: Data.
   - Key Concepts: Authentication, authorization, checkpointing.
   - Key Protocols: NetBIOS, RPC, PPTP.

3. Interview Talking Point

> "The Session layer manages the lifecycle of a connection. Understanding this layer is essential for managing persistent connections, handling user authentication states, and ensuring graceful recoveries if a connection is temporarily interrupted."

---

### Layer 4: Transport Layer

1. Plain-English Summary
   - The shipping and receiving department.
   - Chooses whether data is delivered reliably or quickly.

2. Key Technical Details
   - Core Function: Reliable or unreliable delivery, flow control, error recovery.
   - Data Unit: Segments (TCP) or Datagrams (UDP).
   - Key Concepts: Port numbers route data to the correct application.
   - Key Protocols: TCP, UDP.

3. Interview Talking Point

> "Layer 4 is where we dictate the delivery strategy. For critical applications, I rely on the guaranteed, ordered segment delivery of TCP via the three-way handshake. For real-time streaming, I would opt for UDP to minimize overhead. This layer also utilizes port multiplexing to route traffic to the correct services securely."

---

### Layer 3: Network Layer

1. Plain-English Summary
   - The GPS routing system of the internet.
   - Assigns logical addresses and chooses the best path.

2. Key Technical Details
   - Core Function: Logical addressing and routing across networks.
   - Data Unit: Packets.
   - Key Concepts: Routers read destination IP addresses and forward packets.
   - Key Protocols: IPv4, IPv6, ICMP, OSPF, BGP.

3. Interview Talking Point

> "Layer 3 handles logical routing across the internet. My primary focus here is understanding IP addressing, subnetting, and how routers utilize protocols like BGP to find the optimal path for packets across complex, multi-node networks."

---

### Layer 2: Data Link Layer

1. Plain-English Summary
   - The local delivery driver for a LAN.
   - Moves data to the next device on the same network.

2. Key Technical Details
   - Core Function: Node-to-node transfer and error detection.
   - Data Unit: Frames.
   - Key Concepts: Switches use MAC addresses to forward traffic locally.
   - Key Protocols: Ethernet, MAC, ARP.

3. Interview Talking Point

> "The Data Link layer is all about local delivery using hardware MAC addresses. Understanding how switches forward frames and how ARP resolves IP addresses to physical addresses is fundamental, especially when securing local area networks against internal threats like ARP spoofing."

---

### Layer 1: Physical Layer

1. Plain-English Summary
   - The tangible physical medium.
   - Copper wires, fiber optics, Wi-Fi radio waves.

2. Key Technical Details
   - Core Function: Transmitting raw bits over a medium.
   - Data Unit: Bits.
   - Key Concepts: Voltages, pin layouts, radio frequencies, cabling.
   - Hardware: Hubs, repeaters, NICs, Cat6, fiber optic cables.

3. Interview Talking Point

> "Layer 1 represents the raw physical medium. While day-to-day engineering rarely involves splicing cables, knowing the physical limitations of fiber versus copper, or understanding how radio frequencies dictate Wi-Fi throughput, provides the baseline constraints for network latency and bandwidth."

## Example: OSI in a Web Transaction

Imagine a user executing an ACID-compliant fund transfer on a full-stack MERN banking application:

- Layer 7 (Application): The user clicks "Transfer $500" on React. The app generates an HTTP POST request.
- Layer 6 (Presentation): The request is formatted as JSON and encrypted with TLS.
- Layer 5 (Session): The browser attaches the session token and maintains an authorized connection.
- Layer 4 (Transport): TCP slices the encrypted JSON into numbered segments.
- Layer 3 (Network): IP addresses are assigned and packets are routed across the internet.
- Layer 2 (Data Link): The packet is sent from laptop to router using MAC addresses.
- Layer 1 (Physical): The bit stream travels over Wi-Fi radio waves.

### Interview Details

- L7-L5: Application logic, serialization, authentication.
- L4: TCP on port 443 for HTTPS and reliable delivery.
- L3: IP routing across routers and networks.
- L2-L1: Encapsulation into MAC frames and physical transmission.

> "To illustrate the OSI model, I look at how a standard API call functions in a full-stack environment. When a user triggers an action in the frontend, the Application layer formats the request, the Presentation layer encrypts it, and the Session layer authenticates it. The Transport layer ensures reliable delivery using TCP, while the Network layer routes IP packets across the internet. Finally, the Data Link and Physical layers handle the node-to-node hardware transmission."

## TCP/IP Model

![alt text](image-2.png)

The 5-layer TCP/IP model is what modern software and network engineers actually use.

### Layer 5: Application Layer

1. Plain-English Summary
   - Combines OSI layers 7, 6, and 5.
   - Includes application logic, data formatting, encryption, and sessions.

2. Key Technical Details
   - Core Function: Application services, formatting, encryption, session management.
   - Data Unit: Data / Message.
   - Key Protocols: HTTP/HTTPS, DNS, SMTP, SSH.

3. Interview Talking Point

> "In TCP/IP the Application layer absorbs data formatting and session management. When I build a backend in Node.js, my application code handles payload preparation before passing it down to the Transport layer."

---

### Layer 4: Transport Layer

1. Plain-English Summary
   - Shipping logistics.
   - Chooses reliability versus speed.

2. Key Technical Details
   - Core Function: Host-to-host communication, flow control, multiplexing.
   - Data Unit: Segments (TCP), Datagrams (UDP).
   - Key Protocols: TCP, UDP.

3. Interview Talking Point

> "The Transport layer dictates how data is delivered using port numbers and protocols. For database transactions I rely on TCP's three-way handshake. For low-latency streaming I use UDP."

---

### Layer 3: Internet / Network Layer

1. Plain-English Summary
   - Global GPS for packets.

2. Key Technical Details
   - Core Function: Logical addressing and routing.
   - Data Unit: Packets.
   - Key Protocols: IPv4, IPv6, ICMP, IPsec.

3. Interview Talking Point

> "The Network layer handles global routing via IP addressing. From a security perspective, this is where we configure subnets and deploy NAT to route traffic securely between private clouds and the public internet."

---

### Layer 2: Data Link Layer

1. Plain-English Summary
   - Local delivery within a LAN.

2. Key Technical Details
   - Core Function: Node-to-node frame delivery.
   - Data Unit: Frames.
   - Key Protocols: Ethernet, 802.11, ARP.

3. Interview Talking Point

> "The Data Link layer uses MAC addresses and switches for local frame delivery. ARP bridges IP addresses to hardware addresses, which is essential for diagnosing LAN issues."

---

### Layer 1: Physical Layer

1. Plain-English Summary
   - The actual physical medium.

2. Key Technical Details
   - Core Function: Mechanical and electrical signal transmission.
   - Data Unit: Bits.
   - Hardware: Cat5/Cat6 cables, fiber optics, hubs, antennas.

3. Interview Talking Point

> "Layer 1 is the raw physical medium transforming binary data into electrical, optical, or radio signals. Understanding its limitations helps set realistic performance expectations."

---
### Total working together
- Application layer sends lots of raw data to the transport layer
- TCP segments the data into smaller pieces and adds port numbers to create segments 
- It may also collect the data from network layer because the data in network layer is in the form of packets and TCP needs to convert it into segments.
- Congestion control and flow control are also handled by the transport layer to ensure that the network is not overwhelmed with too much data at once.
   - Congestion also check when data does not arrive
   - Maintains the order of segments and retransmits lost segments.

### Features :
- Connection-oriented: TCP establishes a connection before data transfer.
- Reliable: TCP ensures that data is delivered without errors and in the correct order.
- Flow control: TCP manages the rate of data transmission to prevent overwhelming the receiver.
- Congestion control: TCP adjusts the rate of data transmission based on network congestion.
- Error handling: TCP handles lost packets and retransmits them.
- Retransmission: TCP retransmits lost packets multiple times before giving up.
- Full-duplex communication: TCP allows simultaneous two-way communication between sender and receiver.

## Network Metrics

- Ping Time: round-trip travel time for a packet.
- Packet Loss: percentage of packets lost during transmission.
- Bandwidth: maximum data rate per second.
- Latency: time for a packet to travel from sender to destination.
- Jitter: variation in packet arrival times.
- Throughput: actual data rate achieved.
- Packet Delay: time from sender to arrival.

## Architectures

### Client-Server

1. Summary
   - A central server provides resources to clients.
   - The client requests; the server responds.

2. Technical Details
   - Centralized control, security, and monitoring.
   - Scalability via scale-up or scale-out.
   - Vulnerability: single point of failure.

3. Interview Talking Point

> "Client-server architecture is common in enterprise environments because it allows centralized governance, simplifies patch management, and provides a single choke point for security monitoring."

---

### Peer-to-Peer (P2P)

1. Summary
   - Decentralized network where every node is both client and server.

2. Technical Details
   - Every node must secure itself.
   - Highly resilient and scalable.
   - Use Cases: BitTorrent, blockchain, some VoIP.

3. Interview Talking Point

> "Peer-to-peer architectures offer resilience and horizontal scaling, but they are difficult to secure and audit in corporate infrastructure because there is no central control point."

## Important Networking Devices

### Repeater

- Operates at the Physical layer.
- Regenerates a signal bit-by-bit without amplifying noise.
- Extends the distance of the same network.
- Two-port device.

### Hub

- Multiport repeater at the Physical layer.
- Broadcasts incoming data to all ports.
- All connected devices remain in the same collision domain.

#### Types of Hub

- Active Hub: has its own power supply, can boost and retransmit signals.
- Passive Hub: relays signals without boosting them.

### Bridge

- Operates at the Data Link layer.
- Filters traffic using MAC addresses.
- Connects two LANs on the same protocol.
- Two-port device.

#### Types of Bridge

- Transparent Bridge: stations are unaware of it; supports bridge forwarding and learning.
- Source Routing Bridge: hosts specify the route; uses discovery frames.

### Switch

- A multiport bridge at the Data Link layer.
- Forwards data only to the destination port.
- Performs error checking and reduces unnecessary traffic.
- Divides collision domains but not broadcast domains.

### Router

- Operates mainly at the Network layer.
- Forwards packets based on IP addresses.
- Connects LANs and WANs.
- Maintains routing tables.
- Divides broadcast domains.

### Gateway

- Connects one network to another, often to the internet.
- Often considered a router at the Network layer.
- Two-port device.

### Brouter

- Bridge Router combines bridge and router functions.
- Works at both Data Link and Network layers.
- Routes packets between networks and filters LAN traffic.

![alt text](image-1.png)

## Protocols

### Web Protocols

- HTTP
- DHCP: configures IP addresses on a network.
- FTP
- SMTP
- POP3 & IMAP
- SSH
- VNC
- Telnet
- UDP: stateless connection protocol

### Sockets

- A socket is a software endpoint for sending and receiving network data.
- It is one end of a two-way communication link between two programs.

### Ports

- A port is a logical endpoint that routes data to specific applications.
- Identified by a 16-bit number from 0 to 65535.
- A socket is the combination of an IP address and a port.

### Ephemeral Ports

- Temporarily assigned by the OS to client applications.
- Used as source ports for outbound connections.
- Released after the session ends.

### HTTP

- Hypertext Transfer Protocol is a stateless, application-layer request-response protocol.
- It transfers hypertext documents and resources across the web.
- It operates on a client-server model.
- HTTP uses TCP.

### Keep-Alive

- Keeps the connection open between client and server.

### Status Codes

- 1xx: Informational
- 2xx: Success
- 3xx: Redirection
- 4xx: Client Error
- 5xx: Server Error

### Cookie

- A small amount of data stored by a web server on the client's device.
- Sent back to the server with each request.
- Used to identify the user's session.

### Third-Party Cookies

- A cookie set by a third-party website.
- Used to track user actions across multiple sites.

## How Email Works

### Summary (The Postal Relay)

- Sending email is like dropping a letter in a mailbox.
- The sending server looks up DNS to find the receiving server.
- The email travels to the destination mail server.
- The receiver pulls it down to read it.

### Key Details

#### Push (Sending)

- SMTP: Simple Mail Transfer Protocol.
- Used only to push email forward.
- Ports: 25 (unencrypted), 587 (encrypted submission with TLS).

#### Routing

- DNS MX records tell the sending server which mail server handles the destination domain.

#### Pull (Receiving)

- IMAP: synchronizes email between server and client.
  - Ports: 143 (unencrypted), 993 (encrypted).
- POP3: downloads email to the device and may delete it from the server.
  - Ports: 110 (unencrypted), 995 (encrypted).

### Interview Talking Point

> "Email transmission relies on a multi-protocol Application Layer architecture operating over reliable TCP connections. Outbound mail routing is handled by SMTP, which queries DNS MX records to find the recipient's server. Inbound retrieval uses IMAP to sync across devices or POP3 to download and clear messages. Modern systems should wrap these protocols in TLS on ports 587 and 993 for secure transport."

### Command

```bash
nslookup -type=mx google.com
```

## DNS

### Summary (The Internet's Phonebook)

- DNS maps human-readable names to IP addresses.
- Computers understand IPs, not domain names.
- A Fully Qualified Domain Name is read right-to-left: subdomain, second-level domain, top-level domain.

### Key Terms

- TLD: Top-Level Domain, e.g. `.com`, `.edu`, `.gov`.
- SLD: Second-Level Domain, e.g. `google`.
- Subdomain: e.g. `mail` in `mail.google.com`.

### DNS Resolution Process

1. Browser/OS cache.
2. Resolver (ISP) query.
3. Root server points to TLD server.
4. TLD server points to authoritative name server.

### Protocol Details

- DNS uses UDP port 53 for normal queries.
- Falls back to TCP port 53 for larger payloads.

### Common DNS Records

- A record: IPv4 address.
- AAAA record: IPv6 address.
- CNAME: alias to another domain.
- MX: mail exchanger record.

### Interview Talking Point

> "DNS is the hierarchical, decentralized translation layer of the internet. It resolves domain names into IP addresses using UDP port 53. When diagnosing network problems, I verify DNS resolution first to ensure A records and CNAMEs are correct and local caches are not stale."

## Transport vs. Network Layer

### Summary

- Transport Layer (Layer 4): manages data delivery strategy, ports, reliability.
- Network Layer (Layer 3): manages logical addressing and routing.

### Plain-English Analogy

- Transport Layer is the Shipping Manager.
- Network Layer is the National Postal Service.

### Key Details

- Transport Layer creates segments or datagrams with port headers.
- Network Layer creates packets with IP headers.
- Transport uses port numbers to demultiplex traffic to applications.
- Network uses IP addresses to forward traffic to hosts.

### Handover

1. Layer 4 encapsulates application data into a segment.
2. Layer 3 encapsulates the segment into a packet.
3. Receiver strips the IP header and passes the segment to Layer 4.
4. Layer 4 strips the port header and delivers the data to the application.

### Interview Talking Point

> "The boundary between Transport and Network is critical: Layer 4 handles end-to-end reliability and port multiplexing, while Layer 3 handles host-to-host routing. Firewalls use Layer 3 rules for IP/subnet filtering and Layer 4 rules for port/service filtering."

## Multiplexing and Demultiplexing

### Summary

- Multiplexing: many application streams combined into one transport stream.
- Demultiplexing: one incoming transport stream split into multiple application streams.

### Technical Details

- Port numbers range from 0 to 65535.
- A socket is IP address + port number, e.g. `192.168.1.50:443`.
- Both TCP and UDP perform multiplexing and demultiplexing.

### Interview Talking Point

> "Transport multiplexing lets a single host handle multiple simultaneous connections by tagging each stream with a port number. Demultiplexing routes incoming data to the correct application socket. This is fundamental for firewall rules and securing application traffic."

---

## While sending data to ur friends computer the data might get corrupted. 

- To check if the data is corrupted or not we can use checksum.
- Checksum is a value calculated from the data using a specific algorithm.
- The sender calculates the checksum and sends it along with the data.
- The receiver then checks the checksum and if it matches, it means the data is not corrupted.
- If the checksum does not match, it means the data has been corrupted.

---

## How would i know that my friend has received the data i sent to him?

- Timers are used to check if the data has been received or not.
- The sender starts a timer after sending the data.
- If the timer expires before receiving an acknowledgment from the receiver, it means the data has not been received and the sender can resend the data.
- If the timer expires after receiving an acknowledgment from the receiver, it means the data has been received and the sender can stop the timer.

![alt text](image-3.png)


- But if the acknowledgment is lost, the sender will think that the data has not been received and will resend the data, which can lead to duplicate data being sent to the receiver.

![alt text](image-4.png)

- To avoid this, the sender can use a sequence number to keep track of the data being sent and received. The sender can include the sequence number in the acknowledgment, so that the sender can know if the acknowledgment is for the correct data or not.
---

## UDP (User Datagram Protocol)

- UDP is a connectionless protocol that does not guarantee delivery of data.
- It is faster than TCP because it does not have the overhead of establishing a connection and ensuring reliable delivery.
- UDP is used for applications that require low latency and can tolerate some data loss, such as video streaming, online gaming, and VoIP (Voice over IP).
- UDP does not use sequence numbers or acknowledgments, so it does not have the same mechanisms for handling lost or duplicate data as TCP.
- UDP uses checksums for error detection, but it does not have a mechanism for retransmitting lost data or ensuring that data is received in order.

- UDP Data PAcket Structure:
  - Source Port (16 bits)
  - Destination Port (16 bits)
  - Length (16 bits)
  - Checksum (16 bits)
  - Data (variable length)

- Total Size of UDP header is 8 bytes (64 bits) and the data can be up to 65,507 bytes (65,535 - 8 bytes for header).

- Use Cases for UDP:
  - DNS queries - fast and can tolerate some loss
  - Streaming media (audio/video)
  - Online gaming
  - VoIP (Voice over IP)

--- 

### 3 - way handshake in TCP:

1. Client sends SYN (synchronize) to server to initiate connection.
2. Server responds with SYN-ACK (synchronize-acknowledge) to acknowledge the client's request and synchronize with the client.
3. Client sends ACK (acknowledge) to server to acknowledge the server's response and establish the connection.

- SYN: Synchronize -> used to initiate a connection and synchronize sequence numbers between client and server.
- SYN-ACK: Synchronize-Acknowledge
- ACK: Acknowledge


## Now we go into Network layer

- Here the data we have is in the form of packets.
- Here  we work with routers and IP addresses.
- Routers are used to connect different networks together and route packets between them.
- IP addresses are used to identify devices on a network and route packets to the correct destination.

- It consists of routing and forwarding tables that help in determining the best path for the packets to reach their destination.

---
### Understanding IPv4
- IPv4 (Internet Protocol version 4) is the fourth version of the Internet Protocol.
- It uses a 32-bit address space, which allows for approximately 4.3 billion unique IP addresses.

- An IPv4 address is typically represented in dotted decimal notation, consisting of four octets separated by periods (e.g., 237.84.2.178).
- Each octet can range from 0 to 255, allowing for a total of 256 possible values per octet.
- IPv4 addresses are divided into classes (A, B, C, D, E) based on the number of bits allocated for the network and host portions of the address.
- Class A: 8 bits for network portion, 24 bits for host portion.
- Class B: 16 bits for network portion, 16 bits for host portion.
- Class C: 24 bits for network portion, 8 bits for host portion.
- Class D: reserved for multicast groups.
- Class E: reserved for experimental use.

- The first 3 tells the address and the last one tells the host. So in the example above, 237.84.2 is the network address and 178 is the host address or device address.

---
### Understanding IPv6
- IPv6 (Internet Protocol version 6) is the successor to IPv4 and was developed to address the limitations of IPv4, particularly the exhaustion of available IP addresses.
- IPv6 uses a 128-bit address space, which allows for a vastly larger number of unique IP addresses (approximately 3.4 x 10^38).
- An IPv6 address is typically represented in hexadecimal notation, consisting of eight groups of four hexadecimal digits separated by colons (e.g., 2001:0db8:85a3:0000:0000:8a2e:0370:7334).
- IPv6 addresses can be abbreviated by omitting leading zeros and using double colons (::) to represent consecutive groups of zeros.
- IPv6 includes features such as improved security, better support for mobile devices, and simplified network
configuration through stateless address autoconfiguration (SLAAC).   

---
### Control Plane :
- the routing decisions are made in the control plane. It is responsible for determining the best path for data to travel across the network. This involves maintaining routing tables, which contain information about the network topology and the best routes to different destinations.
- The control plane uses routing protocols (e.g., OSPF, BGP) to exchange information with other routers and update the routing tables accordingly.

1) Static Routing: In static routing, the network administrator manually configures the routing tables. This is suitable for small networks with simple topologies.
2) Dynamic Routing: In dynamic routing, the routing tables are updated automatically based on changes in the network topology. This is suitable for large networks with complex topologies.

---

### Internet Protocol (IP)
- IP is a network layer protocol that provides logical addressing and routing of packets across networks.
- IP addresses are used to identify devices on a network and route packets to the correct destination.

---

### Class of IP Addresses
- Class A: 0.0.0.0 - 127.255.255.255 
- Class B: 128.0.0.0 - 191.255.255.255
- Class C: 192.0.0.0 - 239.255.255.255
- Class D: 240.0.0.0 - 239.255.255.255
- Class E: 240.0.0.0 - 255.255.255.255

---

### Subnetting
- Subnetting is the process of dividing a larger network into smaller subnetworks (subnets).
- It allows for better organization and management of IP addresses within a network.
- Subnetting is done by dividing the network into smaller segments, called subnets, and assigning different IP addresses to each subnet.
- Each subnet has a unique IP address range, which is called a subnet mask.
- The subnet mask is used to determine the network address and broadcast address for each subnet.
- Subnetting is useful for organizing devices and resources on a network, as it allows for better control over the network topology and IP address assignment.

---
###  Reserved IP Addresses

They  are used to identify devices on a network and route packets to the correct destination. They are reserved for specific purposes and cannot be used for general communication on the internet.These are loopback addresses that are used for testing and troubleshooting purposes. They allow a device to communicate with itself without sending data over the network.


Examples of reserved IP addresses include:
- Local Host: 127.0.0.1

---
### Packets
- A packet is a unit of data that is transmitted over a network.
- It consist of 
   - Header: contains control information such as source and destination IP addresses, protocol type, and other metadata.
   - Payload: contains the actual data being transmitted.
   - Checksum: is used to verify that the packet has not been corrupted during transmission.
   - TTL (Time to Live): is a field in the packet header that specifies the maximum number of hops (routers) that the packet can pass through before it is discarded. This helps prevent packets from circulating indefinitely in the network.

---


### Middleboxes:
- Middleboxes are network devices that perform functions other than simple packet forwarding.
1) Firewalls: They monitor and control incoming and outgoing network traffic based on predetermined security rules. They can block or allow traffic based on IP addresses, ports, and protocols.
   - Stateful Firewall: tracks the state of active connections and makes decisions based on the context of the traffic.
   - Stateless Firewall: makes decisions based on individual packets without considering the state of the connection.
2) Load Balancers: They distribute incoming network traffic across multiple servers to ensure that no single server becomes overwhelmed. This helps improve performance and reliability.
3) NAT (Network Address Translation) Devices: They translate private IP addresses used within a local network to public IP addresses that can be accessed from the internet. This is useful for accessing resources on the internet from a private network.
![alt text](image-5.png)
---
## Now we go into Data Link Layer
- Here the data we have is in the form of frames.
- Here we work with switches and MAC addresses.
- Switches are devices that forward frames based on their destination MAC address.
- MAC addresses are used to identify devices on a network and route frames to the correct destination.
- The Data Link layer is responsible for node-to-node delivery of frames within a local area network (LAN).
- It also performs error detection and correction to ensure that frames are delivered without errors.

### DHCP (Dynamic Host Configuration Protocol)
- DHCP is a network protocol used to automatically assign IP addresses and other network configuration parameters to devices on a network.
- It allows devices to join a network without manual configuration.
- When a device connects to a network, it sends a DHCP request to the DHCP server, which responds with an IP address and other configuration information.
- DHCP operates on UDP port 67 for the server and port 68 for the client.
- DHCP is a stateless protocol, meaning that it does not maintain any state between requests and responses.
- DHCP is often used in conjunction with DNS (Domain Name System) to provide automatic hostname resolution for devices on a network.

### Frame
- A frame is a unit of data that is transmitted at the Data Link layer.
- It consists of a header, payload, and trailer.
- The header contains information such as the source and destination MAC addresses, frame type, and other metadata.
- The payload contains the actual data being transmitted.
- The trailer contains checksum information to verify that the frame has not been corrupted during transmission.
- The maximum size of a frame is typically 1500 bytes, which is known as the Maximum Transmission Unit (MTU). If a frame exceeds this size, it may be fragmented into smaller frames for transmission.

### ARP (Address Resolution Protocol)
- ARP is a network protocol used to map an IP address to a MAC address.
- When a device wants to communicate with another device on the same network, it needs to know the MAC address of the destination device.
- The device sends an ARP request to the network, asking "Who has this IP address?".
- The device with the matching IP address responds with its MAC address, allowing the sender to create a frame with the correct destination MAC address for communication.
- ARP is a stateless protocol, meaning that it does not maintain any state between requests and responses.
- ARP is often used in conjunction with DHCP (Dynamic Host Configuration Protocol) to automatically assign IP addresses and other network configuration parameters to devices on a network.