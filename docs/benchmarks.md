# Benchmarks

What Koncurrent costs against the JDK and against Stately, how the figures were taken, and what each
optimization brought. [CONTRIBUTING.md](../CONTRIBUTING.md#benchmarks) tells how to run them.

## Summary

- **Native.** One thread reads the map 2.1 to 3.7 times faster than through Stately. With 8 threads
  the map does 15 to 31 times the work of Stately on mixed workloads, and 29 to 70 times on
  `computeIfAbsent` of present keys. Stately only wins when one thread fills a map of a million
  keys, where Koncurrent is 38% behind.
- **JVM.** The map is the one of the JDK there. The port, which the other targets use, stays within
  10% of the JDK on most workloads. It loses the most on a map of a thousand keys, up to 19%: on
  inserts into a new one, and where 4 to 8 threads update it.
- **Locks.** On native `ReentrantLock` does 1.7 to 3.9 times the work of the Stately lock, and more
  than a bare `pthread_mutex` at every thread count. The read lock is slower than `ReentrantLock`
  when it is held for a few instructions only.
- **Stamped lock.** On native an optimistic read with its validation runs 548 million times per
  second on one thread and 3.6 billion on eight. The read locks do 106 to 119 million on one thread,
  and 10 to 25 on eight.
- **Queues.** On native `ConcurrentLinkedQueue` hands over 80 million elements per second with one
  thread and 21 to 31 million with 2 to 8 threads. That is 2 times, then about 4 times, what the
  lock-free algorithm of the JDK gave there. `ArrayBlockingQueue` hands over 54 million with one
  thread, and 19 to 26 with 2 to 8.
- **Sorted map.** On native `ConcurrentSkipListMap` reads a key 5 to 7 times slower than the hash
  map, which is the price of the order. Its readers do not wait for each other: with nine reads in
  ten on a million keys, eight threads do more than 3 times the work of one.

## Setup

| | |
|---|---|
| Machine | Apple M5 Pro, 18 cores, 64 GB of memory, macOS 27.3 |
| Kotlin | 2.5.0 |
| JVM | OpenJDK 25.0.2 of Homebrew, with JMH 1.37 through kotlinx-benchmark 0.5.0 |
| Native | `macosArm64`, release binary |
| Stately | 2.1.0 |

**Keys.** A key holds a random hash code, like a string or an object identity. A map stores one set
of keys and is asked for equal keys that are other instances, in another order. So a lookup calls
`equals`, and it does not follow the order of insertion.

**Workloads.**

- `get` reads every key of a full map. `remove` empties a full map. `put` fills a new map, which
  grows from its default size.
- The mixed workloads start with half of the keys. Each operation picks a key at random. A write is
  a `put` or a `remove` with equal chances, so the map keeps about half of the keys.
- `computeIfAbsent` asks a full map for keys that it has. It is what a cache does once it is filled.
- A lock benchmark has every thread take the same lock to add one to a counter. Nothing else is done
  under the lock, which is the worst case for it.
- A queue benchmark has every thread add an element to the same queue, then take one, which may be
  the element of another thread.
- The sorted map runs the workloads of the maps on the same keys, which it keeps in the order of
  their hash codes, through a comparator. The hash map is measured again in the same runs.

**Method.** On the JVM each figure comes from JMH, with 3 warm-up iterations and 5 measured
iterations of 2 seconds, and is the mean of two runs. kotlinx-benchmark only runs one thread on
Kotlin/Native, so the native figures come from a harness of this project that starts real threads.
It does 2 warm-up rounds and 5 measured rounds of 1 second and keeps the median. Each native figure
is the median of three runs.

A figure marked \* comes from runs that differ by more than 15%. Take it as an order of magnitude.

The tables before [Evolution](#evolution) come from one session. Its own tables come from the
session of each change, and a figure there only compares with the others of its table. The same
`pthread_mutex` alone on its thread did 164 million pairs per second in one session and 118 in
another.

## Maps on native

Millions of operations per second, all threads together. Higher is better.

**1 000 keys**

| Workload | Threads | Koncurrent | Stately | vs Stately |
|---|---:|---:|---:|---:|
| `get` | 1 | 158.0 | 42.4 | 3.73x |
| `put` into a new map | 1 | 31.7 | 25.2 | 1.26x |
| `remove` | 1 | 85.4 | 31.1 | 2.74x |
| 90% `get`, 5% `put`, 5% `remove` | 1 | 77.6 | 38.0 | 2.04x |
| 90% `get`, 5% `put`, 5% `remove` | 2 | 113.7 | 14.5 | 7.82x |
| 90% `get`, 5% `put`, 5% `remove` | 4 | 214.1 | 9.70 | 22.07x |
| 90% `get`, 5% `put`, 5% `remove` | 8 | 238.9 | 9.22 | 25.91x |
| 50% `get`, 25% `put`, 25% `remove` | 1 | 58.9 | 30.2 | 1.95x |
| 50% `get`, 25% `put`, 25% `remove` | 2 | 60.2 | 10.6 | 5.69x |
| 50% `get`, 25% `put`, 25% `remove` | 4 | 97.4 | 6.71 | 14.51x |
| 50% `get`, 25% `put`, 25% `remove` | 8 | 94.1 | 6.31 | 14.92x |
| `computeIfAbsent` of present keys | 1 | 121.1 | 39.9 | 3.03x |
| `computeIfAbsent` of present keys | 2 | 241.0 | 18.6 | 12.98x |
| `computeIfAbsent` of present keys | 4 | 467.7 | 10.9 | 42.80x |
| `computeIfAbsent` of present keys | 8 | 797.8 | 11.4 | 69.77x |

**1 000 000 keys**

| Workload | Threads | Koncurrent | Stately | vs Stately |
|---|---:|---:|---:|---:|
| `get` | 1 | 15.3 | 7.44 | 2.06x |
| `put` into a new map | 1 | 4.70 | 7.54 | 0.62x |
| `remove` | 1 | 8.90 | 4.60 | 1.93x |
| 90% `get`, 5% `put`, 5% `remove` | 1 | 10.8 | 5.39 | 2.00x |
| 90% `get`, 5% `put`, 5% `remove` | 2 | 20.9 | 2.12 | 9.83x |
| 90% `get`, 5% `put`, 5% `remove` | 4 | 40.0 | 1.66 | 24.04x |
| 90% `get`, 5% `put`, 5% `remove` | 8 | 72.2 | 2.30 | 31.37x |
| 50% `get`, 25% `put`, 25% `remove` | 1 | 8.01 | 4.78 | 1.67x |
| 50% `get`, 25% `put`, 25% `remove` | 2 | 15.7 | 2.04 | 7.73x |
| 50% `get`, 25% `put`, 25% `remove` | 4 | 30.1 | 1.58 | 19.01x |
| 50% `get`, 25% `put`, 25% `remove` | 8 | 53.4 | 2.09 | 25.57x |
| `computeIfAbsent` of present keys | 1 | 7.92 | 4.33 | 1.83x |
| `computeIfAbsent` of present keys | 2 | 15.6 | 1.86 | 8.37x |
| `computeIfAbsent` of present keys | 4 | 30.5 | 1.26 | 24.33x |
| `computeIfAbsent` of present keys | 8 | 56.9 | 1.93 | 29.41x |

## Maps on the JVM

On the JVM `koncurrent.ConcurrentHashMap` is the class of the JDK, so the **JDK** column is what a
JVM program gets. The **Port** column is the code that the other targets run, measured on the JVM
where it can be compared with the original.

Millions of operations per second, all threads together. Higher is better.

**1 000 keys**

| Workload | Threads | Port | JDK | Stately | vs JDK | vs Stately |
|---|---:|---:|---:|---:|---:|---:|
| `get` | 1 | 543.4 | 542.1 | 178.1 | 1.00x | 3.05x |
| `put` into a new map | 1 | 44.6 | 53.9 | 79.0 | 0.83x | 0.57x |
| `remove` | 1 | 175.5 | 171.2 | 129.1 | 1.03x | 1.36x |
| 90% `get`, 5% `put`, 5% `remove` | 1 | 82.6 | 82.8 | 75.7 | 1.00x | 1.09x |
| 90% `get`, 5% `put`, 5% `remove` | 2 | 125.2 \* | 132.6 | 25.4 | 0.94x | 4.93x |
| 90% `get`, 5% `put`, 5% `remove` | 4 | 224.9 | 234.6 | 28.4 | 0.96x | 7.92x |
| 90% `get`, 5% `put`, 5% `remove` | 8 | 239.9 \* | 283.4 | 23.2 | 0.85x | 10.35x |
| 50% `get`, 25% `put`, 25% `remove` | 1 | 63.4 | 64.8 | 60.6 | 0.98x | 1.05x |
| 50% `get`, 25% `put`, 25% `remove` | 2 | 72.3 | 78.2 | 16.9 \* | 0.93x | 4.28x |
| 50% `get`, 25% `put`, 25% `remove` | 4 | 104.7 | 128.5 | 22.6 | 0.81x | 4.63x |
| 50% `get`, 25% `put`, 25% `remove` | 8 | 96.4 | 112.3 | 21.6 | 0.86x | 4.46x |

**1 000 000 keys**

| Workload | Threads | Port | JDK | Stately | vs JDK | vs Stately |
|---|---:|---:|---:|---:|---:|---:|
| `get` | 1 | 37.8 | 36.2 | 19.0 | 1.05x | 1.99x |
| `put` into a new map | 1 | 9.03 | 9.93 | 17.7 | 0.91x | 0.51x |
| `remove` | 1 | 13.9 | 15.1 | 11.7 | 0.92x | 1.19x |
| 90% `get`, 5% `put`, 5% `remove` | 1 | 21.4 | 21.6 | 15.0 | 0.99x | 1.43x |
| 90% `get`, 5% `put`, 5% `remove` | 2 | 41.8 | 42.0 | 11.4 | 0.99x | 3.66x |
| 90% `get`, 5% `put`, 5% `remove` | 4 | 78.9 | 79.4 | 10.5 | 0.99x | 7.54x |
| 90% `get`, 5% `put`, 5% `remove` | 8 | 133.3 | 134.6 | 10.5 | 0.99x | 12.75x |
| 50% `get`, 25% `put`, 25% `remove` | 1 | 14.5 | 15.3 | 11.6 | 0.94x | 1.25x |
| 50% `get`, 25% `put`, 25% `remove` | 2 | 27.7 | 30.0 | 8.87 | 0.93x | 3.13x |
| 50% `get`, 25% `put`, 25% `remove` | 4 | 56.1 | 57.3 | 8.24 | 0.98x | 6.82x |
| 50% `get`, 25% `put`, 25% `remove` | 8 | 92.3 | 94.6 | 8.14 | 0.98x | 11.34x |

## Locks

Millions of lock and unlock pairs per second, all threads together. Higher is better.

**Native**

| Lock | 1 thread | 2 threads | 4 threads | 8 threads |
|---|---:|---:|---:|---:|
| Koncurrent `ReentrantLock` | 147.7 | 65.3 | 70.1 | 73.9 |
| Koncurrent write lock | 106.1 | 37.9 | 45.4 | 50.4 |
| Koncurrent read lock | 105.5 | 21.0 | 29.3 | 24.7 |
| Koncurrent `StampedLock`, write lock | 146.1 | 64.4 | 69.0 | 76.2 |
| Koncurrent `StampedLock`, read lock | 118.5 | 21.2 | 15.1 | 9.56 |
| Koncurrent `StampedLock`, optimistic read | 547.9 | 1086.9 | 2146.4 | 3649.8 |
| Stately `Lock` | 85.9 | 35.2 | 22.9 | 19.1 |
| `pthread_mutex` | 117.6 | 43.5 | 29.4 | 25.0 |
| Spin lock word in an atomic array | 196.9 | 26.6 | 19.1 | 10.3 |
| Spin lock word in an atomic of each node | 152.8 | 35.3 | 20.5 | 7.94 |

The read locks are taken by threads that only read the counter. The other locks are taken to add one
to it. An optimistic read reads the counter and validates its stamp, and no thread writes meanwhile.

Three things to know about these figures.

- **`ReentrantLock` alone does 148 here, and about 128 in a program that takes nothing else.** This
  program has more classes that take the lock port, and the compiler then keeps the wait of the lock
  out of its fast path.
- **The read lock has two levels with two threads**, about 21 and 25 million. Where the lock lands
  in memory decides which, and a run may get one or the other.
- **A fair lock was measured apart.** Alone, a thread takes it at half the speed of a plain one, 68
  against 128 million pairs. With 2 to 8 threads it does 0.36 million, against 59 to 63, since every
  release hands the lock over to a thread that sleeps.

**JVM**

| Lock | 1 thread | 2 threads | 4 threads | 8 threads |
|---|---:|---:|---:|---:|
| `ReentrantLock` port | 224.8 | 98.5 | 74.9 | 111.0 |
| `ReentrantLock` of the JDK | 191.4 | 14.4 \* | 107.0 | 123.0 |
| Write lock port | 192.8 | 69.9 \* | 71.1 | 83.6 |
| Write lock of the JDK | 241.6 | 25.1 \* | 105.0 \* | 121.4 |
| Read lock port | 130.1 | 10.7 | 11.6 \* | 11.3 |
| Read lock of the JDK | 117.4 | 13.1 | 5.72 | 4.20 |
| `synchronized` | 211.8 | 26.1 | 5.55 \* | 5.60 |
| Spin lock word in an atomic array | 219.1 | 44.6 | 32.2 | 7.06 \* |
| Spin lock word in an atomic of each node | 226.9 | 43.6 | 32.0 | 10.8 \* |

The ports are the code that the native targets run, measured on the JVM against the classes of the
JDK that they come from. No program runs them there, where the locks are the classes of the JDK. The
write lock port is behind the one of the JDK with one thread, in part for
[a choice that suits Kotlin/Native](#the-locks).

With two threads the locks of the JDK do not hold one level, and a run may change level on the way.
In the two runs of this table the iterations of `ReentrantLock` went from 11.0 to 21.1 million pairs
per second, and those of the write lock from 13.4 to 46.2.

The two spin locks are there as references. The first one is the bin lock of the map port: a lock
word for each bin, in an atomic array. The second one keeps the lock word in the node, which Kotlin
atomics cannot do without one more object per node.

## Queues

Millions of pairs of `offer` and `poll` per second on native, all threads together. Higher is
better. The deques add at the head and take at the tail.

| Queue | 1 thread | 2 threads | 4 threads | 8 threads |
|---|---:|---:|---:|---:|
| `ConcurrentLinkedQueue` | 80.3 | 21.2 | 26.7 | 31.0 |
| `ConcurrentLinkedDeque` | 86.1 | 32.4 | 28.2 | 35.9 |
| `ArrayBlockingQueue` | 54.3 | 22.7 | 19.3 | 26.0 |
| `LinkedBlockingDeque` | 42.8 | 14.9 | 17.1 | 17.1 |
| `LinkedBlockingQueue` | 38.1 | 6.12 | 3.97 | 10.6 |

The two concurrent classes are one ring of elements under one lock. [Evolution](#the-queues) has the
designs that were measured before that choice.

`LinkedBlockingQueue` is the slowest when every thread adds and takes in turn. Its two locks let a
thread that adds and a thread that takes work at the same time, and they pay for it when the queue
is empty at each step: adding to an empty queue takes both locks, to wake up a thread that would
wait for an element. It does better where some threads only add and others only take.

On the JVM and Android these classes are the ones of the JDK.

## Sorted map

Millions of operations per second on native, all threads together. Higher is better. The hash map is
`ConcurrentHashMap`, on the same keys in the same runs.

**1 000 keys**

| Workload | Threads | Sorted map | Hash map | Sorted against hash |
|---|---:|---:|---:|---:|
| `get` | 1 | 30.9 | 160.2 | 0.19x |
| `put` into a new map | 1 | 18.4 | 31.2 | 0.59x |
| `remove` | 1 | 21.6 | 79.2 | 0.27x |
| 90% `get`, 5% `put`, 5% `remove` | 1 | 18.7 | 77.2 | 0.24x |
| 90% `get`, 5% `put`, 5% `remove` | 2 | 20.1 | 115.1 | 0.17x |
| 90% `get`, 5% `put`, 5% `remove` | 4 | 20.7 | 213.8 | 0.10x |
| 90% `get`, 5% `put`, 5% `remove` | 8 | 13.7 | 240.9 | 0.06x |
| 50% `get`, 25% `put`, 25% `remove` | 1 | 16.2 | 58.9 | 0.27x |
| 50% `get`, 25% `put`, 25% `remove` | 2 | 9.81 | 61.0 | 0.16x |
| 50% `get`, 25% `put`, 25% `remove` | 4 | 9.00 | 98.6 | 0.09x |
| 50% `get`, 25% `put`, 25% `remove` | 8 | 8.15 | 92.5 | 0.09x |

**1 000 000 keys**

| Workload | Threads | Sorted map | Hash map | Sorted against hash |
|---|---:|---:|---:|---:|
| `get` | 1 | 2.30 | 15.4 | 0.15x |
| `put` into a new map | 1 | 2.34 | 5.09 \* | 0.46x |
| `remove` | 1 | 2.19 | 8.16 | 0.27x |
| 90% `get`, 5% `put`, 5% `remove` | 1 | 2.50 | 10.8 | 0.23x |
| 90% `get`, 5% `put`, 5% `remove` | 2 | 4.46 | 21.0 | 0.21x |
| 90% `get`, 5% `put`, 5% `remove` | 4 | 7.36 | 40.0 | 0.18x |
| 90% `get`, 5% `put`, 5% `remove` | 8 | 7.95 | 72.0 | 0.11x |
| 50% `get`, 25% `put`, 25% `remove` | 1 | 2.43 | 8.10 | 0.30x |
| 50% `get`, 25% `put`, 25% `remove` | 2 | 3.11 | 15.7 | 0.20x |
| 50% `get`, 25% `put`, 25% `remove` | 4 | 2.97 | 30.7 | 0.10x |
| 50% `get`, 25% `put`, 25% `remove` | 8 | 2.40 | 54.8 \* | 0.04x |

On the JVM and Android this class is the skip list of the JDK, which takes no lock at all.
[Design](design.md#the-sorted-map-and-set) tells how it is built elsewhere.

## Reading

**Stately guards a standard collection with one lock.** Every operation takes it, lookups included.
So its throughput does not grow with the threads. On native it falls, from 38.0 million operations
per second with one thread to 9.2 with eight. The map of Koncurrent locks one bin for an update and
nothing for a lookup, so it scales until the memory does not follow.

**One thread.** A lookup that takes no lock is also faster when nobody else is there: 158 million
lookups per second against 42 on a map of a thousand keys.

**Filling a large map is the weak spot.** A new map of a million keys grows 17 times. Each growth
allocates a table, twice on Kotlin/Native, and the garbage collector takes the rest: about 44% of
the time of this benchmark is spent waiting for it. Give the map its size when you know it,
`ConcurrentHashMap(1_000_000)`.

**The port against the JDK.** On reads the port matches the original, and on large maps it stays
within 9%. It loses up to 19% on a small map, on inserts into a new one and where 4 to 8 threads
update it, since [an update writes two cache lines](design.md#the-map) where the JDK writes one.

**The lock.** A thread that finds the lock taken tries a few more times before it goes to sleep.
Sleeping and being woken up costs far more than a short critical section. This is why the port holds
up with two threads on the JVM, about 100 million pairs per second, where the `ReentrantLock` of the
JDK drops to between 11 and 21 and `synchronized` to 26. The JDK lock wins again from four threads.

**The read-write lock.** A reader does not wait for the other readers, but it still writes the state
of the lock, twice for each hold. With several readers that state moves from one processor to the
other, and the read lock does 21 to 29 million pairs per second where `ReentrantLock` does 65 to 74.
The read lock pays off when reading takes longer than taking a lock: threads that each read for a
microsecond under a `ReentrantLock` do one million reads per second together, whatever their number.
The read lock of the JDK has the same weakness, and a deeper one. On the JVM it falls to 4.2 million
pairs per second with 8 readers, where the port does 11.3.

**The stamped lock.** Its write lock keeps up with `ReentrantLock`: 146 million pairs per second
alone, and 64 to 76 with 2 to 8 threads. Its read lock is the fastest read lock for one thread, 119
against 106, since it counts nothing for the thread. With four threads and more it falls under the
other one, 15.1 then 9.6 against 29.3 then 24.7. It releases a hold with an update that is tried
again when another reader got in the way, where the read-write lock adds once.
[Design](design.md#stampedlock) tells why it cannot do the same.

Its optimistic read is another matter. It writes nothing that the readers share, so it grows with
them: 548 million reads and validations per second on one thread, 3.6 billion on eight. That is 5
times a read lock on one thread and about 150 times on eight. It is what the lock is for.

**The sorted map.** It does more for each operation than a hash map. It compares its key a dozen
times among a thousand keys, and more than twenty times among a million, where the hash map computes
one hash code. So one thread reads it 5 to 7 times slower. With threads it depends on what they do.
A read takes no lock, and a change takes the one lock of the map. With nine reads in ten on a
million keys, eight threads do more than 3 times the work of one. With as many changes as reads the
map stays where one thread puts it, since the changes take turns. On a small map an operation is so
short that the lock is most of it, and more threads bring little.

## Evolution

What the ports gained on the way, and what was measured to decide how they are built.
[Design](design.md) tells how each of these works. The figures are those of `macosArm64`, in the
session of each change, with Kotlin 2.4.21.

### From the first version

The first version of the ports was measured on the same machine before the optimization work.
Millions of operations per second.

| Workload | Keys | Threads | Before | After | Change |
|---|---:|---:|---:|---:|---:|
| `get` | 1K | 1 | 126.5 | 157.4 | +24% |
| `put` into a new map | 1K | 1 | 24.9 | 31.2 | +25% |
| `remove` | 1K | 1 | 66.2 | 77.3 | +17% |
| 90% `get`, 5% `put`, 5% `remove` | 1K | 1 | 70.5 | 75.2 | +7% |
| 90% `get`, 5% `put`, 5% `remove` | 1K | 2 | 103.7 | 114.1 | +10% |
| 90% `get`, 5% `put`, 5% `remove` | 1K | 4 | 194.7 | 211.8 | +9% |
| 90% `get`, 5% `put`, 5% `remove` | 1K | 8 | 226.3 | 216.4 | -4% |
| 50% `get`, 25% `put`, 25% `remove` | 1K | 1 | 54.2 | 58.5 | +8% |
| 50% `get`, 25% `put`, 25% `remove` | 1K | 2 | 56.6 | 60.1 | +6% |
| 50% `get`, 25% `put`, 25% `remove` | 1K | 4 | 91.8 | 97.5 | +6% |
| 50% `get`, 25% `put`, 25% `remove` | 1K | 8 | 87.6 | 88.9 | +2% |
| `get` | 1M | 1 | 11.8 | 14.4 | +22% |
| `put` into a new map | 1M | 1 | 4.3 | 4.4 | +3% |
| `remove` | 1M | 1 | 6.2 | 7.6 | +22% |
| 90% `get`, 5% `put`, 5% `remove` | 1M | 1 | 8.2 | 9.3 | +14% |
| 90% `get`, 5% `put`, 5% `remove` | 1M | 2 | 16.4 | 17.7 | +8% |
| 90% `get`, 5% `put`, 5% `remove` | 1M | 4 | 30.8 | 33.4 | +9% |
| 90% `get`, 5% `put`, 5% `remove` | 1M | 8 | 58.3 | 68.6 | +18% |
| 50% `get`, 25% `put`, 25% `remove` | 1M | 1 | 6.4 | 7.1 | +11% |
| 50% `get`, 25% `put`, 25% `remove` | 1M | 2 | 12.6 | 13.6 | +8% |
| 50% `get`, 25% `put`, 25% `remove` | 1M | 4 | 25.4 | 28.3 | +11% |
| 50% `get`, 25% `put`, 25% `remove` | 1M | 8 | 45.9 | 50.0 | +9% |
| `ReentrantLock` | - | 1 | 132.8 | 181.8 | +37% |
| `ReentrantLock` | - | 2 | 9.1 | 82.8 | +805% |
| `ReentrantLock` | - | 4 | 64.5 | 61.7 | -4% |
| `ReentrantLock` | - | 8 | 63.8 | 86.1 | +35% |

The gains on one thread come from one finding. Kotlin/Native gives each function a frame for the
garbage collector, even when LLVM inlines it. A function that Kotlin inlines has none. Inlining
three small functions made lookups 25% faster.

The lock gained a short wait before sleeping. It is what turned 9.1 into 82.8 with two threads.
Against a `pthread_mutex` measured in the same run, `ReentrantLock` went from 0.82, 0.17, 1.61 and
2.13 times its throughput with 1, 2, 4 and 8 threads, to 1.11, 1.43, 1.55 and 2.84 times.

Other operations were measured once, before and after their optimization.

| Operation | Before | After |
|---|---:|---:|
| `computeIfAbsent` of a present key, 8 threads | 284 M/s | 721 M/s |
| `merge` on one key by 8 threads | 4.7 M/s | 16.4 M/s |
| Iteration over the keys, per key | 14.0 ns | 8.7 ns |
| Iteration over the entries, per entry | 22.5 ns | 13.7 ns |
| `ConcurrentHashSet.contains` | 8.2 ns | 6.7 ns |
| `CopyOnWriteArrayList.get` | 6.2 ns | 3.5 ns |
| `CopyOnWriteArrayList` iteration, per element | 7.2 ns | 2.0 ns |
| `CopyOnWriteArrayList.add` on a short list | 200 ns | 50 ns |
| `ThreadLocal.get` | 10.9 ns | 6.5 ns |
| `ThreadLocal.set` | 17.6 ns | 8.1 ns |
| `Semaphore.acquire` and `release` | 86.9 M/s | 108.9 M/s |
| `CountDownLatch.await` on an open latch | 154 M/s | 391 M/s |

### The locks

- **The read lock** was first ported as it is in the JDK. Not caching the last reader, and releasing
  a hold with one atomic addition, made it 2 to 3 times faster with several readers: 23.1, 27.1 and
  22.5 million pairs per second with 2, 4 and 8 threads, against 11.5, 8.6 and 7.0.
- **A wait in a function of its own.** The references of a function that Kotlin inlines join the
  frame of its caller, which is cleared at each call. The queue of the locks is such a function.
  Since each class waits in a function of its own, only a call that waits clears those references.
  With one thread the write lock went from 91.1 to 108.6 million pairs per second, and the read lock
  from 87.2 to 104.3. The JIT of the JVM prefers the wait in place, by 8% to 13%.
- **The fair mode** had to cost the locks that are not fair as little as possible. A flag read
  before the update of the state cost two readers 22%, then 30% once the lock had a queue, and the
  plain lock 9% with four threads. One more volatile read of the head cost the write lock 4%. With
  16 instructions more in `unlock`, LLVM stopped inlining it, and the plain lock lost 5% to 13%. A
  lock 8 bytes bigger lost 3% to 7% with 2 and 4 threads. With a fair lock told by its class, the
  plain lock is 0.3% to 0.6% below what it was, the write lock about 2%, and the read lock 3% once
  it has a queue.
- **On the JVM the read lock port lost a quarter of its speed on the way.** A build of 17 November,
  which had no fair mode yet, does 171 to 174 million pairs per second with one thread and 17 with
  two, where the release does 130 and 11 on the same JVM. Which change costs it was not measured.
  The choices of this list were made on Kotlin/Native, where the port runs.
- **The first fence of the stamped lock** takes a quarter of the speed of an optimistic read: 526
  million reads and validations per second with one thread, against 696 without. An atomic addition
  or an exchange on its cell costs a little more than the write, 490 and 482, and a compare-and-set
  twice as much, 265.

### The queues

Outside the JVM and Android the queues that never wait are a ring under one lock, because that is
what was the fastest there. Millions of pairs of `offer` and `poll` per second:

| | 1 thread | 2 threads | 4 threads | 8 threads |
|---|---:|---:|---:|---:|
| The algorithm of JSR-166, an atomic reference for each field | 43 | 5.7 | 7.2 | 6.8 |
| The same, a node being one atomic array | 41 | 5.9 | 7.5 | 6.6 |
| Two locks on linked nodes | 81 | 7.9 | 5.5 | 28 |
| One lock on the `ArrayDeque` of the standard library | 57 | 22 | 25 | 27 |
| One lock on a ring of its own | 93 | 37 | 32 | 39 |

The ring of the last row took the lock port directly. Through the public lock it did 62 with one
thread. With its work split in three functions that called each other, the queue did 46, against 81
written in place.

The blocking queues take their lock without a call as well. They went through the public
`ReentrantLock` at first, which is one call more for each lock and unlock. The same program ran
before and after that change, in turn, and the queues did this much more or less:

| Queue | 1 thread | 2 threads | 4 threads | 8 threads |
|---|---:|---:|---:|---:|
| `ArrayBlockingQueue` | +23% | +16% | -1% | +21% |
| `LinkedBlockingQueue` | +25% | +35% | -23% | +59% |
| `LinkedBlockingDeque` | +3% | -13% | -3% | -2% |

One thread gains the calls. Several threads wait with the same code as before, so only the timing
changed, and it goes both ways.

### The sorted map

With every operation under its lock, the sorted map got slower with each thread that joined. Reading
an entry without the lock changed that. Millions of operations per second, when nine operations in
ten are a `get` and the others add or remove a key:

| Keys | Threads | Every operation under the lock | Reads without the lock |
|---:|---:|---:|---:|
| 1 000 | 1 | 19.0 | 18.5 |
| 1 000 | 2 | 13.4 | 20.0 |
| 1 000 | 4 | 11.5 | 20.6 |
| 1 000 | 8 | 11.2 | 13.7 |
| 1 000 000 | 1 | 2.44 | 2.43 |
| 1 000 000 | 2 | 1.47 | 4.35 |
| 1 000 000 | 4 | 1.45 | 6.95 |
| 1 000 000 | 8 | 1.45 | 7.82 |

The first column is one run, and the second one the median of three. One thread alone pays nothing
for the reads without the lock. The reads lose where they are not the rule: when half of the
operations change a small map, four to eight threads do 8% to 17% less than under the lock.

### What did not pay

Each of these was measured and dropped.

- **Lock words further apart in the map.** Neighbouring bins share the cache line of their lock
  words. One word per line changed nothing at 8 threads beyond noise, and slowed inserts on one
  thread by 8% to 47%, as the table grows with it.
- **Fewer lock words on a large table**, shared by the bins. No gain beyond noise. The processor
  fetches the lock word and the bin at once.
- **A lookup without the lock before `remove` and `replace`.** It made removals of absent keys 3.8
  times faster at 8 threads, and removals of present keys 21% slower. A key is usually present when
  it is removed.
- **Keeping the wait of a lock out of line** with `kotlin.native.NoInline`. No gain. That mark only
  stops the inliner of Kotlin, and LLVM still inlines a function that has one caller.
- **A release that looks past the nodes that gave up.** One more read on that path took 4% to 8%
  from a `ReentrantLock` that 2 to 8 threads fight for. A signal repairs the queue instead.
- **The state of a lock in the lock itself**, out of the class of the queue. Only the place of the
  field in the object changed, and `ReentrantLock` lost 7% to 12% with four threads.
