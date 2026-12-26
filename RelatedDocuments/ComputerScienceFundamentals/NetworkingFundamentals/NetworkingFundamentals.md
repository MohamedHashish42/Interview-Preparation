# Networking Fundamentals

### Basics
- [What Is a Computer Network?](#what-is-a-computer-network)
- [What Are the Types of Networks (LAN and WAN)?](#what-are-the-types-of-networks-lan-and-wan)
- [What Is the OSI Model?](#what-is-the-osi-model)
- [What Is the TCP/IP Model?](#what-is-the-tcpip-model)
- [What Is the Difference Between the OSI and TCP/IP Models?](#what-is-the-difference-between-the-osi-and-tcpip-models)
- [What Are Network Protocols?](#what-are-network-protocols)
- [Basics Quick Revision](#basics-quick-revision)

### IP Addressing
- [What Is an IP Address?](#what-is-an-ip-address)
- [What Is the Difference Between IPv4 and IPv6?](#what-is-the-difference-between-ipv4-and-ipv6)
- [What Is the Difference Between Public and Private IP Addresses?](#what-is-the-difference-between-public-and-private-ip-addresses)
- [What Is a Subnet Mask?](#what-is-a-subnet-mask)
- [What Is a MAC Address?](#what-is-a-mac-address)
- [What Is the Difference Between an IP Address and a MAC Address?](#what-is-the-difference-between-an-ip-address-and-a-mac-address)
- [What Is a Default Gateway?](#what-is-a-default-gateway)
- [IP Addressing Quick Revision](#ip-addressing-quick-revision)



# Basics
## What Is a Computer Network?

A **computer network** is a group of interconnected devices that communicate and share resources over communication links.

* **Shared resources:** Files, printers, applications, and internet access.
* **Example:** Computers connected within an office network to share files and access shared printers.



## What Are the Types of Networks (LAN and WAN)?

Networks are classified based on the geographical area they cover.

### 1. LAN (Local Area Network)

* **Coverage:** Connects devices within a limited geographical area.
* **Examples:** A home, office, or school network.
* **Characteristics:** Typically provides high-speed communication within that area.

### 2. WAN (Wide Area Network)

* **Coverage:** Connects devices or smaller networks across large geographical areas.
* **Examples:** Networks connecting company offices across different cities or countries.
* **The Internet:** A global network of interconnected networks and is often described as the largest WAN.

| Feature | LAN | WAN |
| --- | --- | --- |
| **Geographical area** | Limited (building, campus, home) | Large (cities, countries, global) |
| **Typical speed** | High local speed | Varies depending on the connection technology and distance. |

## What Is the OSI Model?

The **OSI (Open Systems Interconnection) Model** is a conceptual framework that describes how network communication is organized into **seven layers**.

Each layer has specific responsibilities and interacts with the layers above and below it.  
It helps developers and network engineers understand network communication and troubleshoot networking issues.

### The Seven OSI Layers

| Layer | Name | Main Responsibility |
| --- | --- | --- |
| **7** | **Application** | Provides network services to applications. |
| **6** | **Presentation** | Handles data representation, translation, encryption, and compression. |
| **5** | **Session** | Establishes, manages, and terminates communication sessions. |
| **4** | **Transport** | Provides end-to-end data delivery and transport control. |
| **3** | **Network** | Handles logical addressing and routing between networks. |
| **2** | **Data Link** | Handles frame delivery and MAC addressing within a local network. |
| **1** | **Physical** | Transmits raw bits through physical media. |

> **Key Takeaway:**    
> When sending data, it moves **down** the layers from Layer 7 to Layer 1.     
> When receiving data, it moves **up** from Layer 1 to Layer 7.   
> Each layer adds or processes control information required for communication.  


## What Is the TCP/IP Model?

The **TCP/IP (Transmission Control Protocol/Internet Protocol) Model** describes how devices communicate over interconnected networks, including the Internet.

It is typically presented with **four layers**:

| Layer | Name | Main Responsibility | Examples |
| --- | --- | --- | --- |
| **4** | **Application** | Provides application-level communication services. | HTTP, DNS, FTP |
| **3** | **Transport** | Handles process-to-process communication, reliability, and flow control. | TCP, UDP |
| **2** | **Internet** | Handles logical addressing and packet routing. | IP |
| **1** | **Network Access** | Handles local network communication and physical transmission. | Ethernet, Wi-Fi |

> **Note:** The TCP/IP model is based on protocols used in real-world Internet communication. Some references use a **five-layer** model by separating the Network Access layer into **Data Link** and **Physical** layers.

## What Is the Difference Between the OSI and TCP/IP Models?

Both models describe network communication, but they differ in structure and purpose.

| Aspect | OSI Model | TCP/IP Model |
| --- | --- | --- |
| **Number of layers** | 7 layers | 4 layers (5 in some references) |
| **Origin** | Developed by ISO | Developed through U.S. DoD research efforts |
| **Nature** | Conceptual reference model | Practical model based on Internet protocols |
| **Upper layers** | Separates Session, Presentation, and Application | Combines them into one Application layer |
| **Lower layers** | Separates Data Link and Physical | Combines them into one Network Access layer |

### Layer Mapping

| OSI Model | TCP/IP Model |
| --- | --- |
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

**In simple words:** The OSI model provides a detailed framework for understanding network communication, while the TCP/IP model describes the architecture used by Internet protocols.

> **Note:**   
> The layer mapping is conceptual, the layers do not always correspond exactly.

## What Are Network Protocols?

A **network protocol** is a set of rules that defines how devices communicate and exchange data over a network. Protocols specify how data is formatted, transmitted, received, and interpreted.


### Common Network Protocols

| Protocol | Full Name | Main Function |
| --- | --- | --- |
| **HTTP** | Hypertext Transfer Protocol | Defines how web clients and servers exchange requests and responses. |
| **HTTPS** | Hypertext Transfer Protocol Secure | Secures HTTP communication using TLS. |
| **TCP** | Transmission Control Protocol | Provides connection-oriented (establishes a connection before sending data), reliable, and ordered data delivery between applications. |
| **UDP** | User Datagram Protocol | Provides connectionless (sends data without establishing a connection or performing a handshake first) data delivery without guaranteeing delivery or packet ordering. |
| **IP** | Internet Protocol | Provides logical addressing and enables packets to be routed between networks. |
| **DNS** | Domain Name System | Resolves domain names, such as `google.com`, into IP addresses. |
| **FTP** | File Transfer Protocol | Transfers files between clients and servers over a network. |

#### Reliable Delivery vs. Ordered Delivery in TCP and UDP

| Aspect | Reliable Delivery | Ordered Delivery |
| --- | --- | --- |
| **What It Means** | Ensures that data is delivered without loss or corruption. <br> Lost data is detected and retransmitted when necessary. | Ensures that data is delivered to the application in the same order it was sent. |
| **TCP vs. UDP** | **TCP:** Provides reliable delivery using acknowledgments and retransmissions. <br> **UDP:** Does not guarantee delivery or provide automatic retransmission. | **TCP:** Provides ordered delivery. <br> **UDP:** Does not guarantee packet ordering. |



### Example: What Happens When You Visit a Website?

1. **DNS Resolution:** Resolves the domain name into an IP address.
2. **Transport Connection:** Establishes the required transport connection (**TCP** or **QUIC**).
3. **TLS Security (HTTPS):** Negotiates encryption and authentication as part of establishing the secure connection.
4. **HTTP Exchange:** Defines how the client and server exchange requests and responses.
5. **IP Routing:** Handles packet addressing and routing across networks.

> **Protocol Notes:**
> * **HTTP/1.1** and **HTTP/2** typically use **TCP**.
> * **HTTP/3** uses **QUIC** over **UDP**.
> * **HTTPS** uses **TLS** to secure HTTP communication, with **HTTP/3** integrating **TLS 1.3** into **QUIC**.


## Basics Quick Revision

1. **Computer Network:** Connected devices that communicate and share resources.
2. **LAN:** A network covering a limited geographical area.
3. **WAN:** A network connecting devices or networks across large geographical areas.
4. **OSI Model:** A conceptual model consisting of seven layers.
5. **TCP/IP Model:** A practical networking model consisting of four layers (or five in some references).
6. **Network Protocol:** Rules that define how devices communicate and exchange data.
7. **OSI vs TCP/IP:** OSI explains networking through seven conceptual layers, while TCP/IP describes the architecture used by Internet protocols.



# IP Addressing

## What Is an IP Address?

An **IP (Internet Protocol) Address** is a logical address assigned to a device or network interface to identify it and enable communication over an IP network.

An IP address helps identify the source and destination of network packets.

**Example:** A server might have an IP address such as `192.168.1.10`.

## What Is the Difference Between IPv4 and IPv6?

IPv4 and IPv6 are two versions of the Internet Protocol used to identify devices on IP networks.

| IPv4 | IPv6 |
| --- | --- |
| Uses 32-bit addresses. | Uses 128-bit addresses. |
| Written in dotted-decimal format. | Written in hexadecimal format separated by colons. |
| Provides approximately 4.3 billion addresses. | Provides a vastly larger address space. |
| Example: `192.168.1.10` | Example: `2001:db8::1` |

**Main Difference:** IPv6 was introduced primarily to address the limited address space of IPv4 and provides additional improvements to IP addressing and network configuration.

## What Is the Difference Between Public and Private IP Addresses?

IP addresses can be classified as **Public IP Addresses** or **Private IP Addresses** based on how they are used in network communication.

### 1. Public IP Address (External IP)
A Public IP Address is an IP address that is globally routable on the public Internet and is used to identify a network interface or endpoint for Internet communication.

- Assigned by an Internet Service Provider (ISP) or another authorized network allocation process.
- Globally routable over the Internet.
- Can be reachable from the Internet when routing and firewall rules allow it.

### 2. Private IP Address (Internal IP)

A Private IP Address is used for communication within private networks, such as home, office, or corporate networks.

- Commonly assigned to devices connected to a local network.
- Not directly routable over the public Internet.
- Can be reused across different private networks.



### 3. What Is NAT (Network Address Translation)?

NAT is a networking technique that translates IP addresses in packet headers as packets pass between networks.

One common type of NAT is **PAT (Port Address Translation)**, which translates both IP addresses and port numbers.

PAT allows multiple devices with Private IP Addresses to access the Internet using a single Public IP Address. It uses different port numbers to keep track of each device's connections and forward incoming responses to the correct device.

**Example:**

- Computer: `192.168.1.10`
- Mobile Phone: `192.168.1.11`
- Router Public IP: `203.0.113.5`

When both devices access the Internet, PAT translates their private source IP addresses into the router's Public IP Address and uses different port numbers to distinguish their connections.

**Main Difference:**

- **Public IP:** Used for communication across the public Internet.
- **Private IP:** Used for communication within private networks.
- **NAT:** Translates IP addresses between networks.

## What Is a Subnet Mask?
A **Subnet Mask** is a 32-bit number used with an **IPv4** address to identify which bits represent the network portion and which bits represent the host portion.

- **Network Portion:** Identifies the network.
- **Host Portion:** Identifies a specific interface within that network.

**Example:**

Suppose we have:
- **IP Address:** `192.168.1.10`
- **Subnet Mask:** `255.255.255.0` (`/24`)

In this case:
- `192.168.1` represents the network portion.
- `10` represents the host portion.

This is because the subnet mask `255.255.255.0` indicates that the first 24 bits represent the network portion, while the remaining 8 bits represent the host portion.

**For more detail:** [Subnet Mask](./SubnetMask.md)


## What Is a MAC Address?

A **MAC (Media Access Control) Address** is a link-layer address associated with a network interface and used for communication within a local network.

It is commonly represented as six hexadecimal pairs.

**Example:** `00:1A:2B:3C:4D:5E`

**Important:**

- MAC addresses operate at the Data Link layer of the OSI model.
- IP addresses operate at the Network layer.
- A network interface may use a configured or randomized MAC address instead of its factory-assigned address.

## What Is the Difference Between an IP Address and a MAC Address?

Both addresses help deliver network traffic, but they serve different purposes.

| IP Address | MAC Address |
| --- | --- |
| Logical network address. | Link-layer address. |
| Operates at the Network layer. | Operates at the Data Link layer. |
| Used for communication across networks. | Used for communication within a local network segment. |
| Can change depending on network configuration. | Usually associated with a network interface, but can be changed or randomized. |
| IPv4 uses 32 bits; IPv6 uses 128 bits. | Common Ethernet MAC addresses use 48 bits. |


**In simple words:**

- IP identifies the network destination.
- MAC identifies the local network interface used to deliver a frame.

**Example:** When a device sends data to another device on a different network, IP addressing identifies the remote destination, while the local frame is addressed to the MAC address of the next hop, usually the default gateway.



## What Is a Default Gateway?


A **Default Gateway** is a network device (usually a router) that forwards data from a device on a local network to devices on other networks.

It provides a path to other networks, including the Internet.


**How It Works**  

When a device wants to communicate with another device, it checks whether the destination IP address belongs to its local subnet.

- **Same Subnet:** The device sends data directly to the destination device using its MAC address, typically resolved through ARP (Address Resolution Protocol).
- **Different Subnet:** The device sends data to the Default Gateway, which forwards it toward the destination network.

**Example**  

Consider the following network:

- Your Computer IP: `192.168.1.10`
- Default Gateway IP: `192.168.1.1`
- Destination IP: `8.8.8.8`

When your computer wants to send data to `8.8.8.8`:

1. Your computer checks whether `8.8.8.8` belongs to its local subnet.
2. Since it belongs to a different network, your computer sends the data to the Default Gateway (`192.168.1.1`), using the router's MAC Address as the destination MAC address. The destination IP address remains `8.8.8.8` because that is the final destination.
3. The router receives the data and forwards it toward the destination network.

> **Important:** The default gateway is typically the local router's IP address on the same subnet.


## IP Addressing Quick Revision

1. **IP Address:** A logical address used to identify devices or network interfaces on an IP network.
2. **IPv4:** Uses 32-bit addresses.
3. **IPv6:** Uses 128-bit addresses.
4. **Public IP:** Used for communication over the public Internet.
5. **Private IP:** Used within private networks.
6. **NAT:** Translates IP addresses between networks.
7. **PAT:** Translates IP addresses and port numbers, allowing multiple devices to share a single Public IP Address.
8. **Subnet Mask:** Identifies the network and host portions of an IPv4 address.
9. **Default Gateway:** Forwards traffic destined for other networks.
10. **MAC Address:** A link-layer address used for local network communication.
11.  **IP vs MAC:** IP supports routing between networks; MAC supports frame delivery on a local network segment.

