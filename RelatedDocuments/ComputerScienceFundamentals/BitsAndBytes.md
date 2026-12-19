# Bits and Bytes

## What Is a Bit?

A **bit** (Binary Digit) is the smallest unit of data in computing. It can have only one of two values:
* `0` (OFF)
* `1` (ON)

Computers represent and process all data using bits.


## What Is a Byte?

A **byte** is a unit of digital information consisting of **8 bits**.

A byte contains 8 binary digits and can represent **256** different patterns, ranging from `00000000` to `11111111`. When interpreted as an unsigned number, these patterns represent values from **0 to 255**.

### Why 0 to 255 Instead of 1 to 256?

An 8-bit byte can represent 256 different patterns, but computers commonly start counting from `0`.
* **Smallest pattern:** `00000000` -> `0`
* **Largest pattern:** `11111111` -> `255`

Therefore, the total number of possible values is:

```text
2^8 = 256
```



## Bits vs. Bytes

Bits and bytes are also used to measure data sizes and transfer speeds.

| Unit | Symbol | Size |
| :--- | :---: | :--- |
| **Bit** | `b` | One binary digit |
| **Byte** | `B` | 8 bits |
| **Kilobyte** | `KB` | 1,000 bytes |
| **Megabyte** | `MB` | 1,000 KB |
| **Gigabyte** | `GB` | 1,000 MB |
| **Terabyte** | `TB` | 1,000 GB |

> **Important:**
> * `b` (lowercase) represents **bits**.
> * `B` (uppercase) represents **bytes**.
> * Internet speeds are commonly measured in **bits per second (bps)**.
> * File sizes are commonly measured in **bytes**



## Binary Units vs. Decimal Units

Computer storage and memory measurements can use either decimal or binary units.

| Decimal Unit (SI — base 1,000) | Equivalent (SI) | Binary Unit (IEC — base 1,024) | Equivalent (IEC) |
| --- | --- | --- | --- |
| 1 KB | 1,000 Bytes | 1 KiB | 1,024 Bytes |
| 1 MB | 1,000 KB | 1 MiB | 1,024 KiB |
| 1 GB | 1,000 MB | 1 GiB | 1,024 MiB |
| 1 TB | 1,000 GB | 1 TiB | 1,024 GiB |

Storage manufacturers commonly use decimal units, while some operating systems and tools display binary-based values.


## Bits and Bytes in Practice

Understanding bits and bytes helps explain several everyday computing concepts:
* **File Sizes:** Files are commonly measured in bytes, KB, MB, or GB.
* **Internet Speed:** Network speeds are commonly measured in Mbps (Megabits per second).
* **Memory:** RAM capacity is commonly measured in GB.
* **Data Transfer:** Files are transferred over networks as sequences of bits.

### Example: Understanding Internet Speed

Suppose your internet connection provides a speed of `100 Mbps`. To estimate the theoretical transfer speed in megabytes per second:

```text
100 / 8 = 12.5 MB/s
```

Therefore, a `100 Mbps` connection can theoretically transfer `12.5 MB` per second. Actual download speeds are usually lower due to network overhead and other factors.

## Key Takeaways

* A **bit** is the smallest unit of data and holds either `0` or `1`.
* A **byte** consists of 8 bits and contains 256 possible binary patterns.
* `b` represents **bits**, while `B` represents **bytes**.
- File sizes are commonly measured in bytes, while network speeds are commonly measured in bits per second.
* **Decimal units** use powers of 1,000, while **binary units** use powers of 1,024.
