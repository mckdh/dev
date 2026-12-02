---
title: "Java Concurrency Beyond One Big Lock: Four Ways to Keep Code Safe and Fast"
parent: "[[index|Ryan's Dev & Game Lab]]"
---

In [[Concurrency Correctness in Java|my last post]], I looked at lost updates and the simplest way to stop them: put `synchronized` on the whole method. One big lock is easy to read and hard to mess up, so I still try to start there.

The trouble shows up when traffic grows. If every thread waits in line behind one giant padlock, your app slows down. I still get tempted to jump straight to clever lock-free tricks whenever I hear "bottleneck," so I wrote this note as a reminder of what to reach for next and when each option actually helps.

## 1. Read-write locks: when most work is reading

In many apps, threads read data all day and change it only once in a while. If you wrap that code in a plain `synchronized` block, readers still line up one by one, even though reading does not change anything.

Picture a score sheet taped to a gym wall. Ten people can read the scores at the same time without getting in each other's way. Only the person erasing a line and writing a new score needs everyone else to step back for a second.

Java's `ReentrantReadWriteLock` splits one lock into a **read lock** and a **write lock**:

- Many threads can hold the read lock at the same time.
- Only one thread can hold the write lock. It waits for all current readers to finish, and it blocks new readers and writers until the write finishes.

When reads far outnumber writes, threads almost never wait on each other.

**How it stays fast:** Java packs both counts into a single 32-bit integer. The upper 16 bits count active readers, and the lower 16 bits count write holds. One atomic CAS operation checks the state.

**The catch:** This lock does extra tracking work behind the scenes. If writes happen often, or if each read takes only a few nanoseconds, that extra work can make a read-write lock slower than a plain `synchronized` block. Always measure before you switch.

## 2. Fine-grained locking: lock a small piece

A big lock protects everything at once. **Fine-grained locking** protects only the small piece of data a thread actually touches.

Think about booking seats in a movie theater. You do not lock the whole theater when one person buys a ticket. You lock **one seat**. Two people booking different seats never wait on each other. Only two people trying to grab the same seat have to wait.

### Example: a seat booking design

In Java, one common setup uses two `ConcurrentHashMap` objects:

- **seatLocks**: holds one lock object per seat.
- **seatOwners**: tracks who owns each seat.

Here is the flow:

1. Look up the lock for that seat. If none exists yet, create one with `computeIfAbsent` so two threads cannot create two different locks for the same seat.
2. Lock only that seat.
3. Check `seatOwners`. If nobody owns the seat, assign it to the caller.

Other threads booking other seats keep moving without waiting.

### The downsides I have to watch out for

**The lock map keeps growing.** Every new seat adds a new lock object to `seatLocks`. Cleaning up old locks is tricky because you cannot safely delete a lock while another thread is waiting on it. Teams usually handle this with reference counting or by sharing a fixed pool of locks through hashing (often called **lock striping**).

**Deadlocks come back fast.** Suppose Person A wants to swap from seat 7A to 12B, while Person B wants to swap from 12B to 7A. Thread A locks 7A and waits for 12B. Thread B locks 12B and waits for 7A. Both threads freeze forever.

To stop that circle from forming, **always acquire locks in the same order**. For example, always lock the lower seat ID first. Then both threads ask for 7A first. One thread wins, and the other waits without holding anything. As a backup, `tryLock` with a timeout lets a stuck thread back out instead of hanging forever (just like I noted in [[Concurrency in Java|my first post]]).

## 3. Atomic variables and the CAS loop

For a simple counter or status flag, classes like `AtomicInteger` can skip locks altogether. They rely on **compare-and-swap (CAS)**, which works like checking a sign-up sheet before you write: you only write your new value if nobody else changed the line since you last looked.

If another thread changed the value first, `compareAndSet` returns `false`. You can either stop or run a **CAS loop**:

1. Read the current value.
2. Compute the new value from it.
3. Call `compareAndSet(old, new)`.
4. If it returns `true`, you are done. If it returns `false`, grab the fresh value and go back to step 1.

No thread holds a lock, and no thread goes to sleep waiting in line. The cost is wasted retries when dozens of threads hammer the same variable at once. For very busy counters, `LongAdder` spreads updates across multiple cells and is often faster.

### Where CAS runs out of steam

- **CAS updates one variable at a time.** You cannot atomically change two separate fields with two separate CAS calls, because another thread can read them half-updated. To work around this, pack related fields into one immutable object and swap the whole object with `AtomicReference`, or use a lock when multiple fields must move together.
- **The ABA problem.** A value starts as A, another thread changes it to B, and a third step changes it back to A before your CAS runs. Your check sees A and assumes nothing happened in between. If your logic cares about that hidden change (for example, swapping nodes in a shared list), plain CAS will miss it.

## 4. Do not share the data at all

Before writing clever lock striping or retry loops, I try to ask a simpler question: do these threads even need to share this data?

If each thread only touches its own data, nobody bumps into anyone else, and there is nothing to protect. Give five cooks five separate cutting boards, and nobody waits for a knife or a spot on one shared board. In concurrency terms, this is **thread confinement**.

In Java, you usually see three ways to do this:

- `ThreadLocal` gives each thread its own private copy of an object.
- **Immutable objects** cannot change after creation, so any thread can read them safely without locks.
- **Single-owner workers** give one thread full ownership of a piece of state while other threads send it requests. In the seat booking example, one dedicated worker could handle all bookings for a given seat, one message at a time.

![[attachments/meme-expanding-brain-java-concurrency.png]]

## Takeaway

Whenever I catch myself overthinking thread safety, I try to walk down this short checklist from simplest to sharpest:

1. **Can I avoid sharing data?** Start with confinement and immutable objects.
2. **Do reads happen far more than writes?** Test a read-write lock.
3. **Is it one simple value?** Try an atomic variable.
4. **If none of those fit,** start with one `synchronized` lock. Split it into smaller locks only after profiling proves threads are waiting, and keep lock order consistent.

Each step down this list trades simplicity for higher throughput. I still have to remind myself not to pay that complexity cost until real measurements tell me I need it.

Previous post: [[Concurrency Correctness in Java|Concurrency Correctness in Java: Lost Updates and the Locking Mistakes I Want to Avoid]].
