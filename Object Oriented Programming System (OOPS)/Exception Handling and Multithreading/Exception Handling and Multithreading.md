---
title: Exception Handling and Multithreading
parent: Object Oriented Programming System (OOPS)
nav_order: 9
---

# Exception Handling and Multithreading

## Motivation

Programs encounter both abnormal conditions and independent activities that must make progress concurrently. Exception handling separates error reporting and recovery from ordinary control flow; multithreading allows work to overlap, but introduces coordination and shared-state hazards. These two topics are studied together because robust concurrent programs must handle both failures and timing.

## Part A — Exception Handling

### 1. Meaning and Need

An **exception** is an object or value representing an abnormal condition that interrupts the ordinary sequence of statements. Exception handling separates detection of a failure from code that can respond to it. It is useful when a function cannot complete its promised operation, such as when input is invalid, a file cannot be opened, or a required resource is unavailable.

An exception should not be used for routine branching. Programs should catch an exception only when they can recover, translate it into useful context, clean up, or deliberately handle it; otherwise allow it to propagate to a suitable boundary.

### 2. Basic Mechanism

A `try` block encloses potentially failing operations. A `throw` raises an exception. A matching `catch` handler receives it. If no handler in the current function matches, the exception propagates up the call stack. In C++, stack unwinding destroys automatic objects in exited scopes, making RAII a core cleanup mechanism.

### 3. C++ Example

```cpp
#include <iostream>
#include <stdexcept>

int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw std::invalid_argument("denominator must not be zero");
    }
    return numerator / denominator;
}

int main() {
    try {
        std::cout << divide(8, 0) << '\n';
    } catch (const std::invalid_argument& error) {
        std::cerr << "Invalid input: " << error.what() << '\n';
    } catch (const std::exception& error) {
        std::cerr << "Standard exception: " << error.what() << '\n';
    } catch (...) {
        std::cerr << "Unknown exception\n";
    }
}
```

Catch specific derived types before broader base types. Standard exceptions should usually be caught by `const` reference to avoid copying and slicing. `catch (...)` matches any thrown type but provides no typed details. A bare `throw;` inside a handler rethrows the currently handled exception; `throw error;` may copy/slice it.

Common standard exception categories include `std::logic_error` (e.g., `std::invalid_argument`, `std::out_of_range`) and `std::runtime_error`. Throw exceptions by value and catch polymorphic standard exception objects by reference.

### 4. Exception Safety and Cleanup in C++

- **No-throw guarantee:** operation does not let an exception escape.
- **Strong guarantee:** on failure, observable program state remains unchanged (operation is atomic from caller's perspective).
- **Basic guarantee:** invariants remain valid and resources are not leaked, though state may have changed.
- **No guarantee:** object invariants or resources may be compromised; avoid this.

RAII ties resource acquisition to object construction and release to destruction. Since destructors run during stack unwinding, destructors should not allow exceptions to escape; a second exception during unwinding can terminate the program. Prefer standard containers, smart pointers, and lock guards over manual cleanup paths.

### 5. Java Exception Model

Java exceptions derive from `Throwable`. The major branches are `Error` (serious runtime/environment failures, generally not caught for ordinary recovery) and `Exception`. **Checked exceptions** (excluding `RuntimeException` subclasses) must be caught or declared with `throws`; **unchecked exceptions** include `RuntimeException` and its subclasses.

```java
static int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw new IllegalArgumentException("denominator must not be zero");
    }
    return numerator / denominator;
}

try {
    System.out.println(divide(8, 0));
} catch (IllegalArgumentException error) {
    System.err.println(error.getMessage());
} finally {
    System.out.println("finalization path");
}
```

`throw` raises one exception object. `throws` declares checked exceptions a caller must handle or propagate. A `finally` block normally runs on leaving `try`/`catch`, but cannot be guaranteed if the virtual machine terminates abruptly. Avoid returning from `finally`, as it can suppress an earlier return or exception.

### 6. Resource Management

Java try-with-resources closes objects implementing `AutoCloseable`, including when an exception occurs:

```java
try (var reader = java.nio.file.Files.newBufferedReader(path)) {
    String line = reader.readLine();
    System.out.println(line);
} catch (java.io.IOException error) {
    System.err.println(error.getMessage());
}
```

This is the Java counterpart in purpose (not mechanism) to C++ RAII. Garbage collection reclaims memory but does not promptly close files or sockets.

### 7. Good Exception Practices

Choose meaningful types and messages; preserve the original cause when wrapping an exception; do not silently swallow failures; do not catch a broad type merely to print and continue in an invalid state. Validate recoverable input at boundaries. Document exceptions that callers need to handle.

## Part B — Multithreading

### 8. Process and Thread

A **process** is a running program with its own execution environment and resources. A **thread** is an execution path within a process. Threads in one process share heap state and resources, while each thread has its own call stack and execution state. Threads can improve responsiveness or use multiple cores, but shared mutable data requires coordination.

### 9. Concurrency Hazards

- **Race condition:** result depends on timing/interleaving of operations.
- **Data race (C++):** conflicting unsynchronized accesses, at least one a write, cause undefined behavior.
- **Visibility/ordering error:** one thread's update is not safely observed by another.
- **Deadlock:** threads wait in a cycle for locks/resources.
- **Starvation:** a thread repeatedly fails to obtain progress/resources.
- **Livelock:** threads remain active but repeatedly prevent one another from progressing.

A correct design protects invariants, not merely individual variables. Keep critical sections small and acquire multiple locks in a consistent order.

### 10. Java Thread Creation and Lifecycle

A `Runnable` represents work; a `Thread` can execute it. Calling `start()` requests a new thread of execution and eventually invokes `run()` there. Calling `run()` directly is just a normal method call on the current thread. `join()` waits for a thread to finish.

```java
class Worker implements Runnable {
    @Override
    public void run() {
        System.out.println("work on another thread");
    }
}

Thread worker = new Thread(new Worker());
worker.start();
worker.join();
```

The Java thread state enum includes NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, and TERMINATED. State transitions depend on runtime scheduling and synchronization; do not assume timing. Thread priority is not a correctness guarantee.

### 11. Java Synchronization

`synchronized` establishes mutual exclusion for a monitor and the relevant happens-before visibility ordering. Synchronize on a consistent lock whenever accessing shared mutable state.

```java
class Counter {
    private int value;

    synchronized void increment() {
        value++;
    }

    synchronized int get() {
        return value;
    }
}
```

`wait`, `notify`, and `notifyAll` operate on an object's monitor and must be called while owning it. A waiting thread should recheck its condition in a loop because it may wake without the condition being true. Prefer higher-level tools such as executors, `BlockingQueue`, locks, and atomic classes for many real tasks.

### 12. C++ Standard Threads

```cpp
#include <iostream>
#include <mutex>
#include <thread>

std::mutex counterMutex;
int counter = 0;

void increment() {
    std::lock_guard<std::mutex> lock(counterMutex);
    ++counter;
}

int main() {
    std::thread first(increment);
    std::thread second(increment);

    first.join();
    second.join();

    std::cout << counter << '\n';
}
```

A joinable `std::thread` must be joined or detached before its destructor runs; otherwise the program terminates. Joining is normally the safer ownership model. `std::lock_guard` releases its mutex automatically. C++ also provides `std::condition_variable`, atomics, and (from C++20) `std::jthread` and stop tokens. Use the standard version required by the course toolchain.

### 13. Thread-Safe Design Principles

Prefer immutable data or message passing where possible. Clearly define who owns each thread and shared resource. Join workers before dependent objects are destroyed. Do not detach threads that access short-lived local objects. Avoid holding locks during blocking I/O or callbacks. Use sanitizers/testing to find concurrency defects, while remembering that one passing run does not prove race freedom.
