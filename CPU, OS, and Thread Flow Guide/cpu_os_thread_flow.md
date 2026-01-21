# CPU, OS, and Thread Flow Guide

This is a step-by-step guide explaining how a CPU, Operating System (OS), threads, and processes work together, written in a clear, visual style.

---

## 1. Program Start
You run a program (for example `app.exe`).

```
You run program (app.exe)
        │
        ▼
```

## 2. OS Loads Program
The OS:
- Loads the program into RAM
- Creates a process
- Creates **one main thread automatically**

```
+--------------------+
|   OPERATING SYSTEM |
+--------------------+
        │
        ▼
+--------------------+
|     PROCESS        |
|  (memory space)    |
+--------------------+
```

## 3. Main Thread Starts
The main thread:
- Starts at `main()`
- Has **Program Counter (PC)**
- Has **Registers**
- Has **Stack**

```
        │
        ▼
+--------------------+
|  MAIN THREAD       |
|  PC → main()       |
|  Registers         |
+--------------------+
```

## 4. CPU Executes Thread
The CPU:
- Reads PC
- Fetches instruction
- Executes instruction
- Updates PC

```
        │
        ▼
+--------------------+
|        CPU         |
|  fetch → execute   |
+--------------------+
```

## 5. Creating Worker Threads
Inside `main()`:
```cpp
CreateThread(worker_function);
```
- OS creates a new thread
- Each thread has its own **PC**, **registers**, **stack**

```
        │
        ▼
+--------------------+
| Thread API call    |
| (CreateThread)    |
+--------------------+
        │
        ▼
+--------------------+
|  WORKER THREAD     |
|  PC → function()   |
|  Registers         |
+--------------------+
```

## 6. OS Scheduler
The OS scheduler decides:
- Which thread runs now
- Which CPU core to run it on

## 7. CPU Runs Threads
### On a single-core CPU:
```
Thread A → Thread B → Thread A → Thread C
```
(fast context switching)

### On multi-core CPU (e.g., 4 cores):
```
Core 1 → Thread A
Core 2 → Thread B
Core 3 → Thread C
Core 4 → Another thread
```
(True parallel execution)

## 8. CPU View
CPU sees only:
```
PC + Registers + Instructions
```
CPU does NOT see:
- Process names
- Thread names
- Source code

## 9. Key Concepts
- **Program Counter (PC)** → memory address of the next instruction to execute
- **Registers** → small, fast memory inside CPU holding current working data
- **Stack** → memory used for function calls and local variables
- **Thread** → an execution path inside a process
- **Process** → a program loaded into memory
- **Core** → independent CPU unit that executes threads

## 10. Summary Flow
```
Compiler → Machine Code (0s & 1s)
        │
OS creates Process & Main Thread
        │
Scheduler selects Thread
        │
CPU executes using PC + Registers
```

---

**Memorize this:**
> Compiler makes machine code → OS creates process & threads → Scheduler selects thread → CPU executes using PC and registers.

