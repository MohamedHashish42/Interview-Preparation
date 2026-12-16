
# Practical Use: Bit Flags in C#

## 1. What Are Bit Flags?

**Bit Flags** allow us to store multiple Boolean values (`true` or `false`) inside a single integer.

Instead of creating a separate `bool` variable for every permission, we can store all permissions inside one variable using individual bits.

### Example: User Permissions

Imagine that we have a user in our application who can have three permissions:

- `Read`: The user can read data.
- `Write`: The user can modify data.
- `Delete`: The user can delete data.

Normally, we could represent these permissions using three Boolean variables:

```csharp
bool canRead = true;
bool canWrite = true;
bool canDelete = false;
```

But with **Bit Flags**, we can store all three permissions inside a single integer.

To understand how this works, we first need to understand binary numbers.



## 2. Understanding the Binary Representation

Computers represent numbers using binary digits (bits).

A bit can have only two possible values:

- `0` means OFF (disabled).
- `1` means ON (enabled).

With Bit Flags, we assign a separate bit to each permission.

For example:

| Permission | Binary | Decimal |
|---|---|---|
| Read | `001` | 1 |
| Write | `010` | 2 |
| Delete | `100` | 4 |

**Important:** Each permission has its own fixed position (bit).

Think of these bits as three independent switches:

| Bit position | Permission |
|---|---|
| First bit from the right | Read |
| Second bit from the right | Write |
| Third bit from the right | Delete |

This means:

- `001`: Only Read is enabled.
- `010`: Only Write is enabled.
- `100`: Only Delete is enabled.

Now we can combine multiple permissions!



## 3. Defining a Flags Enum

In C#, we can define these permissions using an enum:

```csharp
[Flags]
enum Permissions
{
    None = 0,    // 000
    Read = 1,    // 001
    Write = 2,   // 010
    Delete = 4   // 100
}
```

**Important**  
Notice that we use the values `1`, `2`, and `4`.  
These values are important because each one represents a different bit position.

**What does `[Flags]` do?**

The `[Flags]` attribute indicates that this enum is designed to represent a combination of values.

It does not perform the bitwise operations itself. We still use operators such as `|`, `&`, and `~`.



## 4. Combining Permissions Using Bitwise OR (`|`)

The bitwise OR operator (`|`) allows us to combine multiple permissions.

Let's say a user has:

- Read permission.
- Write permission.

We can combine them like this:

```csharp
Permissions userPermissions = Permissions.Read | Permissions.Write;
```

Let's understand what happens behind the scenes.


```text
  001   Read
| 010   Write
-----
  011   Result
```

### What Does `011` Mean?

This is the most important part to understand.

Remember that each bit represents a specific permission:

| Permission | Bit position | Value in `011` | Status |
|---|---|---|---|
| Read | First bit from the right | 1 | Enabled |
| Write | Second bit from the right | 1 | Enabled |
| Delete | Third bit from the right | 0 | Disabled |

So:

```text
011
```

Means:

- Read is enabled because its bit is `1`.
- Write is enabled because its bit is `1`.
- Delete is disabled because its bit is `0`.

**In other words, we successfully stored two permissions inside one variable!**

The variable `userPermissions` now represents both Read and Write.


## 5. Checking a Permission Using Bitwise AND (`&`)

What if we want to check whether a user has a specific permission?

We use the bitwise AND operator (`&`).

For example:

```csharp
bool canRead = (userPermissions & Permissions.Read) != 0;
```
Let's understand what happens behind the scenes.


```text
  011   userPermissions
& 001   Read
-----
  001   Result
```

The result is `001`, which is not zero.

Therefore:

```csharp
canRead = true;
```

The user has Read permission.

### What If We Check Delete?

Let's check whether the user has Delete permission:

```csharp
bool canDelete = (userPermissions & Permissions.Delete) != 0;
```


Applying AND:

```text
  011   userPermissions
& 100   Delete
-----
  000   Result
```

The result is `000`, which equals zero.

Therefore:

```csharp
canDelete = false;
```

The user does not have Delete permission.

**Remember:**

- A non-zero result means the permission is enabled.
- A zero result means the permission is disabled.



## 6. Adding a Permission Using OR 

What if we want to add another permission without removing the existing ones?

We use the OR assignment operator.

For example, let's add Delete permission:

```csharp
userPermissions |= Permissions.Delete;
```
This is the same as writing:

```csharp
userPermissions = userPermissions | Permissions.Delete;
```

Applying OR:

```text
  011   userPermissions
| 100   Delete
-----
  111   Result
```

Now the result is `111`.

What does that mean?

| Permission | Bit | Status |
|---|---|---|
| Read | 1 | Enabled |
| Write | 1 | Enabled |
| Delete | 1 | Enabled |

Now the user has all three permissions!

**Important:** Adding a permission using `|=` does not remove the existing permissions.


## 7. Removing a Permission Using AND (`&`) and NOT (`~`)

What if we want to remove a permission?

For example, let's remove Write permission.

We use:

```csharp
userPermissions &= ~Permissions.Write;
```

This is the same as writing:

```csharp
userPermissions = userPermissions & ~Permissions.Write;
```

Let's break this down.

### Step 1: Understand the NOT (`~`) Operator

The NOT operator (`~`) flips every bit:

- `1` becomes `0`.
- `0` becomes `1`.

Remember:

```text
Write = 010
```

After applying NOT:

```text
~Write = 101
```

### Step 2: Apply AND (`&`)

Before removing Write, the user has all three permissions:

```text
userPermissions = 111
```

Now we apply AND with `~Write`:

```text
  111   userPermissions
& 101   ~Write
-----
  101   Result
```

The result is `101`.

This means:

| Permission | Bit | Status |
|---|---|---|
| Read | 1 | Enabled |
| Write | 0 | Disabled |
| Delete | 1 | Enabled |

We successfully removed Write without affecting the other permissions!



## 8. Summary: The Four Main Operations

| Operation | Operator | Purpose |
|---|---|---|
| Combine permissions | `\|` | Combine multiple permissions |
| Check a permission | `&` | Check whether a permission is enabled |
| Add a permission | `\|=` | Enable a permission |
| Remove a permission | `&= ~` | Disable a permission |

### Complete Example

```csharp
using System;

[Flags]
enum Permissions
{
    None = 0,
    Read = 1,    // 001
    Write = 2,   // 010
    Delete = 4   // 100
}

class Program
{
    static void Main()
    {
        // Combine Read and Write permissions
        Permissions userPermissions = Permissions.Read | Permissions.Write;

        // Check if the user can read
        bool canRead = (userPermissions & Permissions.Read) != 0;

        // Check if the user can delete
        bool canDelete = (userPermissions & Permissions.Delete) != 0;

        // Add Delete permission
        userPermissions |= Permissions.Delete;

        // Remove Write permission
        userPermissions &= ~Permissions.Write;

        Console.WriteLine(canRead);       // True
        Console.WriteLine(canDelete);     // False

        Console.WriteLine(userPermissions);
        // Read, Delete
    }
}
```



## 9. The Most Important Thing to Remember

Think of Bit Flags as a collection of independent switches stored inside a single integer.

Each bit represents one permission:

```text
Read   = 001
Write  = 010
Delete = 100
```

For example:

```text
011
```

Means:

- Read = ON
- Write = ON
- Delete = OFF

And:

```text
101
```

Means:

- Read = ON
- Write = OFF
- Delete = ON

**The key idea:** Instead of storing each permission in a separate Boolean variable, we use different bit positions to represent multiple Boolean values inside one integer.
