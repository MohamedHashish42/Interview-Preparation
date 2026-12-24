# Networking Fundamentals

### Basics
- [What Is a Computer Network?](#what-is-a-computer-network)
- [What Are the Types of Networks (LAN and WAN)?](#what-are-the-types-of-networks-lan-and-wan)
- [What Is the OSI Model?](#what-is-the-osi-model)
- [What Is the TCP/IP Model?](#what-is-the-tcpip-model)
- [What Is the Difference Between the OSI and TCP/IP Models?](#what-is-the-difference-between-the-osi-and-tcpip-models)
- [What Are Network Protocols?](#what-are-network-protocols)
- [Basics Quick Revision](#basics-quick-revision)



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