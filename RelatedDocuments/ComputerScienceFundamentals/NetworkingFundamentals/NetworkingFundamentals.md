# Networking Fundamentals

## Basics
- [What Is a Computer Network?](#what-is-a-computer-network)
- [What Are the Types of Networks (LAN and WAN)?](#what-are-the-types-of-networks-lan-and-wan)
- [What Is the OSI Model?](#what-is-the-osi-model)
- [What Is the TCP/IP Model?](#what-is-the-tcpip-model)
- [What Is the Difference Between the OSI and TCP/IP Models?](#what-is-the-difference-between-the-osi-and-tcpip-models)
- [What Are Network Protocols?](#what-are-network-protocols)
- [Basics Quick Revision](#basics-quick-revision)

## IP Addressing
- [What Is an IP Address?](#what-is-an-ip-address)
- [What Is the Difference Between IPv4 and IPv6?](#what-is-the-difference-between-ipv4-and-ipv6)
- [What Is the Difference Between Public and Private IP Addresses?](#what-is-the-difference-between-public-and-private-ip-addresses)
- [What Is a Subnet Mask?](#what-is-a-subnet-mask)
- [What Is a MAC Address?](#what-is-a-mac-address)
- [What Is the Difference Between an IP Address and a MAC Address?](#what-is-the-difference-between-an-ip-address-and-a-mac-address)
- [What Is a Default Gateway?](#what-is-a-default-gateway)
- [IP Addressing Quick Revision](#ip-addressing-quick-revision)

## Ports and Network Communication
- [What Is a Port Number?](#what-is-a-port-number)
- [What Is the Difference Between an IP Address and a Port Number?](#what-is-the-difference-between-an-ip-address-and-a-port-number)
- [What Are the Common Port Numbers?](#what-are-the-common-port-numbers)
- [What Is a Socket?](#what-is-a-socket)
- [What Is DNS?](#what-is-dns)
- [How Does DNS Resolution Work?](#how-does-dns-resolution-work)
- [Ports and Network Communication Quick Revision](#ports-and-network-communication-quick-revision) 

## Network Infrastructure
- [What Is a Router?](#what-is-a-router)  
- [What Is a Switch?](#what-is-a-switch)  
- [What Is a Firewall?](#what-is-a-firewall)  
- [What Is NAT?](#what-is-nat)  
- [What Is a Proxy Server?](#what-is-a-proxy-server)  
- [What Is a Load Balancer?](#what-is-a-load-balancer)   
- [Network Infrastructure Quick Revision](#network-infrastructure-quick-revision) 

## Practical Networking for Backend Developers
- [What Happens When You Enter a URL in a Browser?](#what-happens-when-you-enter-a-url-in-a-browser)  
- [How Does a Backend Application Communicate with a Database Server?](#how-does-a-backend-application-communicate-with-a-database-server)    
- [What Is the Relationship Between DNS and Service Availability?](#what-is-the-relationship-between-dns-and-service-availability)  
- [What Happens When a Server Is Unreachable?](#what-happens-when-a-server-is-unreachable)  
- [What Is the Difference Between Connection Timeout and Request Timeout?](#what-is-the-difference-between-connection-timeout-and-request-timeout)  
- [How Do You Troubleshoot Network Connectivity Issues?](#how-do-you-troubleshoot-network-connectivity-issues)  
- [What Are Common Networking Issues in Production?](#what-are-common-networking-issues-in-production)  
- [Practical Networking Quick Revision](#practical-networking-quick-revision)  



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
* **The Internet:** A global network of interconnected networks, often considered the largest WAN.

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
| **3** | **Transport** | Provides process-to-process communication and transport services such as reliability and flow control. | TCP, UDP |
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
| **What It Means** | Ensures reliable data delivery by detecting lost or corrupted data and retransmitting it when necessary. | Ensures that data is delivered to the application in the same order it was sent. |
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
- Can be accessed from the Internet when routing, firewall rules, and service configuration allow it.

### 2. Private IP Address (Internal IP)

A Private IP Address is used for communication within private networks, such as home, office, or corporate networks.

- Commonly assigned to devices connected to a local network.
- Not directly routable over the public Internet.
- Can be reused across different private networks.



### 3. What Is NAT (Network Address Translation)?

**NAT (Network Address Translation)** is a networking technique that translates IP addresses in packet headers as packets pass between networks.

One common type of NAT is **PAT (Port Address Translation)**, which translates both IP addresses and port numbers.

PAT allows multiple devices with Private IP Addresses to access the Internet using a single Public IP Address. It uses different source port numbers to distinguish connections and forward incoming responses to the correct internal devices.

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



# Ports and Network Communication

## What Is a Port Number?

A **Port Number** is a 16-bit number used by transport protocols such as TCP and UDP to identify a specific application or service endpoint on a device.

It allows multiple applications to communicate over the network using the same IP address.

Port numbers range from `0` to `65535` because a port number is represented using **16 bits**.  
$2^{16} - 1 = 65535$  
Therefore, there are **65,536 possible port numbers** (from `0` to `65535`).

**Example:**
- A web server may listen on port `443` for HTTPS traffic.
- A database server may listen on port `1433` for SQL Server connections.

## What Is the Difference Between an IP Address and a Port Number?

An IP address identifies a network destination, while a port number identifies the destination application or service on that device.

| IP Address | Port Number |
|---|---|
| Identifies a device's network interface. | Identifies an application endpoint within a device. |
| Used for network addressing and routing. | Used to deliver data to the appropriate process. |
| IPv4 uses 32 bits; IPv6 uses 128 bits. | Uses 16 bits. |
| Example: `192.168.1.10` | Example: `443` |

**Example:** `192.168.1.10:443`

- `192.168.1.10` identifies the destination IP address.
- `443` identifies the destination port.

Together with a transport protocol (TCP or UDP), they identify a network endpoint.

## What Are the Common Port Numbers?

Some port numbers are commonly associated with specific network services.

| Port | Protocol / Service | Purpose |
|---|---|---|
| `20, 21` | FTP | File transfer |
| `22` | SSH | Secure remote access |
| `25` | SMTP | Sending email |
| `53` | DNS | Domain name resolution |
| `80` | HTTP | Web communication |
| `110` | POP3 | Receiving email |
| `143` | IMAP | Email access |
| `443` | HTTPS | Secure web communication |
| `1433` | Microsoft SQL Server | Database connections |
| `3306` | MySQL | Database connections |
| `5432` | PostgreSQL | Database connections |
| `3389` | RDP | Remote Desktop access |

**Port Number Ranges:**

- **Well-Known Ports (0–1023):** Assigned to commonly used standard services.
- **Registered Ports (1024–49151):** Registered for specific applications and services.
- **Dynamic/Private Ports (49152–65535):** Commonly used for temporary client-side connections.

**Note:** These are standard assignments; applications can use different ports when configured to do so.

## What Is a Socket?

A **Socket** is a communication endpoint that an application uses to send and receive data over a network.

To understand it, consider the following example:

Imagine a server running two applications:

- A Web Server listening on port `80`.
- Another application listening on port `5000`.

The server has the IP address `192.168.1.10`.

If a client wants to communicate with the Web Server, it uses:

`192.168.1.10:80`

If it wants to communicate with the other application, it uses:

`192.168.1.10:5000`

In this example:

- **IP Address:** Identifies the server (which device?).
- **Port Number:** Identifies the application endpoint on that server (which application/service?).
- **Socket:** Is the software endpoint that the application uses to send and receive network data.

### How Are They Related?
A network socket endpoint is identified by an IP address, a port number, and a transport protocol (TCP or UDP).

For example:

`TCP + 192.168.1.10 + 5000`

This identifies a TCP socket endpoint on the server.

**In .NET:** The `System.Net.Sockets.Socket` class allows applications to create sockets and communicate over a network using TCP or UDP.


## What Is DNS?

**DNS (Domain Name System)** is a distributed naming system that translates domain names into IP addresses.

It allows users and applications to access services using human-readable names instead of remembering IP addresses.

**Example:**

`www.example.com` → `93.184.216.34`

## How Does DNS Resolution Work?

**DNS Resolution** is the process of finding the IP address associated with a domain name.

A simplified resolution process is:

1. The application requests the IP address of a domain.
2. The operating system checks its local DNS cache.
3. If the result is not cached, the request is sent to a configured DNS resolver.
4. If necessary, the resolver queries other DNS servers to find the answer.
5. The resolver returns the IP address to the client.
6. The client can use that IP address to connect to the destination server.

**Important:**
- DNS results are commonly cached to reduce lookup time.
- DNS commonly uses UDP port `53`.
- TCP port `53` is also used, including for certain responses and DNS zone transfers.
- DNS resolution provides the IP address that the client can use to connect to the destination server.

## Ports and Network Communication Quick Revision

1. **Port Number:** Identifies an application or service endpoint using TCP or UDP.
2. **IP Address:** Identifies the network destination.
3. **Port Ranges:** Well-Known (0–1023), Registered (1024–49151), Dynamic/Private (49152–65535).
4. **Socket:** A software endpoint used for network communication.
5. **DNS:** Translates domain names into IP addresses.
6. **DNS Resolution:** The process of finding the IP address associated with a domain name.



# Network Infrastructure

## What Is a Router?

A **Router** is a network device that forwards packets between different IP networks.

It uses IP addresses and routing information to determine where packets should be sent.

**Example:**  
A home router connects the local network to the Internet and forwards traffic between them.

> **Important:** A router commonly acts as the default gateway for devices on a local network.

## What Is a Switch?

A **Switch** is a network device that connects devices within a local network and forwards Ethernet frames based on MAC addresses.

It learns which devices are connected to its ports and uses that information to forward frames to the appropriate destination.

**Example:**   
An office switch connects computers, printers, and servers within the same local network.

**Router vs Switch:**

| Router | Switch |
|---|---|
| Connects different IP networks. | Connects devices within a local network. |
| Forwards packets based on IP addresses. | Forwards frames based on MAC addresses. |
| A traditional router operates at the **Network layer (Layer 3)**. | A traditional switch operates at the **Data Link layer (Layer 2)**. |

> **Note:** Layer 3 switches can also perform routing between different IP networks.

## What Is a Firewall?

A **Firewall** is a security system that monitors and controls network traffic based on predefined security rules.

It can allow or block traffic based on criteria such as:
- Source and destination IP addresses.
- Port numbers.
- Network protocols.

**Example:**   
A server firewall may allow incoming HTTPS traffic on port `443` while blocking unauthorized connections to other ports.

**Purpose:** Protects systems and networks from unauthorized network access.

## What Is NAT?

**NAT (Network Address Translation)** is a networking technique that translates IP addresses in packet headers as packets pass between networks.

One common type of NAT is **PAT (Port Address Translation)**, which translates both IP addresses and port numbers.

PAT allows multiple devices with Private IP Addresses to access the Internet using a single Public IP Address. It uses different source port numbers to distinguish connections and forward incoming responses to the correct internal devices.

**Example:**

- Computer: `192.168.1.10`
- Mobile Phone: `192.168.1.11`
- Router Public IP: `203.0.113.5`

When both devices access the Internet, PAT translates their private source IP addresses into the router's Public IP Address and uses different port numbers to distinguish their connections.


**Important:** NAT and Firewall are different:
- NAT translates network addresses.
- A Firewall controls which network traffic is allowed or blocked.

## What Is a Proxy Server?

A **Proxy Server** is an intermediary that sits between a client and another server, handling requests on behalf of one side.


---

### What Is a Forward Proxy?
A **Forward Proxy** is a server that receives requests from clients and forwards them to external servers on their behalf.

**Common responsibilities include:**
- Hiding clients' original IP addresses from destination servers.
- Filtering and controlling outgoing traffic.
- Caching responses.
- Enforcing organizational access policies.


**Example:**  
A company may use a proxy server to control employees' access to external websites.

When an employee tries to access an external website, the request first goes to the Proxy Server through the company's network. The proxy checks whether the website is allowed by the company's policies. If allowed, it forwards the request to the destination server; otherwise, it blocks the request.

---

### What Is a Reverse Proxy?

A **Reverse Proxy** is a server that receives requests from clients and forwards them to one or more backend servers.

> Unlike a forward proxy, which acts on behalf of clients, a reverse proxy acts on behalf of backend servers.

**Common responsibilities include:**
- Routing requests to backend services.
- SSL/TLS termination.
- Load balancing.
- Caching.
- Hiding internal server details.

**Example:**   
A company may use a reverse proxy to manage incoming requests to its web application.

When a user tries to access the company's website, the request first goes to the reverse proxy instead of directly to the backend server. The reverse proxy forwards the request to the appropriate backend server, which processes the request and returns the response through the reverse proxy to the user.


## What Is a Load Balancer?

A **Load Balancer** distributes incoming network traffic across multiple backend servers to improve availability, scalability, and resource utilization.

Instead of sending all requests to one server, it distributes them across available servers according to a configured algorithm.

> **Note:** A Reverse Proxy can also perform load balancing by distributing requests across multiple backend servers.

Common distribution methods include:
- **Round Robin:** Distributes requests across servers in sequence.
- **Least Connections:** Directs new connections to the server with the fewest active connections.
- **Weighted Distribution:** Sends more traffic to servers with higher assigned capacity.  

**Example:**    

A website runs three instances of an ASP.NET Core application. A load balancer distributes incoming requests among them.


**Benefits:**  
- Improves application availability.
- Helps handle increased traffic.
- Prevents a single server from becoming overloaded.
- Supports scaling across multiple application instances.

## Network Infrastructure Quick Revision

1. **Router:** Connects different IP networks and forwards packets.
2. **Switch:** Connects devices within a local network and forwards frames.
3. **Firewall:** Controls network traffic based on security rules.
4. **NAT:** Translates IP addresses between networks.
5. **PAT:** Translates IP addresses and port numbers, allowing multiple devices to share a single Public IP Address.
6. **Proxy Server:** Acts as an intermediary that sits between a client and another server, handling requests on behalf of one side.
7. **Forward Proxy:** Receives requests from clients and forwards them to external servers on their behalf.
8. **Reverse Proxy:** Receives requests from clients and forwards them to one or more backend servers.
9. **Load Balancer:** Distributes traffic across multiple backend servers.




# Practical Networking for Backend Developers

## What Happens When You Enter a URL in a Browser?

When you enter a URL in a browser, several steps happen before the requested page is displayed.

The simplified process is:

1. **URL Parsing:** The browser identifies the protocol, domain name, port (if specified), and requested path.
2. **DNS Resolution:** The browser resolves the domain name into an IP address. The result may already exist in a cache.
3. **Connection Establishment:** The browser establishes a connection with the server:
   - TCP for HTTP/1.1 and HTTP/2.
   - QUIC over UDP for HTTP/3.
4. **TLS Handshake:** For HTTPS, TLS establishes a secure connection. With HTTP/3, TLS is integrated into the QUIC connection establishment.
5. **HTTP Request:** The browser sends an HTTP request to the server.
6. **Request Processing:** The request may pass through a reverse proxy or load balancer before reaching the backend application.
7. **HTTP Response:** The server returns an HTTP response containing a status code, headers, and possibly a response body.
8. **Page Rendering:** The browser processes the response and displays the page.

> **Important:** This is a simplified flow. Some steps may be skipped or reused because of caching, existing connections, or other optimizations.



## How Does a Backend Application Communicate with a Database Server?

A backend application communicates with a database server over a network using the database's communication protocol.

The simplified process is:

1. **DNS Resolution:** If the database connection string uses a hostname, the application resolves it into an IP address.
2. **Connection Establishment:** The application establishes a TCP connection to the database server's IP address and port.
3. **TLS (Optional):** If configured, TLS secures the communication between the application and the database.
4. **Authentication:** The application authenticates with the database using the configured credentials or authentication mechanism.
5. **Query Execution:** The application sends database commands using the database protocol.
6. **Response:** The database processes the commands and returns the results.

**Example:**

A .NET application connecting to SQL Server might use:

- Database Server: `db.example.com`
- Port: `1433`
- Protocol: TCP
- Database Protocol: TDS (Tabular Data Stream)

> **Important: Connection Pooling**  
> Connection pooling allows an application to reuse existing database connections instead of creating a new connection for every database operation.  
> This reduces connection overhead and improves performance.

## What Is the Relationship Between DNS and Service Availability?

DNS helps clients locate services by resolving domain names into IP addresses.

For example:

`api.example.com` → `203.0.113.10`

However, **DNS resolution does not guarantee that the service is available.**

A DNS lookup may succeed while the server is:

- Down or unreachable.
- Not listening on the required port.
- Blocked by a firewall.
- Unable to process requests.

DNS records can also be cached according to their TTL (Time To Live). Therefore, changes to DNS records may not be reflected immediately everywhere.

> **Important:** DNS helps locate a service, while health checks and monitoring help determine whether that service is healthy and available.


## What Happens When a Server Is Unreachable?

When a client tries to communicate with a server but cannot establish communication or receive a response, the operation may fail or eventually time out.

Possible causes include:

- **DNS Failure:** The hostname cannot be resolved.
- **Network Routing Issues:** Packets cannot reach the destination network.
- **Firewall Restrictions:** Network traffic is blocked.
- **Server Unavailable:** The server is down or unreachable.
- **Port Not Listening:** The server is running, but no service is accepting connections on the requested port.
- **TLS Problems:** The secure connection cannot be established because of certificate or configuration issues.
- **Network Delays:** The response takes longer than the allowed timeout.

**Example:**

A backend application tries to connect to a database, but the database server is unavailable.

The application may eventually receive a connection timeout exception.

> **Important:** A failed connection does not necessarily mean the server itself is down. The problem may exist anywhere along the communication path.



## What Is the Difference Between Connection Timeout and Request Timeout?

Both timeouts limit how long an application waits, but they apply to different parts of an operation.

---

### Connection Timeout
A **Connection Timeout** defines how long a client waits while trying to establish a connection with a remote server.

**Example:**  
A backend application tries to establish a TCP connection with a database server, but the connection cannot be established within the configured time.
The connection attempt times out.

---

### Request Timeout
A **Request Timeout** defines how long an application allows an entire request or operation to take before it times out.

**Example:**  
A backend application sends an HTTP request to an external API.
The connection is established successfully, but the API takes too long to return a response.
The request may time out.

---

### Comparison

| Feature | Connection Timeout | Request Timeout |
|---|---|---|
| Purpose | Limits connection establishment time | Limits the overall request or operation time |
| When It Applies | While establishing a connection | During the complete request operation |
| Example | Cannot connect to a database server | API takes too long to respond |

> **Note:** Exact timeout behavior and configuration depend on the library or framework being used.


## How Do You Troubleshoot Network Connectivity Issues?

When a backend application cannot communicate with another service, troubleshoot the connection systematically.

A practical checklist:

1. **Check the Hostname:** Make sure the hostname is correct.

2. **Check DNS Resolution:** Verify that the hostname resolves to the expected IP address.

   **Test:** Use `nslookup` to check DNS resolution.

   ```powershell
   nslookup api.example.com
   ```

3. **Check the IP Address and Port:** Confirm that the destination IP and port are correct.

4. **Check Network Connectivity:** Verify that the destination is reachable from the application environment.

   **Test:** Use `ping` to test basic network reachability.
   ```powershell
   ping api.example.com
   ```
   **Note:** A failed `ping` does not necessarily mean the server is unreachable. `ping` uses ICMP, which may be blocked by a firewall or disabled on the destination server. The server may still be reachable through other protocols, such as TCP or HTTPS.
5. **Check TCP Port Connectivity:** Verify that the required TCP port is reachable.

   **Test:** Use `Test-NetConnection` to check connectivity to a specific TCP port.
   ```powershell
   Test-NetConnection api.example.com -Port 443
   ```

6. **Check the Destination Service:** Confirm that the service is running and listening on the expected port.

   **Test:** Use `netstat` on the destination server to check listening ports and active network connections.
   ```powershell
   netstat -ano
   ```

7. **Check TLS Configuration:** Verify certificates and TLS settings if the connection is secured.

   **Test:** Use `curl -v` to inspect the HTTPS connection and identify possible TLS errors.

   ```powershell
   curl.exe -v https://api.example.com
   ```

8. **Check Logs and Exceptions:** Examine application and server logs to identify the failure.



## What Are Common Networking Issues in Production?

Backend applications can experience several networking problems in production.

| Issue | Description | Possible Impact |
|---|---|---|
| DNS Resolution Failure | A hostname cannot be resolved. | Application cannot locate the service. |
| Connection Timeout | A connection cannot be established within the allowed time. | Requests or operations fail. |
| Request Timeout | A service takes too long to respond. | Slow requests or failed operations. |
| High Latency | Network communication takes longer than expected. | Increased response time. |
| Packet Loss | Some network packets fail to reach their destination. | Retransmissions, delays, or connection problems. |
| Connection Pool Exhaustion | All available database connections in the pool are in use. | New operations may wait or fail. |
| Firewall Restrictions | Required network traffic is blocked. | Services cannot communicate. |
| TLS Certificate Issues | A certificate is expired, invalid, or incorrectly configured. | Secure connections fail. |
| Load Balancer Issues | Traffic is routed incorrectly or to unhealthy instances. | Requests fail or become unreliable. |

### How Can You Reduce These Problems?

Some common practices include:

- Configure appropriate connection and request timeouts.
- Use connection pooling when supported.
- Implement retries for suitable transient failures.
- Use exponential backoff to avoid overwhelming an unavailable service with repeated requests.
- Monitor application health, response times, and error rates.
- Keep TLS certificates valid and correctly configured.
- Configure load balancer health checks.
- Avoid retrying non-idempotent operations blindly, because retries may cause duplicate operations.



## Practical Networking Quick Revision

- **URL Request Flow:** URL parsing → DNS resolution → connection establishment → TLS (HTTPS) → HTTP request → response.
- **Backend-to-Database Communication:** Resolve the database hostname, establish a connection, authenticate, and exchange database commands.
- **DNS:** Resolves domain names into IP addresses but does not guarantee service availability.
- **Unreachable Server:** Can result from DNS, routing, firewall, server, port, or TLS problems.
- **Connection Timeout:** Limits the time allowed to establish a connection.
- **Request Timeout:** Limits the time allowed for an overall request or operation.
- **Troubleshooting:** Check DNS, IP, port, connectivity, firewall, service status, TLS, and logs.
- **Production Networking:** Monitor failures and latency, use appropriate timeouts, and handle transient failures carefully.