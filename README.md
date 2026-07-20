# Thread Synchronisation with Semaphores

A Java program that runs two threads (A and B) which depend on each other's results mid-execution, and uses semaphores to keep them perfectly in sync instead of racing each other.

## What it does

Thread A and Thread B each run a sequence of steps, but some steps need a value calculated by the *other* thread before they can continue. For example:
- Thread B's second step needs a result from Thread A's first step
- Thread A's second step needs a result from Thread B's second step
- Thread A's third step needs a result from Thread B's third step

Instead of letting the threads run freely (which would cause race conditions and wrong results), semaphores are used to force each thread to wait at the right point until the other thread has published its result.

This runs for 10,000 iterations to confirm the synchronization holds up consistently and doesn't break under repetition.

## Features
- Two threads running interdependent calculations in lock-step
- Semaphores (`Semaphore(0)`) used to enforce strict execution order instead of relying on timing
- A shared `sem` semaphore to keep both threads aligned at the end of every loop iteration
- Runs 10,000 iterations to stress-test the synchronization logic
- Prints final computed values so results can be checked against expected calculations

## How to run

```bash
javac ThreadSync.java
java ThreadSync
```

It'll print a starting message, run all iterations, then print the final values of A1, B1, B2, A2, B3, and A3.

## Author
Abhiroop Antony
