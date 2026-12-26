# Subnet Mask

Let's understand the concept using a simple example: An Apartment Building.

Imagine you have an apartment building with many apartments:

- **Building** = **Network:** Represents the network.
- **Apartment Number** = **Host:** Represents a device inside the network.
- **Building Address** + **Apartment Number = IP Address:** Represents the complete address of a device.

So, a Subnet Mask tells us which part of an IP address represents the building (Network) and which part represents the apartment (Host).

## 1. What Is a Subnet Mask?

A **Subnet Mask** is a 32-bit number used with an **IPv4** address to identify which bits represent the network portion and which bits represent the host portion.

- **Network Portion:** Identifies the network (the building).
- **Host Portion:** Identifies a specific interface within that network (the apartment).

**Example:**
Suppose we have:
- **IP Address:** `192.168.1.10`
- **Subnet Mask:** `255.255.255.0` (`/24`)

In this case:
- `192.168.1` represents the network portion (the building).
- `10` represents the host portion (the apartment).

This is because the subnet mask `255.255.255.0` indicates that the first 24 bits represent the network portion, while the remaining 8 bits represent the host portion.

IP Address Division

```mermaid
flowchart TD
    A["IP Address: 192.168.1.10"]
    A --> B["Network Portion"]
    A --> C["Host Portion"]
    B --> D["192.168.1"]
    C --> E["10"]
    D --> F["Building Address"]
    E --> G["Apartment Number"]
    style B fill:#d1fae5,stroke:#059669,color:#064e3b
    style C fill:#ffedd5,stroke:#ea580c,color:#9a3412
```

## 2. How Does a Subnet Mask Work?

### A. Binary Logic

Computers work using the Binary system, which consists of only two numbers: 0 and 1.

In a Subnet Mask:

- `1`: Represents the Network Portion.
- `0`: Represents the Host Portion.

For example:

Subnet Mask:
```text
255.255.255.0
```

In Binary:
```text
11111111.11111111.11111111.00000000
```

Notice:
- The first 24 bits are `1` → Network Portion.
- The last 8 bits are `0` → Host Portion.

Think of it like this:
- The first 24 bits identify the building.
- The last 8 bits identify the apartments inside the building.

---

### B. Bitwise AND
Imagine you have two devices, **PC1 and PC2**, each device uses its IP Address and Subnet Mask to determine its Network Address, and want to know whether they belong to the same network or different networks.

The computer performs a **Bitwise AND** operation between each **device's IP address and its Subnet Mask**.

The result is called the Network Address.

**Example**  
All devices use this Subnet Mask:  
`255.255.255.0`  




| Device | IP Address | IP Binary | Mask Binary (`255.255.255.0`) | Bitwise AND Result (Binary) | Network Address (Decimal) |
| --- | --- | --- | --- | --- | --- |
| **PC1** | `192.168.1.10` | `11000000.10101000.00000001.00001010` | `11111111.11111111.11111111.00000000` | `11000000.10101000.00000001.00000000` | `192.168.1.0` |
| **PC2** | `192.168.1.20` | `11000000.10101000.00000001.00010100` | `11111111.11111111.11111111.00000000` | `11000000.10101000.00000001.00000000` | `192.168.1.0` |
| **PC3** | `192.168.2.10` | `11000000.10101000.00000010.00001010` | `11111111.11111111.11111111.00000000` | `11000000.10101000.00000010.00000000` | `192.168.2.0` |


**Understanding the Result**
|Device  |Network Address (Decimal)|
|------- |-------------------------|
|PC1 | `192.168.1.0`|
|PC2  |`192.168.1.0`|
|PC3  | `192.168.2.0`|

- **PC1 and PC2** belong to the same network (the same building).
- **PC3** belongs to a different network (another building).


> **Important:** When two devices belong to different IP networks, communication between them requires routing, typically through a Router.

---

### C. CIDR Notation

CIDR is a shorter way to write a Subnet Mask using a slash (/).

For example:  
`/24`
This means that the first 24 bits of the Subnet Mask are set to `1`, representing the Network Portion.

Therefore:
```text
/24 = 255.255.255.0
```
This means:  
- First 24 bits = Network.  
- Last 8 bits = Host.

## 3. Common Subnet Mask Examples

Let's look at some common Subnet Masks and understand how many devices each network can support.

|Subnet Mask | CIDR | Network Bits | Host Bits | Usable Hosts|
|----------  | ---- | ------------ |---------- | ------------|
|`255.255.255.0` | `/24` | 24 | 8 | 254|
|`255.255.255.128` | `/25` | 25 | 7 | 126|
|`255.255.255.192` | `/26` | 26 | 6 | 62|
|`255.255.0.0` | `/16` | 16 | 16 | 65,534|

### How Do We Calculate the Number of Hosts?
We use this formula:
`2^{Host\ Bits}-2`

**Why do we subtract 2?**  
Because two addresses are reserved:
1. **Network Address:** Identifies the network itself (the building).
2. **Broadcast Address:** Used to send data to all devices in the network.

**Example:**  
`/24`  
We have 8 Host Bits.  
`2^8-2=256-2=254`

So, a /24 network supports 254 usable IPv4 host addresses under the traditional subnetting rules.

## 4. Final Summary

Let's remember our apartment building example:

| Networking Term | Apartment Building Example| 
|-----------------|-----------------------------|
| IP Address | Complete building and apartment address| 
| Subnet Mask | Determines building and apartment portions| 
| Network | The apartment building| 
| Host | An apartment (device)| 
| Router | A device that connects different networks| 
| CIDR (/24) | A shorter way to define the network portion| 



**The most important thing to remember:**  
A Subnet Mask helps us identify which network a device belongs to and which part of its IP address identifies the device itself.