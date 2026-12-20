# Operating System Fundamentals

## 1. What Is an Operating System (OS)?

An Operating System (OS) is system software that manages computer hardware and software resources and provides services that applications need to run.

It acts as an intermediary between applications and the hardware.


**Examples:** Windows, Linux, macOS, Android, iOS

**Main Responsibilities:**
- **Process and Thread Management:** Creates, schedules, and terminates processes and threads.
- **Memory Management:** Allocates and manages memory used by applications.
- **File System Management:** Organizes and manages files and directories.
- **Device Management:** Manages hardware devices through device drivers.
- **Security and Access Control:** Controls access to system resources.
- **Resource Allocation:** Distributes CPU time, memory, and other resources among applications.

## 2. What Is the Difference Between a Process and a Thread?

| Process | Thread |
|---|---|
| An instance of a running program. | A unit of execution within a process. |
| Has its own virtual address space. | Shares the process's address space with other threads. |
| Owns resources such as virtual memory and handles. | Has its own stack, registers, and execution state, while sharing the process's address space and other resources. |
| Typically has higher creation and switching overhead. | Typically has lower creation and switching overhead. |
| Isolated from other processes by the OS. | Can access shared data within the same process. |
| Example: Opening two separate browser windows as separate processes. | Example: Background autosave and UI rendering threads inside one editor.|

**Relationship between processes and threads:**

```mermaid
flowchart TB
    P1["Process A"]
    P2["Process B"]

    P1 --> T1["Thread 1"]
    P1 --> T2["Thread 2"]
    P1 --> T3["Thread 3"]

    P2 --> T4["Thread 1"]
    P2 --> T5["Thread 2"]

    style P1 fill:#2563eb,color:#fff
    style P2 fill:#2563eb,color:#fff
    style T1 fill:#0f766e,color:#fff
    style T2 fill:#0f766e,color:#fff
    style T3 fill:#0f766e,color:#fff
    style T4 fill:#0f766e,color:#fff
    style T5 fill:#0f766e,color:#fff
```

**Important:** Threads sharing memory makes communication easier, but it also introduces synchronization problems when multiple threads access shared data.

## 3. What Is Multitasking?

Multitasking is the operating system's ability to manage multiple processes and threads so they can make progress seemingly at the same time.

On a CPU with fewer cores than runnable threads, the operating system rapidly switches between threads, giving each CPU time.

On multicore CPUs, multiple threads can also execute in parallel on different cores.

**Example:**

You can listen to music, browse the internet, and download a file at the same time.

The operating system manages CPU time and other resources to allow these activities to progress together.

## 4. What Is CPU Scheduling?

CPU scheduling is the process by which the operating system decides which runnable thread gets CPU time on a CPU core.

The OS scheduler considers factors such as:
- Thread priority.
- Whether a thread is ready to run.
- CPU availability.
- Scheduling policies and fairness.

A thread can be in different execution states:

| State | Meaning |
|---|---|
| Running | Currently executing on a CPU core. |
| Ready | Able to run but waiting for CPU time. |
| Waiting / Blocked | Waiting for an event or resource, such as I/O completion. |
| Terminated | Finished execution. |

These are simplified states, actual thread state models vary between operating systems.

## 5. What Is Context Switching?

A context switch occurs when the operating system stops executing one thread and switches the CPU to another.

The OS saves the current thread's execution state and restores the state of the next scheduled thread.


**Example:**

When a thread waits for a disk operation, the OS may switch the CPU to another runnable thread instead of leaving the CPU idle.

Context switching has overhead because saving and restoring execution state takes time.


## 6. What Is Concurrency vs. Parallelism?

**Concurrency** means multiple tasks make progress during overlapping periods. They may take turns executing on a single CPU core.

**Parallelism** means multiple tasks execute at the same time, typically on different CPU cores.

| Concurrency | Parallelism |
|---|---|
| Tasks make progress over overlapping periods. | Tasks execute simultaneously. |
| Can happen on a single CPU core. | Requires multiple execution resources, such as CPU cores. |
| Focuses on managing multiple tasks. | Focuses on executing multiple tasks at the same time. |



**Example:**
- Concurrency: A single-core CPU switches between two tasks.
- Parallelism: Two CPU cores execute two tasks simultaneously.

**Visual Example:**

```mermaid
flowchart TB
    subgraph C["Concurrency - One CPU Core"]
        direction TB
        C1["Task A"]
        C2["Task B"]
        C3["Task A"]
        C4["Task B"]
        C1 --> C2 --> C3 --> C4
    end

    subgraph P["Parallelism - Two CPU Cores"]
        direction TB
        P1["CPU Core 1: Task A"]
        P2["CPU Core 2: Task B"]
    end
    
```


## 7. What Is Thread Synchronization?

Thread synchronization is the coordination of multiple threads to control access to shared resources and prevent race conditions.

It ensures that shared resources are accessed safely when multiple threads execute concurrently.


## 8. What Is a Race Condition?

A race condition occurs when the result of a program depends on the timing or order of concurrent operations.

It commonly happens when multiple threads access shared data and at least one modifies it without proper synchronization.

**Example:**

Two threads execute `counter++` at the same time.

Although it looks like one operation, incrementing a variable involves:
1. Reading its current value.
2. Increasing the value.
3. Writing the result back.

Both threads may read the same initial value and overwrite each other's updates, producing an incorrect result.

For example, if `counter` starts at 0, both threads might read 0 and write 1. The final result becomes 1 instead of 2.
```mermaid
sequenceDiagram
    autonumber
    participant T1 as Thread 1
    participant Mem as Shared counter
    participant T2 as Thread 2

    T1->>Mem: Read value (gets 0)
    T2->>Mem: Read value (gets 0)
    Note over T1,T2: Both threads read 0 before either writes
    T1->>Mem: Write incremented value (1)
    T2->>Mem: Write incremented value (1)
    Note over Mem: Final result is 1 instead of 2
```

**C# Example:**

```csharp
int counter = 0;

// Creates a synchronization barrier that makes both threads wait
// until they reach the same point before continuing execution.
using var barrier = new Barrier(2);

void Increment()
{
    int current = counter;

    // Ensure both threads read the value before either writes.
    barrier.SignalAndWait();

    counter = current + 1;
}

Parallel.Invoke(Increment, Increment);

Console.WriteLine(counter); // 1 instead of 2
```

**Explanation:**

1. Both threads read `counter`, which is initially 0.
2. The barrier ensures both threads finish reading before continuing.
3. Both threads calculate `0 + 1`.
4. Both write 1 to the shared variable.

The final result is 1 instead of 2.

**How to Prevent It?**

Use synchronization mechanisms to protect shared data.

For example, `lock` ensures that only one thread at a time can execute a protected code block using the same lock object.

```csharp
int counter = 0;
object lockObject = new object();

Parallel.For(0, 2, _ =>
{
    lock (lockObject)
    {
        counter++;
    }
});

Console.WriteLine(counter); // 2
```


**Important:** A race condition is not limited to incrementing counters. It can occur whenever concurrent operations access and modify shared state without proper synchronization





## 9. What Is a Deadlock?

A deadlock occurs when two or more threads cannot make progress because each is waiting for a resource held by another.

**Example:**

- Thread A holds Lock 1 and waits for Lock 2.
- Thread B holds Lock 2 and waits for Lock 1.
- Neither thread can continue.

**Visual Example:**

```mermaid
flowchart LR
    TA["Thread A"] -->|holds| L1["Lock 1"]
    TA -->|waits for| L2["Lock 2"]
    TB["Thread B"] -->|holds| L2
    TB -->|waits for| L1

```

**C# Example:**  

In C#, the `lock` statement:

- Acquires the lock before executing the code block.
- Prevents other threads from entering a `lock` block protected by the same lock object.
- Releases the lock automatically when execution leaves the block, even if an exception occurs.


```csharp
object lockA = new();
object lockB = new();

using var barrier = new Barrier(2);

Thread threadA = new(() =>
{
    lock (lockA)
    {
        barrier.SignalAndWait();

        lock (lockB)
        {
            Console.WriteLine("Thread A completed.");
        }
    }
});

Thread threadB = new(() =>
{
    lock (lockB)
    {
        barrier.SignalAndWait();

        lock (lockA)
        {
            Console.WriteLine("Thread B completed.");
        }
    }
});

threadA.Start();
threadB.Start();

threadA.Join();
threadB.Join();
```

**Explanation:**

1. Thread A acquires `lockA`.
2. Thread B acquires `lockB`.
3. Both threads reach the barrier while holding their respective locks.
4. Thread A tries to acquire `lockB`, which is held by Thread B.
5. Thread B tries to acquire `lockA`, which is held by Thread A.
6. Both threads wait indefinitely.

**Note:** This example intentionally creates a deadlock. Do not run it as a normal application because the threads will remain blocked.

**How to Prevent Deadlocks?**

- Always acquire multiple locks in a consistent order.
- Avoid holding locks longer than necessary.
- Avoid unnecessary nested locks.
- Use timeouts when appropriate with synchronization primitives that support them.

**Example of Consistent Lock Ordering:**

Always acquire `lockA` before `lockB`:

```csharp
lock (lockA)
{
    lock (lockB)
    {
        // Access shared resources.
    }
}
```



## Key Takeaways

- The operating system manages hardware resources and provides services to applications.
- A process is an instance of a running program.
- A thread is a unit of execution within a process.
- Threads in the same process share the process's memory and resources, but each thread has its own stack and execution state.
- CPU scheduling determines which runnable thread gets CPU time.
- Context switching allows the CPU to switch between threads.
- Concurrency and parallelism are related but different concepts.
- Race conditions occur when concurrent operations produce timing-dependent results.
- Synchronization mechanisms help protect shared resources.
- Deadlocks occur when threads cannot make progress because they are waiting for resources held by one another.
