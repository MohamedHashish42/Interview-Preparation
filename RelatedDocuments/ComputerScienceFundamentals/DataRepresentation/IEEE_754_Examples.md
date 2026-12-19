
# IEEE 754 Examples

## Representing `12.5` in 32-Bit IEEE 754

First, convert the integer and fractional parts separately.

- **Integer part**: $12_{10}=1100_2$  
- **Fractional part**: $0.5_{10}=0.1_2$  
   We can also obtain the binary fraction using repeated multiplication by 2:
   ```text
   0.5 × 2 = 1.0  → Integer part: 1
   ```
   Reading the integer parts from top to bottom gives 0.1 in binary.


Combine the integer and fractional parts, including the sign:


```text
12.5₁₀ = 1100.1₂
```

In binary scientific notation:

```text
1.1001 x 2^3
```

Now, we can identify the three parts:

- **Sign**: 0 because the number is positive.
- **Exponent**: 3 because the binary point was moved three positions to the left.
- **Significand**: 1.1001 because it contains the significant binary digits of the number.




## Representing `-6.25` in 32-Bit IEEE 754

First, convert the integer and fractional parts separately.

- **Integer part**: $6_{10}=110_2$
- **Fractional part**: $0.25_{10}=0.01_2$
   We can also obtain the binary fraction using repeated multiplication by 2:
   ```text
     0.25 × 2 = 0.5  → Integer part: 0
     0.5  × 2 = 1.0  → Integer part: 1
   ```
   Reading the integer parts from top to bottom gives 0.01 in binary.

Combine the integer and fractional parts, including the sign:

```text
-6.25₁₀ = -110.01₂
```

In binary scientific notation:
```text
-1.1001 × 2²
```
Now, we can identify the three parts:

- **Sign**: 1 because the number is negative.
- **Exponent**: 2 because the binary point was moved two positions to the left.
- **Significand**: 1.1001 because it contains the significant binary digits of the number.



## **Actual 32-bit IEEE 754**

### Calculating the Exponent Bias and Stored Exponent
In IEEE 754 single-precision (32-bit), the exponent is stored using 8 bits. However, the actual exponent is not stored directly. Instead, a fixed value called the Exponent Bias is added to it.
**1. Calculate the Exponent Bias:**

Since the exponent uses 8 bits:

```
Bias = 2^(8-1) - 1
     = 2^7 - 1
     = 127
```

The exponent bias is the same for both numbers because both use IEEE 754 single precision.

**2. Calculate the Stored Exponent:**

For `12.5`, our normalized binary representation is:

```
1.1001 × 2^3
```

The actual exponent is +3. Add the bias to obtain the stored exponent:

```
Stored Exponent = Actual Exponent + Bias
                = 3 + 127
                = 130
```

Convert 130 to binary:

```
130₁₀ = 10000010₂
```

For `-6.25`, our normalized binary representation is:

```
-1.1001 × 2^2
```

The actual exponent is +2. Add the bias to obtain the stored exponent:

```
Stored Exponent = Actual Exponent + Bias
                = 2 + 127
                = 129
```

Convert 129 to binary:

```
129₁₀ = 10000001₂
```


**Note:** The exponent bias allows IEEE 754 to store both positive and negative exponents as unsigned binary values.
| Actual Exponent | Stored Exponent |
| --------------- | --------------- |
| -2              | 125             |
| -1              | 126             |
| 0               | 127             |
| +1              | 128             |
| +2              | 129             |
| +3              | 130             |



## **The actual 32-bit IEEE 754 representation**



| Component                       | Number of Bits | 12.5                               | -6.25                              |
| ------------------------------- | -------------- | ---------------------------------- | ---------------------------------- |
| Sign                            | 1              | `0`                                | `1`                                |
| Exponent                        | 8              | `10000010`                         | `10000001`                         |
| Fraction                        | 23             | `10010000000000000000000`          | `10010000000000000000000`          |
| **Final 32-bit Representation** | **32**         | `0 10000010 10010000000000000000000` | `1 10000001 10010000000000000000000` |
| **Final 32-bit Representation Without Space** | **32**         | `01000001010010000000000000000000` | `11000000110010000000000000000000` |





### **Summary**


| Field                   | 12.5                               | -6.25                              |
| ----------------------- | ---------------------------------- | ---------------------------------- |
| Original decimal number | 12.5                               | -6.25                              |
| Normalized binary       | $1.1001\times2^3$                  | $-1.1001\times2^2$                 |
| Sign bit                | `0`                                | `1`                                |
| True exponent           | +3                                 | +2                                 |
| Exponent bias           | 127                                | 127                                |
| Stored exponent         | 130 = `10000010`                   | 129 = `10000001`                   |
| Fraction                | `10010000000000000000000`          | `10010000000000000000000`          |
| Final binary            | `01000001010010000000000000000000` | `11000000110010000000000000000000` |
| Final hexadecimal       | `0x41480000`                       | `0xC0C80000`                       |

