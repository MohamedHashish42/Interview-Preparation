# Data Representation

## What Is Data Representation?

**Data Representation** is the way computers encode, store, and process different types of data such as numbers, characters, and other values using binary digits (`0` and `1`).

Computers do not understand numbers, letters, or symbols directly. Instead, they represent all data using combinations of bits.

The same sequence of bits can represent different values depending on how it is interpreted. For example, the 8-bit sequence:

```text
11111111
```

Can represent:
* **255** as an unsigned integer.
* **-1** as a signed integer using Two's Complement.
* **A character**, depending on the character encoding.


## 1. Integer Representation

An **integer** is a whole number without a fractional part, such as `5`, `0`, or `-10`.

Computers store integers using a fixed number of bits. The bit width determines the range of values that can be represented. The examples below use **8-bit** types (such as `byte` and `sbyte` in C#), while wider types like `int` **(32-bit)** can represent much larger ranges.

There are two common ways to represent integers:
* **Unsigned Integers:** Represent zero and positive numbers only.
* **Signed Integers:** Represent negative numbers, zero, and positive numbers.

---

### 1.1 Unsigned Integers

An **unsigned integer** represents only non-negative values (zero and positive numbers).

All bits are used to represent the numerical value, and each bit position contributes a non-negative value. For an unsigned integer with n bits, the range is:

```text
0 to 2^n - 1
```


#### Example: 8-bit Unsigned Integer

An 8-bit unsigned integer has 256 possible patterns, representing values from `0` to `255`.

#### Bit Weights

Each bit position has a weight determined by its power of 2:

| Bit Position | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Power of 2** | `2^7` | `2^6` | `2^5` | `2^4` | `2^3` | `2^2` | `2^1` | `2^0` |
| **Value (Weight)** | `128` | `64` | `32` | `16` | `8` | `4` | `2` | `1` |


- To calculate the decimal value, add the weights of the positions containing `1`.
   ```text
   Binary:  00000101
   Value:   4 + 1 = 5
   ```

* **Smallest pattern:** `00000000` -> `0`
* **Largest pattern:** `11111111` -> `255`
   ```text
   128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255
   ```

#### Unsigned Number Line

```text
0 ─────────────────────────────────────────────────────────────► 255
[00000000]                                               [11111111]
(Smallest)                                                (Largest)
```

---

### 1.2 Signed Integers

A **signed integer** can represent negative numbers, zero, and positive numbers.

A common representation is **Two's Complement**, which allows the same binary system to represent both positive and negative integers. For an `n`-bit signed integer using Two's Complement, the range is:

```text
-2^(n-1) to 2^(n-1) - 1
```

#### Example: 8-bit Signed Integer

An 8-bit signed integer still has 256 possible binary patterns, but they represent values from `-128` to `127`.

In Two's Complement, the leftmost bit (`Bit 7`) has a negative weight instead of a positive weight.

#### Bit Weights

| Bit Position | Bit 7 (Sign) | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Power of 2** | `-2^7` | `2^6` | `2^5` | `2^4` | `2^3` | `2^2` | `2^1` | `2^0` |
| **Value (Weight)** | `-128` | `64` | `32` | `16` | `8` | `4` | `2` | `1` |

To calculate the decimal value, add the weights of all positions containing `1`.

* **Most negative pattern:**
  ```text
  10000000 = -128
  ```

* **Negative one:**
  ```text
  11111111 = -128 + 64 + 32 + 16 + 8 + 4 + 2 + 1
           = -1
  ```

* **Zero:**
  ```text
  00000000 = 0
  ```

* **Largest positive pattern:**
  ```text
  01111111 = 64 + 32 + 16 + 8 + 4 + 2 + 1
           = 127
  ```

#### Signed Number Line

```text
-128 ───────────────────── -1   0   1 ─────────────────────► +127
[10000000]          [11111111] [00000000]              [01111111]
```

There are:
* **128** negative values (`-128` to `-1`).
* **1** zero (`0`).
* **127** positive values (`1` to `127`).

Total:

```text
128 + 1 + 127 = 256
```

> **Important:** A signed byte does not lose any binary patterns. Instead, the same 256 patterns are interpreted differently.

---


### When Should We Use Each?

* **Unsigned:** When values cannot be negative, such as color channels, sizes, and counts.
* **Signed:** When values can be positive or negative, such as temperatures, offsets, and changes.

> **Important:** A byte in memory is simply 8 bits. Whether it represents a signed or unsigned number depends on the data type and how the program interprets it.




## 2. Two's Complement

**Two's Complement** is the standard binary representation used by modern computers for signed integers.

It allows computers to perform addition and subtraction using the same binary addition circuitry, simplifying arithmetic operations for both positive and negative numbers.

---

### How Does Two's Complement Determine the Sign?

In Two's Complement, the **Most Significant Bit (MSB)** (the leftmost bit) determines whether the represented value is negative or non-negative.

- **MSB = 0:** The number is zero or positive.
- **MSB = 1:** The number is negative.

For example, using 8 bits:

```text
00000101 =  5
11111011 = -5
```

**Important:** The **MSB** is not a separate sign indicator. It is part of the binary representation and has a negative weight.

For an `n`-bit Two's Complement integer, the **MSB** has a weight of `-2^(n-1)`, while the remaining bits have their usual positive weights.
| Bit Position | Bit 7 (Sign) | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Power of 2** | `-2^7` | `2^6` | `2^5` | `2^4` | `2^3` | `2^2` | `2^1` | `2^0` |
| **Value (Weight)** | `-128` | `64` | `32` | `16` | `8` | `4` | `2` | `1` |

---

### How to Represent a Negative Number?

To obtain the Two's Complement representation of a negative number:

1. Write the positive number in binary using the required number of bits.
2. Invert all bits (change `0` to `1` and `1` to `0`).
3. Add `1` to the result.

#### Example: Representing -5 Using 8 Bits

**Step 1:** Write positive `5` in binary.

```text
00000101
```

**Step 2:** Invert all bits.

```text
11111010
```

**Step 3:** Add `1`.

```text
  11111010
+        1
----------
  11111011
```

Therefore:

```text
-5 = 11111011
```

---

### Example, adding `5` and `-5`

```text
Carry:   11111111  <-- Carried 1s from right to left
         --------
           00000101  (5)
         + 11111011  (-5)
         ----------
         1 00000000
         ▲
         └── Extra carry bit (9th bit)
```

The addition produces an extra carry bit (the 9th bit).

Let's understand how the addition works, starting from the rightmost bit:

1. **Bit 0:** `1 + 1 = 10` in binary → write `0`, carry `1`.
2. **Bit 1:** `0 + 1 + 1 (carry) = 10` → write `0`, carry `1`.
3. **Bit 2:** `1 + 0 + 1 (carry) = 10` → write `0`, carry `1`.
4. **Bits 3 to 7:** Each column produces `0 + 1 + 1 (carry) = 10` → write `0`, carry `1`.
5. **Final Carry:** After adding the leftmost bits (Bit 7), a final carry bit (`1`) is produced outside the 8-bit range.

As you can see, using **Two's Complement** allows computers to perform addition and subtraction using the same binary addition circuitry, simplifying arithmetic operations for both positive and negative numbers.

#### Discarding the Extra Carry Bit

Because we are working with an **8-bit** integer, we keep only the rightmost **8 bits** and discard the extra carry bit:

```text
00000000  (0)
```

Therefore:

```text
5 + (-5) = 0
```

> **Important:** Discarding the final carry bit is part of fixed-width binary arithmetic. It is not the same as signed integer overflow, which occurs when the mathematical result falls outside the signed range.


## 3. Integer Overflow

**Integer Overflow** occurs when an arithmetic operation produces a result outside the range that can be represented by the available number of bits.

Each integer type has a fixed range. If a calculation exceeds that range, the result cannot be represented normally using that type.

---

### 3.1 Example: Unsigned Integer Overflow

For an 8-bit unsigned integer:
* **Minimum value:** `0`
* **Maximum value:** `255`

What happens when we add `1` to `255`?

```text
  11111111  (255)
+ 00000001  (1)
----------
1 00000000  (256)
```

An 8-bit integer can only store 8 bits. The extra carry bit is discarded in fixed-width unsigned arithmetic, leaving:

```text
00000000  (0)
```

The value wraps around to `0`.

---

### 3.2 Example: Signed Integer Overflow

For an 8-bit signed integer:
* **Minimum value:** `-128`
* **Maximum value:** `127`

Adding `1` to `127` produces a value outside the signed range:

```text
  01111111  (127)
+ 00000001  (1)
----------
  10000000  (-128)
```

The binary result represents `-128` in 8-bit Two's Complement, not `128`.

---

### 3.3 Integer Overflow in C#

C# behavior depends on whether arithmetic is performed in a `checked` or `unchecked` context:
* **Unchecked:** Integer overflow generally wraps around for fixed-width integral types.
* **Checked:** An overflow causes an `OverflowException` for the relevant integral operation.

#### Example

```csharp
byte number = 255;

unchecked
{
    number++;
}

Console.WriteLine(number); // 0
```

Using `checked` arithmetic:

```csharp
byte number = 255;

checked
{
    number++;
}

// Throws OverflowException
```


| Type | Signed? | Range | `unchecked` (`MaxValue + 1`) |
| --- | --- | --- | --- |
| `byte` | No (`unsigned`) | `0` to `255` | `0` |
| `sbyte` | Yes (`signed`) | `-128` to `127` | `-128` |
| `int` | Yes (`signed`) | `-2,147,483,648` to `2,147,483,647` | `-2,147,483,648` |
| `uint` | No (`unsigned`) | `0` to `4,294,967,295` | `0` |

> **Important:** Overflow behavior depends on the programming language, data type (`byte` vs. `sbyte`, `int` vs. `uint`), and `checked` or `unchecked` context. Do not assume every language or type behaves the same way.



## 4. Floating-Point Representation

Integers represent whole numbers, but many real-world calculations require fractional values. Examples include:
* `3.14`
* `0.5`
* `-12.75`
* `0.00001`

Computers commonly use the **IEEE 754** standard to represent floating-point numbers.

Unlike integers, floating-point numbers use a representation similar to scientific notation. A floating-point number is represented using three components:
* **Sign:** Indicates whether the number is positive or negative.
* **Exponent:** Determines the scale of the number.
* **Significand (Fraction):** Represents the significant digits of the number.



---


### 4.2 IEEE 754 Floating-Point Types

Two commonly used IEEE 754 formats are:

| Type | Size | Precision |
| :--- | :--- | :--- |
| `float` | 32 bits | Approximately 7 decimal digits |
| `double` | 64 bits | Approximately 15–17 decimal digits |

In C#:
* `float` is a 32-bit floating-point type.
* `double` is a 64-bit floating-point type.  

#### **EEE 754_Examples**  
[IEEE_754 Examples](./IEEE_754_Examples.md)


## 5. Floating-Point Precision

Floating-point types cannot represent every decimal number exactly.

This happens because some decimal fractions have repeating or non-terminating representations in binary. For example, the decimal number `0.1` cannot be represented exactly using binary floating-point. As a result, the stored value is an approximation.

### Example: Floating-Point Precision in C#

```csharp
double result = 0.1 + 0.2;

Console.WriteLine(result);
// May display: 0.30000000000000004
```

The result may differ slightly from the expected decimal value because of floating-point precision limitations.


---

### Float vs. Double vs. Decimal in C#

C# provides different numeric types for different requirements:

| Type | Size | Purpose |
| :--- | :--- | :--- |
| `float` | 32 bits | Floating-point values with lower precision |
| `double` | 64 bits | Floating-point values with higher precision |
| `decimal` | 128 bits | High-precision decimal arithmetic |

#### When Should We Use Each?

* **`float`:** When memory usage matters and lower precision is acceptable.
* **`double`:** For general scientific and mathematical calculations.
* **`decimal`:** For financial calculations that require decimal arithmetic.

> **Important:** The `decimal` type is not an IEEE 754 binary floating-point type. It uses a decimal-based representation and can represent many decimal fractions, such as `0.1`, exactly.



## 6. Character Representation

Computers also need to represent characters, such as letters, numbers, and symbols.

Since computers only store binary data, characters must be represented using numerical values that can be encoded into bytes.

This is done using **Character Encoding**.

---


### 6.1 ASCII

**ASCII (American Standard Code for Information Interchange)**

ASCII is an early character encoding standard used to represent English letters, numbers, punctuation marks, and control characters in computers.

#### Important Points

1. ASCII uses **7 bits** to represent each character.
2. It supports **128 characters** (from 0 to 127).
3. It includes:
   - Uppercase letters (A–Z).
   - Lowercase letters (a–z).
   - Digits (0–9).
   - Punctuation marks.
   - Control characters.

#### Examples

| Character | Decimal | Binary (8 bits) |
|---|---:|---|
| A | 65 | 01000001 |
| B | 66 | 01000010 |
| a | 97 | 01100001 |
| 0 | 48 | 00110000 |

**Limitation:** Standard ASCII does not support Arabic or most other non-English characters.

#### Why does ASCII use 7 bits but the examples show 8 bits?

- ASCII originally uses **7 bits**.
- 7 bits can represent 128 different characters because 2^7 = 128.
- The examples are written using **8 bits** by adding an extra zero on the left (Leading Zero).
- This zero does not change the character's value.

**Example:**

- 7 bits: `1000001`
- 8 bits: `01000001`

Both represent the letter A.


#### Summary

- 7 bits = Original ASCII.
- 8 bits = Common display format with an extra leading zero.
- 128 characters = Number of characters supported by original ASCII.
- ASCII uses 7 bits to represent 128 characters, but it is often stored or displayed using 8 bits by adding a leading zero.

---

### 6.2 Unicode

**Unicode** is a universal character standard that assigns a unique code point to characters across different writing systems, including English, Arabic, Chinese, and many others.

A Unicode code point is written using the format `U+` followed by a hexadecimal value.

**Examples:**

| Character | Unicode Code Point |
| :---: | :--- |
| `A` | U+0041 |
| `€` | U+20AC |
| `ش` | U+0634 |
| `😊` | U+1F60A |

Unlike ASCII, Unicode supports a much larger range of characters.

> **Important:** Unicode defines character code points, but it does not specify a single way to store them as bytes. Encoding formats such as UTF-8 and UTF-16 are used for that purpose.

---

#### **Unicode Encoding Formats**

**1. UTF-8**  

**UTF-8 (Unicode Transformation Format - 8-bit)** is a variable-length encoding that represents Unicode characters using 1 to 4 bytes.

- English ASCII characters use 1 byte.
- Many other characters use 2 or 3 bytes.
- Some characters, such as many emoji, require 4 bytes.
- UTF-8 is fully backward-compatible with ASCII, meaning that all 128 ASCII characters are represented using the same values in UTF-8.

UTF-8 is widely used on the web and in modern applications.

---

#### **2. UTF-16**

**UTF-16** is a variable-length encoding that represents Unicode code points using either 2 or 4 bytes.

- Most commonly used characters require 2 bytes.
- Characters outside the Basic Multilingual Plane (BMP), such as many emoji, require 4 bytes.

UTF-16 is used internally by several platforms and programming environments, including .NET strings.

---

### 6.3 ASCII vs. Unicode vs. UTF-8 vs. UTF-16

| Standard | Purpose | Representation |
| :--- | :--- | :--- |
| ASCII | Character encoding standard | 7 bits |
| Unicode | Character set and code point standard | Not a byte encoding itself |
| UTF-8 | Unicode encoding format | 1–4 bytes |
| UTF-16 | Unicode encoding format | 2 or 4 bytes |

## 7. Character Encoding in .NET

In C#, strings are represented using UTF-16 code units.

The `string` type stores text as a sequence of UTF-16 code units, while the `char` type represents a single 16-bit code unit.

### Example: String Length

```csharp
string text = "Hello";

Console.WriteLine(text.Length); // 5
```

For this example, each English character occupies one UTF-16 code unit.

However, `string.Length` counts UTF-16 code units, not necessarily the number of user-perceived characters.

For example:

```csharp
string text = "😊";

Console.WriteLine(text.Length); // 2
```

The emoji 😊 is represented using **two 16-bit code units** in UTF-16, **so its string length is 2**.


---

### 7.1 Encoding and Decoding in .NET

**Encoding** converts text into bytes, while **decoding** converts bytes back into text.

.NET provides the `System.Text.Encoding` class for working with different encodings.

**Example:**

```csharp
using System.Text;

string text = "Hello";

// Convert text into UTF-8 bytes
byte[] bytes = Encoding.UTF8.GetBytes(text);

// Convert bytes back into text
string decodedText = Encoding.UTF8.GetString(bytes);
```

---

### 7.2 Character Length vs. Byte Length

The number of characters in a string is not necessarily equal to the number of bytes required to encode it.


#### Example: String Length vs. UTF-8 Byte Length in C#

```csharp
using System.Text;

string text = "Aش";

Console.WriteLine(text.Length); // 2

byte[] bytes = Encoding.UTF8.GetBytes(text);

Console.WriteLine(bytes.Length); // 3
```
---

**Explanation**  

The string contains two characters: `A` and `ش`.

**1. Why does `text.Length` return 2?**

C# strings use UTF-16 encoding.

- `A` requires 1 UTF-16 code unit (16 bits).
- The character `ش` requires 1 UTF-16 code unit (16 bits).

Therefore, the string contains **2 UTF-16 code units**.

```csharp
text.Length = 2
```

**2. Why does `bytes.Length` return 3?**

The `Encoding.UTF8.GetBytes()` method converts the string into UTF-8 bytes.

- `A` requires **1 byte (8 bits)** in UTF-8.
- The character `ش` requires **2 bytes (16 bits)** in UTF-8.

Therefore, the total size is:

**1 + 2 = 3 bytes**

```csharp
bytes.Length = 3
```

**Important Comparison**  

| Expression | Result | What does it count? |
|---|---:|---|
| `text.Length` | 2 | UTF-16 code units |
| `bytes.Length` | 3 | UTF-8 bytes |

---

**Conclusion**  

The string contains **two UTF-16 code units**, but its **UTF-8 representation** requires **three bytes** because the character `A` uses 1 byte and the Arabic character `ش` uses 2 bytes.

---

**Summary**  

- `string.Length` counts UTF-16 code units.
- `Encoding.UTF8.GetBytes(text).Length` counts UTF-8 bytes.
- The number of characters, code units, and bytes can be different.


## Key Takeaways

- The same binary pattern can represent different values depending on its interpretation.
- **Unsigned integers** represent non-negative numbers only.
- **Signed integers** commonly use **Two's Complement** to represent negative and positive numbers.
- The number of bits determines the range of representable integer values.
- Two's Complement  allows computers to perform addition and subtraction using the same binary addition circuitry, simplifying arithmetic operations for both positive and negative numbers.
- **Integer overflow** occurs when a result exceeds the available numeric range.
- **Floating-point types** represent fractional values but may introduce precision errors.
- **`float` and `double`** use IEEE 754 binary floating-point representation.
- **`decimal`** uses a decimal-based representation and is suitable for financial calculations.
- **ASCII** supports a limited set of characters, mainly English.
- **Unicode** assigns unique code points to characters across writing systems.
- **UTF-8 and UTF-16** encode Unicode code points into bytes.
- UTF-8 uses 1–4 bytes per code point, while UTF-16 uses 2 or 4 bytes.
- .NET strings use UTF-16 code units.
- `string.Length` counts UTF-16 code units, not necessarily user-perceived characters.
