
# Number Systems in Computer Science

## What Is a Number System?

A number system is a way of representing numbers using a specific set of digits or symbols.

In computer science, number systems are important because computers use them to store, process, and communicate information.

Four commonly used number systems in computer science are:

1. **Decimal** (Base 10)
2. **Binary** (Base 2)
3. **Octal** (Base 8)
4. **Hexadecimal** (Base 16)
   
Let's understand each one.

## Types of Number Systems

### 1. Decimal Number System (Base 10)

The standard system for everyday human counting.
* **Digits:** `0`–`9` (10 digits)
* **Place value:** Powers of $10$ ($\dots, 10^2, 10^1, 10^0$)

**Example:**
$$325_{10} = 3 \times 10^2 + 2 \times 10^1 + 5 \times 10^0 = 300 + 20 + 5 = 325$$


---


### 2. Binary Number System (Base 2)

The fundamental number system used by digital computers, representing information using two binary digits (`0` and `1`).

* **Digits:** `0`, `1` (2 digits)
* **Place value:** Powers of $2$ ($\dots, 2^3, 2^2, 2^1, 2^0$)

**Example:**

$$1011_2 = 1 \times 2^3 + 0 \times 2^2 + 1 \times 2^1 + 1 \times 2^0 = 8 + 0 + 2 + 1 = 11_{10}$$

---

### 3. Octal Number System (Base 8)
A base-8 number system that provides a compact representation of binary values, with each octal digit corresponding to **3 binary bits**.

* **Digits:** `0`–`7` (8 digits)
* **Place value:** Powers of $8$ ($\dots, 8^2, 8^1, 8^0$)

**Example:**

$$25_8 = 2 \times 8^1 + 5 \times 8^0 = 16 + 5 = 21_{10}$$


---

### 4. Hexadecimal Number System (Base 16)
A base-16 number system that provides a compact representation of binary values, with each hexadecimal digit corresponding to **4 binary bits** (one nibble).

It is widely used for memory addresses, color codes, and low-level debugging.


* **Symbols:** `0`–`9` and `A`–`F` (16 symbols)
* **Place value:** Powers of $16$ ($\dots, 16^2, 16^1, 16^0$)

| Hex Symbol | `A` | `B` | `C` | `D` | `E` | `F` |
| --- | --- | --- | --- | --- | --- | --- |
| **Decimal Value** | 10 | 11 | 12 | 13 | 14 | 15 |

**Example:**

$$2\text{A}_{16} = 2 \times 16^1 + 10 \times 16^0 = 32 + 10 = 42_{10}$$



## Comparison Between the Four Number Systems

| Number System | Base | Digits / Symbols | Primary Role |
| --- | --- | --- | --- |
| **Decimal** | 10 | `0`–`9` | Everyday human arithmetic and display |
| **Binary** | 2 | `0`, `1` | Hardware logic, storage, and bit operations |
| **Octal** | 8 | `0`–`7` | Compact view of 3-bit binary groups (e.g., Unix file permissions) |
| **Hexadecimal** | 16 | `0`–`9`, `A`–`F` | Compact view of 4-bit binary groups (e.g., addresses, colors) |


## Number System Conversion

**Conversion** changes how a value is written without changing its underlying quantity.

| Decimal | Binary | Octal | Hexadecimal |
| --- | --- | --- | --- |
| $10_{10}$ | $1010_2$ | $12_8$ | $\text{A}_{16}$ |

> **Important:** All four representations above equal the same numerical value.

### Core Conversion Rules and Worked Examples

* **Binary to Decimal:** Multiply each bit by $2^n$ (from right to left, starting at $n = 0$) and sum the products.  
*Example:* Convert $1101_2$ to decimal:  
$$1 \times 2^3 + 1 \times 2^2 + 0 \times 2^1 + 1 \times 2^0 = 8 + 4 + 0 + 1 = 13_{10}$$



* **Decimal to Binary:** Repeatedly divide by $2$ and read the remainders from bottom to top.  
*Example:* Convert $13_{10}$ to binary:  
$13 \div 2 = 6$ remainder `1`,  
$6 \div 2 = 3$ remainder `0`,  
$3 \div 2 = 1$ remainder `1`,             
$1 \div 2 = 0$ remainder `1` $\rightarrow 1101_2$.  


* **Decimal to Binary (with fraction):** Split into integer and fractional parts, convert each separately, and join them with a decimal point.
*Example:* Convert $13.625_{10}$ to binary:
**Integer part ($13$):**  
$13 \div 2 = 6$ remainder `1`,  
$6 \div 2 = 3$ remainder `0`,  
$3 \div 2 = 1$ remainder `1`,  
$1 \div 2 = 0$ remainder `1` $\rightarrow 1101_2$ (read from bottom to top).  
**Fractional part ($0.625$):**  
$0.625 \times 2 = 1.25$ integer `1` (keep fraction $0.25$),  
$0.25 \times 2 = 0.50$ integer `0` (keep fraction $0.50$),  
$0.50 \times 2 = 1.00$ integer `1` (fraction reaches `0`, stop) $\rightarrow .101_2$ (read from top to bottom).  
**Combined result:** $1101.101_2$.   
  > **Note:** Some decimal fractions (such as $0.3$) never reach a fractional remainder of `0` when multiplied by $2$; instead, their binary digits repeat infinitely. When this happens, stop after a set number of bits (such as $4$ or $5$ bits after the point) and round or treat the result as an approximation.  
  > **Quick Example: Converting $0.3_{10}$ (Stopped at $5$ Bits)**  
  >* $0.3 \times 2 = 0.6 \rightarrow$ integer bit `0`, remaining fraction $0.6$
  >* $0.6 \times 2 = 1.2 \rightarrow$ integer bit `1`, remaining fraction $0.2$
  >* $0.2 \times 2 = 0.4 \rightarrow$ integer bit `0`, remaining fraction $0.4$
  >* $0.4 \times 2 = 0.8 \rightarrow$ integer bit `0`, remaining fraction $0.8$
  >* $0.8 \times 2 = 1.6 \rightarrow$ integer bit `1`, remaining fraction $0.6$ (Notice $0.6$ has already appeared—the pattern will repeat.)  
  Stopping at $5$ fractional bits gives approximately $.01001_2$.

* **Decimal to Octal:** Repeatedly divide the decimal number by $8$ and read the remainders from bottom to top.  
*Example:* Convert $83_{10}$ to octal:  
$83 \div 8 = 10$ remainder `3`,    
$10 \div 8 = 1$ remainder `2`,             
$1 \div 8 = 0$ remainder `1` $\rightarrow 123_8$.    

* **Decimal to Hexadecimal:** Repeatedly divide the decimal number by $16$, replace remainders $10$–$15$ with `A`–`F`, and read from bottom to top.  
*Example:* Convert $254_{10}$ to hexadecimal:    
$254 \div 16 = 15$ remainder `14` (`E`),  
$15 \div 16 = 0$ remainder `15` (`F`) $\rightarrow \text{FE}_{16}$.  


* **Binary to Octal:** Group bits in sets of **3** from right to left, then convert each group to `0`–`7`.  
*Example:* Convert $101110_2$ to octal:    
Group into `101` and `110` $\rightarrow 5_8$ and $6_8 \rightarrow 56_8$.

* **Binary to Hexadecimal:** Group bits in sets of **4** from right to left, then convert each group to `0`–`F`.  
*Example:* Convert $10111110_2$ to hexadecimal:    
Group into `1011` and `1110` $\rightarrow \text{B}_{16}$ and $\text{E}_{16} \rightarrow \text{BE}_{16}$.


## Key Takeaways
* The **base** determines the number of unique digits used in a number system and the place values, which are powers of that base.
* **Binary** drives digital circuits, while **octal** and **hexadecimal** make binary patterns faster for humans to read.

> **Final Note:** Different number systems represent the same value using different bases, forming a fundamental concept in computer science.