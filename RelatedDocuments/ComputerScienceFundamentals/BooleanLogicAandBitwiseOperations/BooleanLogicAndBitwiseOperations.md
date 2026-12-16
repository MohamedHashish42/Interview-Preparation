# Boolean Logic and Bitwise Operations

## What Is Boolean Logic?

**Boolean Logic** is a system of logic based on two possible values: `true` and `false`.

It is fundamental to programming because applications use logical conditions to make decisions and control execution flow.

Boolean logic uses logical operators to combine or modify conditions.

## Boolean Logical Operators

### 1. AND (`&&`)

Returns `true` only when both conditions are `true`.

| A | B | A AND B |
|---|---|---|
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |

**Example in C#:**

```csharp
bool hasValidUsername = true;
bool hasValidPassword = true;

bool canLogin = hasValidUsername && hasValidPassword;

// Output:  true
```

---

### 2. OR (`||`)

Returns `true` when at least one condition is `true`.

| A | B | A OR B |
|---|---|---|
| true | true | true |
| true | false | true |
| false | true | true |
| false | false | false |

**Example in C#:**

```csharp
bool isAdmin = false;
bool isManager = true;

bool hasAccess = isAdmin || isManager;

// Output:  true
```

---

### 3. NOT (`!`)

Reverses a Boolean value.

| A | NOT A |
|---|---|
| true | false |
| false | true |

**Example in C#:**

```csharp
bool isAccountLocked = true;

if (!isAccountLocked)
{
    Console.WriteLine("Login allowed.");
}
else
{
    Console.WriteLine("Account is locked. Contact support.");
}

// Output: Account is locked. Contact support.

```

---

### 4. XOR (Exclusive OR)

Returns `true` when the two Boolean values are different.

| A | B | A XOR B |
|---|---|---|
| true | true | false |
| true | false | true |
| false | true | true |
| false | false | false |

**Example in C#:**

```csharp
bool a = true;
bool b = false;

bool result = a ^ b;

// true
```


**XOR vs. Not Equal (!=)**

When working with Boolean values, XOR (^) produces the same result as the not-equal operator (!=).

```csharp
bool a = true;
bool b = false;

bool xorResult = a ^ b;
bool notEqualResult = a != b;

// Both results are true
```


So, Why Use XOR (^) If != Does the Same Thing?  

- `!=` is used to compare two values and check whether they are different.
- `^` is the XOR operator. With Boolean operands, it performs logical XOR. With integral operands, it performs bitwise XOR, comparing corresponding bits individually.
- With Boolean values, `^` evaluates both operands, unlike the short-circuit operators `&&` and `||`.


**Important:** Although XOR and != produce the same result for Boolean values, they are different operators with different purposes. 
- Use `!=` for ordinary comparisons. 
- Use `^` when performing XOR or bitwise operations.


## Short-Circuit Evaluation

**Short-Circuit Evaluation** means that the second operand is evaluated only when necessary to determine the final result.

In C#:

- `&&`: If the first operand is `false`, the second operand is not evaluated.
- `||`: If the first operand is `true`, the second operand is not evaluated.

**Example:**

```csharp
string? name = null;

if (name != null && name.Length > 0)
{
    Console.WriteLine(name);
}
```

The second condition is not evaluated when `name` is `null`, preventing a `NullReferenceException`.

**Important:** C# also provides `&` and `|` for Boolean operations. Unlike `&&` and `||`, they evaluate both operands.



## What Are Bitwise Operations?

**Bitwise Operations** are operations performed directly on the individual bits of integer values.

They are commonly used in low-level programming, bit flags, permissions, binary data processing, and performance-sensitive operations.

C# provides several bitwise operators.

## Bitwise Operators

### 1. AND (`&`)

Produces `1` only when both corresponding bits are `1`.

```text
  0101
& 0011
------
  0001
```

**Example in C#:**

```csharp
int a = 5; // 0101
int b = 3; // 0011

int result = a & b;

// 1 
```

---

### 2. OR (`|`)

Produces `1` when at least one corresponding bit is `1`.

```text
  0101
| 0011
------
  0111
```

**Example in C#:**

```csharp
int a = 5;
int b = 3;

int result = a | b;

// 7
```

---

### 3. XOR (`^`)

Produces `1` when the corresponding bits are different.

```text
  0101
^ 0011
------
  0110
```

**Example in C#:**

```csharp
int a = 5;
int b = 3;

int result = a ^ b;

// 6 
```

---

### 4. NOT (`~`)

Inverts every bit: `0` becomes `1`, and `1` becomes `0`.

```text
- 5 in binary is 0101
- Flipping every bit (~5) gives 1010
- In Two's Complement, 1010 represents -6
```


**Example in C#:**

```csharp
int a = 5;
int result = ~a;

// Output: -6
```

### Why is the result `-6`?

Signed integers in C# (like `int`) use **Two's Complement** to represent negative numbers. Because of how Two's Complement works, flipping all the bits of a signed integer `x` always gives `-x - 1`:

$$\sim x = -x - 1$$

Applying this formula to `a = 5`:

$$\sim 5 = -5 - 1 = -6$$



---

### 5. Left Shift (`<<`)

Shifts all bits to the left by a specified number of positions. The empty positions on the right are filled with `0`.

```text
00000101  (5)
<< 1
--------
00001010  (10)
```

**Example in C#:**

```csharp
int result1 = 5 << 1; // 10 (5 * 2)
int result2 = 5 << 2; // 20 (5 * 4)
```

Shifting left by `n` positions multiplies positive values by $2^n$ (because each bit position to the left doubles the place weight): `<< 1` multiplies by `2`, and `<< 2` multiplies by `4`, provided no significant bits are lost and the result fits in the data type.


---

### 6. Right Shift (`>>`)

For non-negative integers, shifting right by `n` positions is equivalent to integer division by $2^n$. Any remainder is discarded.


```text
00001010
>> 1
00000101
```

**Example in C#:**

```csharp
int result1 = 20 >> 1; // 10 (20 / 2)
int result2 = 20 >> 2; // 5  (20 / 4)
int result3 = 5 >> 1;  // 2  (5 / 2, remainder discarded)
```

Shifting right by `n` positions is equivalent to integer division by $2^n$ (because each bit position to the right halves the place weight): `>> 1` divides by `2`, and `>> 2` divides by `4`.

## Bitwise Operations vs. Logical Operations

Although some operators have similar names, they operate differently.

| Logical Operators | Bitwise Operators |
|---|---|
| `&&` (AND) | `&` (AND) |
| `\|\|` (OR) | `\|` (OR) |
| `!` (NOT) | `~` (NOT) |
| `^` (XOR) | `^` (XOR) |

- Logical operators work with Boolean conditions.
- Bitwise operators work with individual bits of integer values.
- Logical `&&` and `||` support short-circuit evaluation.

## Practical Use: Bit Flags

**Bit Flags** allow multiple Boolean options to be stored in a single integer by assigning each option a separate bit.

This is useful when a value needs to represent multiple independent options.

**Example:**

```csharp
[Flags]
enum Permissions
{
    None = 0,
    Read = 1,   // 001
    Write = 2,  // 010
    Delete = 4  // 100
}
```

### Combining Permissions

The bitwise OR (`|`) operator combines multiple permissions.

```csharp
Permissions userPermissions = Permissions.Read | Permissions.Write;
```

### Checking a Permission

The bitwise AND (`&`) operator checks whether a specific permission is enabled.

```csharp
bool canRead = (userPermissions & Permissions.Read) != 0;
```

### Adding a Permission

```csharp
userPermissions |= Permissions.Delete;
```

### Removing a Permission

```csharp
userPermissions &= ~Permissions.Write;
```

**Important:** The `[Flags]` attribute indicates that an enum is intended to represent a combination of bit flags. It does not implement the bitwise operations itself.

You can check full example from [Practical Use: Bit Flags in C#](./PracticalUseBitFlagsinCSharp.md)

## Key Takeaways

- Boolean Logic uses `true` and `false` to evaluate conditions.
- AND, OR, NOT, and XOR are fundamental logical operators.
- Short-circuit evaluation can prevent unnecessary or unsafe condition evaluation.
- Bitwise operations manipulate individual bits of integer values.
- Bitwise operators include `&`, `|`, `^`, `~`, `<<`, and `>>`.
- Bit flags allow multiple independent Boolean options to be represented using a single integer.
- C# supports bit flags through enums and the `[Flags]` attribute.