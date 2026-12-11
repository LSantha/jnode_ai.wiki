# Core - Thread Scheduling

> JNode's thread scheduler uses cooperative yieldpoints inserted by the JIT compiler and preemptive timer interrupts to switch between runnable threads.

## Overview

JNode implements a hybrid scheduling model on x86 that combines efficient cooperative scheduling with fair preemptive time-slicing. The scheduler is built around three core classes: **VmThread** (the schedulable unit), **VmProcessor** (the CPU core abstraction), and **VmScheduler** (the queue manager). The system uses a thread-switch indicator (TSI) pattern to control when switches can occur, and the `@Uninterruptible` annotation to protect critical sections from being interrupted.

The scheduler lives entirely in `core/src/core/org/jnode/vm/scheduler/`. There is one `VmProcessor` per physical CPU, each holding a reference to the current running thread and the next thread to run. The assembly layer (`vm-ints.asm`) handles hardware timer interrupts and yieldpoint traps (INT 0x30).

## Key Components

| Class / File | Role |
|---|---|
| `core/src/core/org/jnode/vm/scheduler/VmThread.java` | Schedulable unit with thread state, priority, queue entries |
| `core/src/core/org/jnode/vm/scheduler/VmProcessor.java` | CPU core abstraction, manages currentThread/nextThread, TSI flags |
| `core/src/core/org/jnode/vm/scheduler/VmScheduler.java` | Manages readyQueue, sleepQueue, allThreadsQueue; controls scheduling policy |
| `core/src/core/org/jnode/vm/scheduler/VmThreadQueue.java` | Priority-sorted run queue; also used for wait/sleep queues |
| `core/src/core/org/jnode/vm/scheduler/VmThreadQueueEntry.java` | Linked list entry embedded in VmThread for queue placement |
| `core/src/openjdk/vm/java/lang/NativeThread.java` | Native methods of the adopted OpenJDK `java.lang.Thread` |
| `core/src/classpath/vm/java/lang/ThreadHelper.java` | Java-side thread facade helpers (`createJavaThread`, `onExit`, `onStopRequest`, `setThreadStatus`) |
| `core/src/core/org/jnode/vm/scheduler/IdleThread.java` | Idle loop thread, runs when no other thread is runnable |
| `core/src/core/org/jnode/vm/scheduler/Monitor.java` | Object monitor with enter/exit; interacts with @Uninterruptible |
| `core/src/core/org/jnode/vm/scheduler/IRQManager.java` | IRQ dispatch; timer interrupt drives preemptive scheduling |
| `core/src/core/org/jnode/vm/scheduler/IRQThread.java` | Per-IRQ thread at MAX_PRIORITY that calls scheduler on interrupt |
| `core/src/native/x86/vm-ints.asm` | Timer interrupt handler, yieldpoint INT 0x30 handler |
| `core/src/vmmagic/org/vmmagic/pragma/Uninterruptible.java` | Interface marker that suppresses yieldpoint injection |
| `core/src/vmmagic/org/vmmagic/pragma/UninterruptiblePragma.java` | Exception class; methods with this in `throws` also skip yieldpoints |

## How It Works

### Thread States

VmThread manages these states (defined as int constants):

- **CREATED (0)** — constructed but not yet started
- **RUNNING (1)** — currently executing on a processor
- **SUSPENDED (2)** — voluntarily paused by `suspend()`
- **ASLEEP (3)** — waiting on a timer via `sleep(nanoseconds)`
- **STOPPED (4)** — terminated by `stop()`
- **DESTROYED (5)** — fully cleaned up
- **WAITING_ENTER (6)** — blocked on a monitor
- **WAITING_NOTIFY (7)** — in `wait()` without a timeout
- **WAITING_NOTIFY_TIMEOUT (8)** — in `wait(timeout)`
- **YIELDING (9)** — voluntarily yielded, waiting to be rescheduled

### Thread Switch Indicator (TSI)

VmProcessor uses a 4-bit TSI word to coordinate scheduling state:

```java
static final int TSI_SWITCH_NEEDED = 0x0001;   // Set by timer interrupt / yieldpoint
static final int TSI_SYSTEM_READY   = 0x0002;   // Set after VM init completes
static final int TSI_SWITCH_ACTIVE  = 0x0004;   // Context switch in progress
static final int TSI_BLOCK_SWITCH   = 0x0008;   // Lock held; yieldpoints suppressed
```

`TSI_SWITCH_REQUESTED` is defined as `TSI_SWITCH_NEEDED | TSI_SYSTEM_READY`. A context switch only proceeds when `threadSwitchIndicator & TSI_SWITCH_REQUESTED == TSI_SWITCH_REQUESTED && !isSwitchActive()`.

`TSI_BLOCK_SWITCH` is set whenever `VmProcessor.lockCount > 0`, which happens around critical sections like monitor acquisition. This forces cooperative yielding to wait.

### Cooperative Scheduling — Yieldpoints

The JIT compilers (L1 and L2) inject yieldpoints at method prologues and conditional branches. When a yieldpoint fires, the sequence is:

1. The compiled code executes `INT 0x30` (the yieldpoint interrupt).
2. Assembly handler `yieldPointHandler` in `vm-ints.asm` saves thread state (registers, FPU, segment registers, model-specific registers).
3. It sets `TSI_SWITCH_ACTIVE` and calls `VmProcessor.reschedule()`.
4. Java code in `VmProcessor.reschedule()` dequeues the next ready thread from the `VmScheduler`'s priority queue.
5. The handler restores the new thread's state and returns via `IRET`.

Methods marked with `@Uninterruptible` (or declaring `UninterruptiblePragma` in their `throws` clause) have yieldpoints suppressed by the compiler. This means they run to completion atomically without yielding.

### Preemptive Scheduling — Timer Interrupts

The hardware timer interrupt fires roughly every 8ms and is handled by `timer_handler` in `vm-ints.asm`:

1. The handler sets `TSI_SWITCH_NEEDED` on all processors via `broadcastTimeSliceInterrupt()`.
2. `IRQThread` dispatches the timer IRQ, waking any sleeping threads whose `wakeupTime` has passed.
3. On the next yieldpoint or timer interrupt, `reschedule()` will switch to a different thread.

A deadlock detector increments a counter on each timer tick and panics the system at 0x4000 iterations without a switch — an indication that a thread has been holding a lock too long without yielding.

### Reschedule Flow

```
reschedule()
  1. Mark current thread (if runnable) as YIELDING, push to readyQueue
  2. Wake sleeping threads whose wakeupTime <= now
  3. Loop:
       pop the first sleeping thread, else the highest-priority ready thread
       call wakeUpByScheduler()
       if it returns false (stopping / non-runnable), discard and pop again
  4. Swap context: currentThread = nextThread
  5. Assembly layer restores next thread's registers and executes IRET
```

### Stop Semantics and Scheduler Resurrections

`wakeUpByScheduler()` returns `boolean` and is the scheduler's last gate before a thread runs. Its shared predicate is:

```java
static boolean canBeScheduled(int threadState, boolean stopping) {
    if (stopping) return false;
    switch (threadState) {
        case ASLEEP:
        case RUNNING:
        case YIELDING:
        case WAITING_ENTER:
        case WAITING_NOTIFY:
        case WAITING_NOTIFY_TIMEOUT:
            return true;
        default:
            return false;
    }
}
```

This closes a serious bug: `VmThread.stop()` set `stopping`, but the timer/sleep wakeup path still popped the thread from `sleepQueue` and `wakeUpByScheduler()` set it `RUNNING`. A stopped thread that happened to be sleeping could therefore run again. Now `stopping` is `volatile`, `wakeUpByScheduler()` refuses it, and `reschedule()` loops until it finds a genuinely schedulable thread. `interrupt()` applies the same check before re-adding a waiting thread to the ready queue.

`VmScheduler.unregisterThread()` takes `queueLock` **before** `allThreadsLock`, matching the order used by queue mutation. The reverse order could deadlock against a scheduler operation that holds `queueLock` and then wants `allThreadsLock`.

Ctrl-C path: `AsyncCommandInvoker` interrupts and calls `stop()`, but reports "stop requested" rather than "has been killed" because `Thread.stop()` is best-effort; it also writes its diagnostic to exactly one destination (the shell console, or `System.err` as fallback), so a shared console does not display the message twice.

### Priority Queue

The `VmThreadQueue` is a priority-sorted run queue. Threads are ordered first by priority (lower number = higher priority), then by insertion order (FIFO within the same priority). The scheduler uses `insertByPriority()` and `popFirst()` as its core operations.

## OpenJDK `java.lang.Thread` Integration

Classlib `2026.11.27_01` replaced the GNU Classpath `Thread` with the OpenJDK one (OpenJDK 6 at that release; the classlib later moved to the OpenJDK 7 level). The VM-side overlay is `core/src/openjdk/vm/java/lang/NativeThread.java` (16 native methods), and the integration changed how `VmThread` and `java.lang.Thread` relate:

- **The `VmThread` is created once, from `Thread#init` via `setPriority0`** — the hook the Classpath `Thread` used in its constructor. `vmThread` is therefore never null, no native method needs a null check, and `IdleThread`/`IRQThread` keep the priorities they set in their constructor bodies. Lazy creation in `start0` was the root cause of the integration regression: the idle thread ran at `NORM_PRIORITY` and starved real threads (boot 12.3 s → 50.7 s).
- **Scheduler state is mirrored into `Thread.threadStatus`.** `VmThread.setThreadState()` writes the VM state and calls `ThreadHelper.setThreadStatus(javaThread, toJavaThreadStatus(state))` with `0/1/2/4/8/16`, matching `NativeVM.getThreadStateValues`. Without it, `Thread.getState()` would report `RUNNABLE` for every live thread because the field is only otherwise written by `start0` and `onExit`.
- **`Thread.stop()`/`ThreadGroup.stop()` work again.** `resume0()` tolerates a non-suspended thread; previously `VmThread.resume()` threw, so `stop()` threw `IllegalThreadStateException` for every live thread and broke the `kill` command.
- **Uncaught exceptions are routed through the handler chain** from `runThread` before teardown, printing directly only when no handler exists.
- **`ThreadHelper.onExit()` is split from `onStopRequest()`.** `onExit()` is the real exit cleanup; `onStopRequest()` is the request-time path. A stop request must not clear the group or handler of a target that is still running (JDWP, `ThreadGroup.activeCount`, isolate exit accounting). `VmThread.exitBookkeeping()` picks `onExit` only when the current processor's thread is the target.
- **`Unsafe.park` consumes exactly one permit per wakeup** (guarded wait) and restores the interrupt flag when interrupted. `NativeUnsafe.park`/`unpark` keep their `WeakHashMap`; a parked thread is strongly reachable via `VmThread.javaThread`, so its key cannot be collected.
- **`createVmThread()` is renamed `createJavaThread()`.** It creates the Java-side facade of a `VmThread` and seeds its context class loader with the system loader, so VM-created threads no longer return a null loader.
- **`start0` rebinds isolate statics before the thread starts**, because `switchToIsolate` only touches the processor for the current thread.

Consumer-side null checks for the old nullable `getVmThread()` were reverted in `ThreadCommand`, `VmIsolate`, `ThreadState`, `ThreadListState` and `DebuggerUtils`; `StackView`'s latent NPE disappears with them. The native-method contract is tabulated in [[OpenJDK-Patches]].

## @Uninterruptible in Scheduling

The `@Uninterruptible` interface (from `org.vmmagic.pragma`) is the primary mechanism to opt out of scheduling:

- **Compiler effect**: Both L1 and L2 JIT compilers check for this interface. Methods implementing it (or declaring `UninterruptiblePragma` in throws) receive no yieldpoint injections.
- **Runtime effect**: The `disableReschedule()` / `enableReschedule()` pair increments/decrements `VmProcessor.lockCount`. When `lockCount > 0`, `TSI_BLOCK_SWITCH` is set, causing yieldpoints to be deferred.
- **Purpose**: Critical sections — particularly monitor enter/exit, SpinLock, and ProcessorLock operations — must complete atomically. If a thread could yield while holding a lock, deadlock or data corruption could result.
- **`LogicallyUninterruptiblePragma`**: Used in rare cases where uninterruptibility is guaranteed by external means (e.g., interrupts are disabled). Marks intent without generating code.

## Scheduler-Pump Daemon

A `scheduler-pump` daemon thread runs an infinite `Thread.yield()` loop at `MIN_PRIORITY`. Started from `VmIsolate.run()`, it ensures the scheduler remains active:

- `Thread.yield()` triggers a yieldpoint → `VmProcessor.reschedule` → `IRQManager.dispatchInterrupts`
- Without the pump, threads blocked on untimed waits (monitors/queues) would deadlock because pending device IRQs are never dispatched and timed waits never expire
- The kernel-mode idle thread cannot take yieldpoints (would crash via `yieldPointHandler_kernelCode`)

Previously started in `CommandShell.run()`, the pump was moved to `VmIsolate.run()` so it covers all user-mode entry paths (including the installer path via `org.jnode.install.Main`).

## Gotchas & Non-Obvious Behavior

- **Priority 0 is MAX**: JNode uses lower numbers for higher priority. Priority 0 (`Thread.MAX_PRIORITY`) is the highest. Priority 10 is the lowest. The idle thread runs at priority 10.
- **Idle thread starvation**: The idle thread only runs when the ready queue is empty. On a single-processor system, this means the idle thread loops when no other thread is runnable.
- **Yieldpoints are everywhere**: In normal compiled code, yieldpoints are injected at almost every branch. This makes the system highly cooperative — a busy-waiting loop will yield frequently. This is intentional and efficient for I/O-bound workloads.
- **Timer interrupt is broadcast**: `broadcastTimeSliceInterrupt()` sets `TSI_SWITCH_NEEDED` on every `VmProcessor`, not just the current one. This ensures all CPUs participate in preemption.
- **`@Uninterruptible` is an interface, not an annotation**: The `org.vmmagic.pragma.Uninterruptible` is a marker interface. The compiler recognizes it and skips yieldpoint injection. This is distinct from `org.jnode.annotation.Uninterruptible`, which is a source-level annotation for documentation.
- **Thread state is not a lock**: Setting a thread to `YIELDING` or `SUSPENDED` does not prevent a timer interrupt from setting `TSI_SWITCH_NEEDED`. The actual switch is deferred until `reschedule()` is called.
- **`yieldPoint()` is not a method call**: The assembly code `INT 0x30` is a software interrupt. The handler runs in kernel context before returning to Java. `Unsafe.yieldPoint()` is a native stub that triggers this interrupt.
- **Yieldpoint conditional placement**: Compiler inserts yieldpoints at method entries, loop headers, and back-edges. Conditional yieldpoints appear every ~1000 loop iterations to balance overhead vs responsiveness.
- **FPU/XMM lazy save/restore**: Floating-point state is saved/restored lazily to reduce context-switch overhead for threads that don't use the FPU.
- **Stack overflow detection**: Limited slots (256) before stack boundary; overflow handling requires careful assembly-level checks in `vm-ints.asm`.
- **A stopped thread must not be woken.** `stopping` is checked in `canBeScheduled()`; without it, popping a stopped thread from `sleepQueue` sets it `RUNNING` and resurrects it.
- **`reschedule()` may discard several popped threads.** It loop-pops until `wakeUpByScheduler()` returns true, so a non-runnable head does not become `nextThread`.
- **Lock order in `unregisterThread()` is `queueLock` → `allThreadsLock`.** Reversing it can deadlock with queue mutation.
- **Ctrl-C is a request, not a guarantee.** The message says "stop requested"; `Thread.stop()` may fail and the invoker reports "could not be stopped" instead of claiming success.
- **The Ctrl-C diagnostic has one destination.** On a text console `System.err` is the same console, so writing both would duplicate the message.
- **`stopping` is volatile.** The scheduler reads it from another thread; without `volatile` the check can be stale.
- **The `VmThread` is created eagerly in `Thread#init`.** Do not reintroduce lazy creation in `start0`: the idle thread would run at the default priority and starve the system.
- **`threadStatus` is a mirror, not the source of truth.** `VmThread.threadState` drives scheduling; `Thread.getState()` reads the mirrored field, which `setThreadState()` must keep in sync.
- **Stop request ≠ thread exit.** `onStopRequest()` must not clear the target's group/handler; only the dying thread's `onExit()` does real cleanup.

## Related Pages

- [[Architecture]] — High-level subsystem overview
- [[TSI]] — Thread Switch Indicator: atomic flags, assembly manipulation, state transitions
- [[VM-Magic]] — Unboxed types, @Uninterruptible pragma, Unsafe
- [[Core-Test-Suite]] — `VmThreadSchedulingTest` (7 tests) and the Ctrl-C invoker tests
- [[Async-Serial-Console-Writer]] — Bounded serial output that survives a stalled console
- [[Boot-Sequence]] — Where the scheduler is initialized at boot
- [[Memory-Management]] — Stack allocation for new threads
- [[Glossary]] — VmProcessor, VmThread definitions