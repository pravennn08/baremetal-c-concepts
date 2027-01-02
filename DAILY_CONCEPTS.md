# Daily Backend Concepts

One backend-engineering study prompt is published automatically each day. My notes and implementations are added manually.

<!-- daily-concept-date: 2026-09-01 -->
<!-- daily-concept-index: 1 -->
## 2026-09-01 — Memory Layout of a C Program

**Core question:** What lives in text, data, bss, heap, and stack?

**Things to check:**

- Where are global variables stored?
- What happens to uninitialized static variables?
- How does stack frame layout work?
- How to inspect memory segments at runtime?

**Exercise:** Write a program that prints the addresses of a local variable, a global variable, a static variable, and a dynamically allocated pointer. Map these to their segments.

**My notes:**

-

<!-- daily-concept-date: 2026-09-02 -->
<!-- daily-concept-index: 2 -->
## 2026-09-02 — Idempotency

**Core question:** Can this operation be safely repeated?

**Things to check:**

- What happens when a request is retried?
- Where should the idempotency key be stored?
- How long should the result be retained?
- Can concurrent duplicate requests race?

**Exercise:** Design an idempotent POST /payments endpoint with in-memory key storage and proper mutex locking in C.

**My notes:**

-

<!-- daily-concept-date: 2026-09-03 -->
<!-- daily-concept-index: 3 -->
## 2026-09-03 — Pointer Arithmetic and Array Decay

**Core question:** How do arrays differ from pointers in practice?

**Things to check:**

- When does an array decay to a pointer?
- What is sizeof(array) vs sizeof(pointer)?
- How does pointer arithmetic handle different types?
- What are the pitfalls of multi-dimensional arrays?

**Exercise:** Implement a function that sums a 2D matrix using both array indexing and pointer arithmetic. Compare assembly output.

**My notes:**

-

<!-- daily-concept-date: 2026-09-04 -->
<!-- daily-concept-index: 4 -->
## 2026-09-04 — The Volatile Keyword

**Core question:** When should variables be marked volatile?

**Things to check:**

- How does volatile prevent compiler optimizations?
- When is volatile needed for memory-mapped I/O?
- Does volatile make variables atomic?
- Common misconceptions about volatile

**Exercise:** Write a busy-wait loop that polls a hardware register (simulated with a pointer). Show the difference with and without volatile using compiler explorer.

**My notes:**

-

<!-- daily-concept-date: 2026-09-05 -->
<!-- daily-concept-index: 5 -->
## 2026-09-05 — Bit Manipulation and Bitfields

**Core question:** How to pack and unpack data efficiently?

**Things to check:**

- What are the bitwise operators and their pitfalls?
- When to use bitfields vs manual bit manipulation?
- How does endianness affect bit packing?
- What are the portability issues with bitfields?

**Exercise:** Implement a protocol header parser that extracts fields from a 32-bit word using both bitfields and shift/mask operations. Compare the generated assembly.

**My notes:**

-

<!-- daily-concept-date: 2026-09-06 -->
<!-- daily-concept-index: 6 -->
## 2026-09-06 — The Restrict Keyword

**Core question:** How does restrict enable compiler optimization?

**Things to check:**

- What aliasing assumptions does restrict make?
- When is it safe to use restrict?
- How does restrict interact with pointers to pointers?
- What's the performance impact in practice?

**Exercise:** Implement a vector addition function with and without restrict. Compare performance for large arrays.

**My notes:**

-

<!-- daily-concept-date: 2026-09-07 -->
<!-- daily-concept-index: 7 -->
## 2026-09-07 — Function Pointers and Callbacks

**Core question:** How to implement flexible, runtime-dynamic behavior?

**Things to check:**

- What's the syntax for declaring function pointers?
- How to create arrays of function pointers?
- What are the security implications of function pointers?
- How to pass context to callbacks?

**Exercise:** Implement a generic sorting function that accepts a comparison function pointer. Sort an array of structs by different fields.

**My notes:**

-

<!-- daily-concept-date: 2026-09-08 -->
<!-- daily-concept-index: 8 -->
## 2026-09-08 — Static and Dynamic Linking

**Core question:** What happens between compilation and execution?

**Things to check:**

- How do static libraries differ from shared libraries?
- What is the role of the dynamic linker?
- How to handle symbol resolution conflicts?
- How to create and use a shared library in C?

**Exercise:** Create a static library and a shared library from the same source. Build executables linking each and compare their sizes and behavior.

**My notes:**

-

<!-- daily-concept-date: 2026-09-09 -->
<!-- daily-concept-index: 9 -->
## 2026-09-09 — Signal Handling

**Core question:** How to handle asynchronous events gracefully?

**Things to check:**

- Which signals can be caught and which cannot?
- What functions are async-signal-safe?
- How to avoid race conditions in signal handlers?
- What is the difference between signal and sigaction?

**Exercise:** Write a program that catches SIGINT, prints a message, and continues. Then add a SIGALRM handler that sets a flag polled in the main loop.

**My notes:**

-

<!-- daily-concept-date: 2026-09-10 -->
<!-- daily-concept-index: 10 -->
## 2026-09-10 — File Descriptors and I/O

**Core question:** How does the kernel manage open files?

**Things to check:**

- What's the difference between buffered and unbuffered I/O?
- How do dup, dup2, and fcntl work?
- What are the file descriptor flags?
- How to implement non-blocking I/O?

**Exercise:** Implement a simple program that reads from stdin, writes to stdout, and handles redirection. Then add a custom file copy function using read/write with various buffer sizes.

**My notes:**

-

<!-- daily-concept-date: 2026-09-11 -->
<!-- daily-concept-index: 11 -->
## 2026-09-11 — Process Creation and Fork

**Core question:** What exactly happens when fork is called?

**Things to check:**

- What is copy-on-write and why does it matter?
- How to avoid zombie processes?
- What is the difference between fork, vfork, and clone?
- How to share file descriptors between processes?

**Exercise:** Write a program that forks a child process. The parent waits for the child, which executes a different code path. Add pipes for inter-process communication.

**My notes:**

-

<!-- daily-concept-date: 2026-09-12 -->
<!-- daily-concept-index: 12 -->
## 2026-09-12 — Pipes and FIFOs

**Core question:** How to communicate between related and unrelated processes?

**Things to check:**

- What are the differences between anonymous pipes and named pipes?
- How to handle blocking vs non-blocking reads/writes?
- What happens when a pipe is closed?
- How to multiplex multiple pipes?

**Exercise:** Implement a simple shell pipeline: cmd1 | cmd2 | cmd3. Use fork, dup2, and pipe to connect stdin/stdout between processes.

**My notes:**

-

<!-- daily-concept-date: 2026-09-13 -->
<!-- daily-concept-index: 13 -->
## 2026-09-13 — Shared Memory

**Core question:** How to share memory between processes efficiently?

**Things to check:**

- What are POSIX shared memory vs System V?
- How to synchronize access to shared memory?
- What happens to shared memory when processes exit?
- How to map files into memory with mmap?

**Exercise:** Implement a producer-consumer pattern using POSIX shared memory with a mutex and condition variable stored in the shared segment.

**My notes:**

-

<!-- daily-concept-date: 2026-09-14 -->
<!-- daily-concept-index: 14 -->
## 2026-09-14 — Message Queues

**Core question:** How to send structured messages between processes?

**Things to check:**

- What are the advantages over pipes?
- How to handle message priorities?
- What are the capacity limits?
- How to choose between System V and POSIX message queues?

**Exercise:** Create a simple chat program where multiple clients send messages to a server using POSIX message queues with message priorities.

**My notes:**

-

<!-- daily-concept-date: 2026-09-15 -->
<!-- daily-concept-index: 15 -->
## 2026-09-15 — Threads and Pthreads

**Core question:** What's the difference between processes and threads?

**Things to check:**

- How to create and join threads?
- What thread attributes are configurable?
- How to pass data to threads safely?
- What are the stack size considerations?

**Exercise:** Write a multi-threaded program that calculates the sum of an array using multiple threads. Each thread processes a chunk of the array. Compare performance with process-based version.

**My notes:**

-

<!-- daily-concept-date: 2026-09-16 -->
<!-- daily-concept-index: 16 -->
## 2026-09-16 — Mutexes and Condition Variables

**Core question:** How to synchronize thread access to shared resources?

**Things to check:**

- What is the difference between mutex and spinlock?
- How to avoid deadlock?
- What is the condition variable pattern?
- What are the pthread mutex attributes?

**Exercise:** Implement a thread-safe queue with mutexes and condition variables. Include proper handling of spurious wakeups.

**My notes:**

-

<!-- daily-concept-date: 2026-09-17 -->
<!-- daily-concept-index: 17 -->
## 2026-09-17 — Atomic Operations

**Core question:** When are atomic operations necessary and sufficient?

**Things to check:**

- What operations can be made atomic in C?
- How to use C11 atomics?
- What are memory barriers and when are they needed?
- What is the difference between atomic and volatile?

**Exercise:** Implement a lock-free counter using C11 atomic operations. Compare with a mutex-protected counter in a multi-threaded benchmark.

**My notes:**

-

<!-- daily-concept-date: 2026-09-18 -->
<!-- daily-concept-index: 18 -->
## 2026-09-18 — Thread-Specific Storage

**Core question:** How to maintain per-thread state?

**Things to check:**

- How to use pthread_key_t and pthread_setspecific?
- What happens to thread-local data on thread exit?
- When to use __thread or thread_local?
- How to cleanup thread-local storage?

**Exercise:** Create a thread-safe logging system where each thread maintains its own log buffer using thread-specific storage, flushing on completion.

**My notes:**

-

<!-- daily-concept-date: 2026-09-19 -->
<!-- daily-concept-index: 19 -->
## 2026-09-19 — Non-Blocking I/O and Select

**Core question:** How to monitor multiple file descriptors?

**Things to check:**

- How to set non-blocking mode on file descriptors?
- What are the limitations of select?
- How to handle EAGAIN and EWOULDBLOCK?
- What is the difference between select, poll, and epoll?

**Exercise:** Implement a simple TCP server that handles multiple clients using select. Handle read/write events without blocking.

**My notes:**

-

<!-- daily-concept-date: 2026-09-20 -->
<!-- daily-concept-index: 20 -->
## 2026-09-20 — Epoll and Event-Driven Programming

**Core question:** How to handle thousands of connections efficiently?

**Things to check:**

- What are edge-triggered vs level-triggered events?
- How to use epoll_create, epoll_ctl, and epoll_wait?
- How to manage connection state in event loops?
- What are the performance advantages of epoll?

**Exercise:** Write an echo server using epoll that handles many concurrent connections. Include proper handling of partial reads/writes.

**My notes:**

-

<!-- daily-concept-date: 2026-09-21 -->
<!-- daily-concept-index: 21 -->
## 2026-09-21 — TCP Socket Programming

**Core question:** How to establish reliable network connections?

**Things to check:**

- What is the TCP three-way handshake?
- How to handle connection establishment failures?
- What are socket options and when to use them?
- How to handle TCP_NODELAY and Nagle's algorithm?

**Exercise:** Implement a TCP client-server application where the server echoes back a message. Handle connection resets, timeouts, and partial sends gracefully.

**My notes:**

-

<!-- daily-concept-date: 2026-09-22 -->
<!-- daily-concept-index: 22 -->
## 2026-09-22 — UDP and Datagram Sockets

**Core question:** How to handle connectionless, unreliable communication?

**Things to check:**

- What are the differences between TCP and UDP?
- How to handle packet loss and reordering?
- How to implement reliability on top of UDP?
- When is UDP preferred over TCP?

**Exercise:** Implement a UDP-based file transfer protocol with retransmission and acknowledgments. Handle packet loss simulation.

**My notes:**

-

<!-- daily-concept-date: 2026-09-23 -->
<!-- daily-concept-index: 23 -->
## 2026-09-23 — Unix Domain Sockets

**Core question:** How to communicate between processes on the same host?

**Things to check:**

- What are the performance advantages?
- How to pass file descriptors over Unix sockets?
- What are the security implications?
- How to use SOCK_SEQPACKET?

**Exercise:** Implement a privileged daemon that receives file descriptors over Unix domain sockets from unprivileged clients and performs operations on them.

**My notes:**

-

<!-- daily-concept-date: 2026-09-24 -->
<!-- daily-concept-index: 24 -->
## 2026-09-24 — Timer Management

**Core question:** How to implement timeouts and periodic tasks?

**Things to check:**

- How to use timerfd_create?
- What are the differences between settimer and timer_create?
- How to implement a timing wheel?
- How to handle system time changes?

**Exercise:** Implement a connection timeout system for a network server using a timer wheel. Each connection times out after N seconds of inactivity.

**My notes:**

-

<!-- daily-concept-date: 2026-09-25 -->
<!-- daily-concept-index: 25 -->
## 2026-09-25 — Memory Pool Allocation

**Core question:** How to manage memory efficiently for high-performance applications?

**Things to check:**

- What are the advantages over malloc/free?
- How to implement a slab allocator?
- How to handle variable-size allocations?
- How to avoid fragmentation?

**Exercise:** Implement a fixed-size memory pool that allocates and frees blocks efficiently. Include thread-safety and demonstrate reuse patterns.

**My notes:**

-

<!-- daily-concept-date: 2026-09-26 -->
<!-- daily-concept-index: 26 -->
## 2026-09-26 — Cache and Alignment

**Core question:** How does memory layout affect performance?

**Things to check:**

- What is cache line size and why does it matter?
- How to align structures for cache efficiency?
- What is false sharing and how to avoid it?
- How to use __attribute__((aligned))?

**Exercise:** Write a benchmark that compares performance of an array of structs where fields are ordered for cache efficiency vs poorly ordered. Measure cache misses.

**My notes:**

-

<!-- daily-concept-date: 2026-09-27 -->
<!-- daily-concept-index: 27 -->
## 2026-09-27 — Endianness and Serialization

**Core question:** How to exchange data between systems with different architectures?

**Things to check:**

- How to detect endianness at runtime?
- What are network byte order functions?
- How to design a portable serialization format?
- How to handle floating-point serialization?

**Exercise:** Implement a serializer that converts a struct containing integers, floats, and strings to a byte stream and back, handling endianness conversion.

**My notes:**

-

<!-- daily-concept-date: 2026-09-28 -->
<!-- daily-concept-index: 28 -->
## 2026-09-28 — Error Handling Patterns

**Core question:** How to design robust error handling?

**Things to check:**

- What are the tradeoffs of return codes vs errno?
- How to use setjmp/longjmp for exception-like handling?
- How to propagate errors up the call stack?
- How to handle cleanup on error paths?

**Exercise:** Design an error handling system for a library that uses error codes, provides error strings, and automatically cleans up resources on failure using goto patterns.

**My notes:**

-

<!-- daily-concept-date: 2026-09-29 -->
<!-- daily-concept-index: 29 -->
## 2026-09-29 — Preprocessor and Build Systems

**Core question:** How to manage compile-time configuration?

**Things to check:**

- What's the difference between #define and const?
- How to use #ifdef for platform-specific code?
- What are common pitfalls with macros?
- How to use X macros for code generation?

**Exercise:** Write a program that uses X macros to generate both an enum and a string array mapping, ensuring they stay in sync.

**My notes:**

-

<!-- daily-concept-date: 2026-09-30 -->
<!-- daily-concept-index: 30 -->
## 2026-09-30 — GDB and Debugging Techniques

**Core question:** How to effectively debug C programs?

**Things to check:**

- How to set breakpoints and watchpoints?
- How to examine memory and registers?
- How to debug multi-threaded programs?
- How to attach to a running process?

**Exercise:** Debug a program with a memory leak, a buffer overflow, and a race condition. Find and fix all issues using GDB and other tools.

**My notes:**

-

<!-- daily-concept-date: 2026-10-01 -->
<!-- daily-concept-index: 31 -->
## 2026-10-01 — Valgrind and Memory Profiling

**Core question:** How to detect memory leaks and errors?

**Things to check:**

- What are the different Valgrind tools?
- How to interpret Memcheck output?
- How to use Callgrind for performance analysis?
- How to use memory checkers in CI pipelines?

**Exercise:** Analyze a buggy program with Valgrind. Identify and fix all memory errors: leaks, invalid reads/writes, use-after-free, and double frees.

**My notes:**

-

<!-- daily-concept-date: 2026-10-02 -->
<!-- daily-concept-index: 32 -->
## 2026-10-02 — Inlining and Compiler Optimizations

**Core question:** How does the compiler optimize C code?

**Things to check:**

- What is function inlining and when does it happen?
- What are the -O flags and their effects?
- How to use __attribute__((always_inline))?
- How to read compiler-generated assembly?

**Exercise:** Write a small computation-intensive function. Examine the generated assembly with different optimization levels. Use the function attribute to force inlining.

**My notes:**

-

<!-- daily-concept-date: 2026-10-03 -->
<!-- daily-concept-index: 33 -->
## 2026-10-03 — The C Standard Library

**Core question:** What parts of the standard library are safe and efficient?

**Things to check:**

- What are the unsafe functions and their replacements?
- How to use snprintf safely?
- When to use strtok vs strtok_r?
- What are the limitations of standard I/O?

**Exercise:** Write a simple CSV parser that reads a file, splits lines, and extracts fields. Use only standard library functions and ensure no buffer overflows.

**My notes:**

-

<!-- daily-concept-date: 2026-10-04 -->
<!-- daily-concept-index: 34 -->
## 2026-10-04 — Floating-Point Arithmetic

**Core question:** How to handle floating-point operations correctly?

**Things to check:**

- What is the IEEE-754 representation?
- How to compare floats safely?
- What are the pitfalls of floating-point accumulation?
- How to use fenv.h for rounding control?

**Exercise:** Implement a function that calculates the standard deviation of an array. Discuss numerical stability and compare different algorithms.

**My notes:**

-

<!-- daily-concept-date: 2026-10-05 -->
<!-- daily-concept-index: 35 -->
## 2026-10-05 — Random Number Generation

**Core question:** How to generate cryptographically secure random numbers?

**Things to check:**

- What is the difference between PRNG and CSPRNG?
- How to seed a PRNG properly?
- How to use /dev/urandom?
- What are the pitfalls of rand()?

**Exercise:** Implement a random password generator that uses getrandom(2) for seed and a high-quality PRNG. Discuss security considerations.

**My notes:**

-

<!-- daily-concept-date: 2026-10-06 -->
<!-- daily-concept-index: 36 -->
## 2026-10-06 — String Manipulation and Encoding

**Core question:** How to handle text in C safely and efficiently?

**Things to check:**

- What's the difference between ASCII, UTF-8, and wchar_t?
- How to validate UTF-8 input?
- What are the pitfalls of strlen and strcpy?
- How to create efficient string builders?

**Exercise:** Implement a UTF-8 string validation function. Then implement a function that converts UTF-8 to UTF-32 and back.

**My notes:**

-

<!-- daily-concept-date: 2026-10-07 -->
<!-- daily-concept-index: 37 -->
## 2026-10-07 — Date and Time Handling

**Core question:** How to handle time correctly across timezones?

**Things to check:**

- What is the difference between time_t and struct tm?
- How to handle timezone conversions?
- What are the leap second issues?
- How to measure elapsed time with clock_gettime?

**Exercise:** Implement a function that calculates the time difference between two timezones on a specific date. Handle daylight saving transitions.

**My notes:**

-

<!-- daily-concept-date: 2026-10-08 -->
<!-- daily-concept-index: 38 -->
## 2026-10-08 — Environment Variables and Configuration

**Core question:** How to securely manage configuration in C programs?

**Things to check:**

- How to read environment variables safely?
- What are the security implications?
- How to parse configuration files?
- How to set environment variables for child processes?

**Exercise:** Write a program that reads configuration from environment variables and a .conf file. Handle default values and override precedence.

**My notes:**

-

<!-- daily-concept-date: 2026-10-09 -->
<!-- daily-concept-index: 39 -->
## 2026-10-09 — Command Line Argument Parsing

**Core question:** How to build robust CLI interfaces?

**Things to check:**

- What's the difference between getopt and getopt_long?
- How to handle optional arguments?
- How to implement subcommands?
- How to display help text properly?

**Exercise:** Implement a CLI tool with subcommands (like git). Use getopt_long for options and handle --help and --version flags.

**My notes:**

-

<!-- daily-concept-date: 2026-10-10 -->
<!-- daily-concept-index: 40 -->
## 2026-10-10 — Wildcard Expansion and Globbing

**Core question:** How to handle file patterns like *.c?

**Things to check:**

- How to use glob() from glob.h?
- What's the difference between shell and system globbing?
- How to handle recursive glob patterns?
- How to expand ~ in paths?

**Exercise:** Implement a program that takes a glob pattern and processes all matching files. Handle common shell expansions.

**My notes:**

-

<!-- daily-concept-date: 2026-10-11 -->
<!-- daily-concept-index: 41 -->
## 2026-10-11 — File Locking

**Core question:** How to coordinate access to files?

**Things to check:**

- What's the difference between fcntl, flock, and lockf?
- How to handle mandatory vs advisory locking?
- What are deadlocks and how to avoid them?
- How to lock ranges within a file?

**Exercise:** Implement a simple database with record-level locking where each record can be locked independently.

**My notes:**

-

<!-- daily-concept-date: 2026-10-12 -->
<!-- daily-concept-index: 42 -->
## 2026-10-12 — Memory Protection and mprotect

**Core question:** How to control memory access permissions?

**Things to check:**

- How to use mprotect to change page permissions?
- How to catch segmentation faults?
- What is the guard page technique?
- How to implement stack overflow detection?

**Exercise:** Use mprotect to create a protected memory region. Install a signal handler for SIGSEGV and handle the fault gracefully.

**My notes:**

-

<!-- daily-concept-date: 2026-10-13 -->
<!-- daily-concept-index: 43 -->
## 2026-10-13 — Allocator Design

**Core question:** How to design your own malloc implementation?

**Things to check:**

- What are the data structures for free lists?
- How to handle fragmentation?
- How to implement a best-fit allocator?
- How to interact with the OS using sbrk and mmap?

**Exercise:** Implement your own malloc, free, and realloc using a linked list of free blocks. Handle coalescing of adjacent free blocks.

**My notes:**

-

<!-- daily-concept-date: 2026-10-14 -->
<!-- daily-concept-index: 44 -->
## 2026-10-14 — Stack vs Heap Allocation

**Core question:** When should you use stack vs heap allocation?

**Things to check:**

- What is the typical stack size limit?
- How to detect stack overflow?
- What are the benefits of alloca?
- How to use variable-length arrays safely?

**Exercise:** Compare the performance of allocating a large array on the stack vs heap. Discuss when to use each approach.

**My notes:**

-

<!-- daily-concept-date: 2026-10-15 -->
<!-- daily-concept-index: 45 -->
## 2026-10-15 — Integer Overflow and Undefined Behavior

**Core question:** How to detect and prevent integer overflows?

**Things to check:**

- What operations cause undefined behavior?
- How to check for overflow before operations?
- What are the compiler's overflow optimization implications?
- How to use __builtin_add_overflow?

**Exercise:** Implement safe addition, subtraction, and multiplication functions that return error on overflow. Use compiler builtins when available.

**My notes:**

-

<!-- daily-concept-date: 2026-10-16 -->
<!-- daily-concept-index: 46 -->
## 2026-10-16 — Inline Assembly

**Core question:** When and how to use assembly in C programs?

**Things to check:**

- What is the GCC extended asm syntax?
- How to specify input/output operands?
- What are clobbered registers?
- When is inline assembly necessary?

**Exercise:** Write an inline assembly function that reads the CPU timestamp counter (RDTSC) and a CPUID instruction. Compare with compiler intrinsics.

**My notes:**

-

<!-- daily-concept-date: 2026-10-17 -->
<!-- daily-concept-index: 47 -->
## 2026-10-17 — SIMD and Vectorization

**Core question:** How to leverage CPU vector instructions?

**Things to check:**

- What are SSE, AVX, and NEON?
- How to use compiler auto-vectorization?
- What are intrinsics vs inline assembly?
- How to align data for SIMD?

**Exercise:** Implement a dot product using SSE intrinsics. Compare performance with scalar code and auto-vectorized code.

**My notes:**

-

<!-- daily-concept-date: 2026-10-18 -->
<!-- daily-concept-index: 48 -->
## 2026-10-18 — Endianness and Binary Formats

**Core question:** How to read and write portable binary formats?

**Things to check:**

- What's the difference between big-endian and little-endian?
- How to detect endianness at runtime?
- What are the standard binary formats (ELF, PE, Mach-O)?
- How to parse ELF headers?

**Exercise:** Write a simple ELF parser that reads an ELF file and prints its header, section headers, and program headers.

**My notes:**

-

<!-- daily-concept-date: 2026-10-19 -->
<!-- daily-concept-index: 49 -->
## 2026-10-19 — Pseudo-Terminals and Process Control

**Core question:** How to create interactive terminal sessions?

**Things to check:**

- What is a pseudo-terminal (pty)?
- How to use forkpty and openpty?
- How to handle terminal signaling?
- How to implement a terminal emulator?

**Exercise:** Implement a simple terminal multiplexer using pseudo-terminals. Connect to a shell process and handle input/output.

**My notes:**

-

<!-- daily-concept-date: 2026-10-20 -->
<!-- daily-concept-index: 50 -->
## 2026-10-20 — Daemon Processes

**Core question:** How to create well-behaved background services?

**Things to check:**

- What are the steps to daemonize a process?
- How to handle file descriptors in a daemon?
- What is the double-fork technique?
- How to use systemd for service management?

**Exercise:** Write a daemon that writes to a log file. Ensure it handles SIGHUP to reopen log files and SIGTERM to exit cleanly.

**My notes:**

-

<!-- daily-concept-date: 2026-10-21 -->
<!-- daily-concept-index: 51 -->
## 2026-10-21 — Capabilities and Privilege Separation

**Core question:** How to implement least privilege principles?

**Things to check:**

- What are Linux capabilities?
- How to drop privileges using setuid and setcap?
- What is privilege separation?
- How to use chroot or namespaces?

**Exercise:** Write a network service that binds to a privileged port and then drops privileges to a non-privileged user while maintaining network access.

**My notes:**

-

<!-- daily-concept-date: 2026-10-22 -->
<!-- daily-concept-index: 52 -->
## 2026-10-22 — System Calls: The Kernel Interface

**Core question:** What happens when you call read or write?

**Things to check:**

- What is the system call number?
- What are the return codes and errno?
- What is the performance cost of a system call?
- How to use syscall() directly?

**Exercise:** Implement your own getpid() wrapper using syscall(). Trace system call usage with strace.

**My notes:**

-

<!-- daily-concept-date: 2026-10-23 -->
<!-- daily-concept-index: 53 -->
## 2026-10-23 — Dynamic Library Loading

**Core question:** How to load libraries at runtime?

**Things to check:**

- How to use dlopen, dlsym, and dlclose?
- What are the RTLD_* flags?
- How to handle symbol conflicts?
- How to implement plugins?

**Exercise:** Implement a plugin system where plugins are loaded from .so files at runtime. Each plugin registers a function to be called.

**My notes:**

-

<!-- daily-concept-date: 2026-10-24 -->
<!-- daily-concept-index: 54 -->
## 2026-10-24 — Fork and Exec Patterns

**Core question:** How to replace the current process image?

**Things to check:**

- What's the difference between execlp, execvp, execve?
- How to pass environment variables?
- What happens to open file descriptors?
- How to handle exec failures?

**Exercise:** Write a program that forks and executes child processes. Handle all exec failure cases and preserve file descriptors.

**My notes:**

-

<!-- daily-concept-date: 2026-10-25 -->
<!-- daily-concept-index: 55 -->
## 2026-10-25 — Signals and Real-time Signals

**Core question:** How to use signals for IPC?

**Things to check:**

- What are real-time signals (SIGRTMIN+)
- How to queue signals?
- How to attach data to signals?
- What are the limitations of traditional signals?

**Exercise:** Implement a real-time signal-based IPC mechanism where a process sends signals with payload data to another process.

**My notes:**

-

<!-- daily-concept-date: 2026-10-26 -->
<!-- daily-concept-index: 56 -->
## 2026-10-26 — Thread Cancellation

**Core question:** How to safely terminate a thread?

**Things to check:**

- What is pthread_cancel?
- How to use cancellation points?
- What are cleanup handlers?
- How to avoid resource leaks?

**Exercise:** Create a thread that performs a long operation. Cancel it safely and ensure all resources are freed using pthread_cleanup_push/pop.

**My notes:**

-

<!-- daily-concept-date: 2026-10-27 -->
<!-- daily-concept-index: 57 -->
## 2026-10-27 — Thread Pools

**Core question:** How to manage a pool of worker threads?

**Things to check:**

- What is the worker thread pattern?
- How to submit tasks and get results?
- How to handle dynamic task prioritization?
- How to scale thread count?

**Exercise:** Implement a thread pool with a queue of tasks. Tasks are functions with arguments. Handle task submission and completion.

**My notes:**

-

<!-- daily-concept-date: 2026-10-28 -->
<!-- daily-concept-index: 58 -->
## 2026-10-28 — Read-Write Locks

**Core question:** How to allow concurrent reads but exclusive writes?

**Things to check:**

- What is the reader-writer lock pattern?
- How to use pthread_rwlock_*?
- What are the starvation concerns?
- How to upgrade from read to write lock?

**Exercise:** Implement a thread-safe cache using a read-write lock. Multiple threads can read, but writes are exclusive.

**My notes:**

-

<!-- daily-concept-date: 2026-10-29 -->
<!-- daily-concept-index: 59 -->
## 2026-10-29 — Spinlocks and Busy Waiting

**Core question:** When is busy waiting appropriate?

**Things to check:**

- What's the difference between spinlock and mutex?
- When does spinning beat context switching?
- How to implement a spinlock using atomic operations?
- What's the CPU cache impact?

**Exercise:** Implement a spinlock using C11 atomics. Compare performance with mutex for very short critical sections.

**My notes:**

-

<!-- daily-concept-date: 2026-10-30 -->
<!-- daily-concept-index: 60 -->
## 2026-10-30 — Barriers and Synchronization Patterns

**Core question:** How to synchronize groups of threads?

**Things to check:**

- What is a pthread_barrier?
- How to implement a custom barrier?
- What are the phase synchronization patterns?
- How to use barrier in iterative algorithms?

**Exercise:** Implement a parallel reduction algorithm that uses a barrier to synchronize threads after each reduction step.

**My notes:**

-

<!-- daily-concept-date: 2026-10-31 -->
<!-- daily-concept-index: 61 -->
## 2026-10-31 — Lock-Free Data Structures

**Core question:** How to implement data structures without locks?

**Things to check:**

- What are Compare-And-Swap (CAS) operations?
- What is ABA problem and how to solve it?
- How to implement a lock-free stack?
- What are the benefits and limitations?

**Exercise:** Implement a lock-free stack using atomic compare-and-exchange. Handle ABA problem with versioning.

**My notes:**

-

<!-- daily-concept-date: 2026-11-01 -->
<!-- daily-concept-index: 62 -->
## 2026-11-01 — Memory Barriers and Ordering

**Core question:** How does memory reordering affect concurrency?

**Things to check:**

- What are the different memory orderings?
- How to use memory barriers in practice?
- How to implement double-checked locking?
- What are the hardware-specific considerations?

**Exercise:** Implement a thread-safe singleton using atomic operations and proper memory barriers. Explain the ordering requirements.

**My notes:**

-

<!-- daily-concept-date: 2026-11-02 -->
<!-- daily-concept-index: 63 -->
## 2026-11-02 — Processor Affinity

**Core question:** How to bind threads to specific CPU cores?

**Things to check:**

- How to use pthread_setaffinity_np?
- How to get CPU topology?
- What are NUMA considerations?
- How to optimize for cache locality?

**Exercise:** Write a program that detects the CPU topology (cores, sockets, NUMA nodes) and pins worker threads to specific cores.

**My notes:**

-

<!-- daily-concept-date: 2026-11-03 -->
<!-- daily-concept-index: 64 -->
## 2026-11-03 — Asynchronous I/O (AIO)

**Core question:** How to perform I/O without blocking?

**Things to check:**

- What is POSIX AIO?
- How to use aio_read and aio_write?
- How to wait for AIO completion?
- What are the performance characteristics?

**Exercise:** Implement a file copy utility using POSIX AIO with multiple concurrent I/O operations.

**My notes:**

-

<!-- daily-concept-date: 2026-11-04 -->
<!-- daily-concept-index: 65 -->
## 2026-11-04 — The io_uring Interface

**Core question:** How to achieve high-performance I/O on Linux?

**Things to check:**

- What is the io_uring submission/completion model?
- How to use io_uring for file I/O?
- How to handle multiple operations per submission?
- What are the performance benefits?

**Exercise:** Write a file server using io_uring that handles concurrent read/write requests. Compare performance with epoll-based server.

**My notes:**

-

<!-- daily-concept-date: 2026-11-05 -->
<!-- daily-concept-index: 66 -->
## 2026-11-05 — Networking: TCP vs UDP Performance

**Core question:** How to choose the right transport protocol?

**Things to check:**

- What are the performance characteristics?
- How to use TCP_CORK and MSG_MORE?
- How to implement UDP reliability?
- What is TCP offload?

**Exercise:** Benchmark message throughput for TCP and UDP. Implement a simple reliable protocol over UDP with ACKs and retries.

**My notes:**

-

<!-- daily-concept-date: 2026-11-06 -->
<!-- daily-concept-index: 67 -->
## 2026-11-06 — DNS Resolution

**Core question:** How to resolve hostnames to IP addresses?

**Things to check:**

- What is the difference between gethostbyname and getaddrinfo?
- How to handle DNS timeouts?
- How to implement asynchronous DNS?
- What are the caching implications?

**Exercise:** Implement a DNS resolver that can resolve hostnames asynchronously using getaddrinfo with a timeout.

**My notes:**

-

<!-- daily-concept-date: 2026-11-07 -->
<!-- daily-concept-index: 68 -->
## 2026-11-07 — SSL/TLS with OpenSSL

**Core question:** How to secure network communications?

**Things to check:**

- What is the TLS handshake?
- How to use SSL_read and SSL_write?
- How to handle certificate validation?
- What are the performance considerations?

**Exercise:** Implement a simple HTTPS client that makes a request to a server, validates the certificate, and processes the response.

**My notes:**

-

<!-- daily-concept-date: 2026-11-08 -->
<!-- daily-concept-index: 69 -->
## 2026-11-08 — Sockets and Non-Blocking Patterns

**Core question:** How to structure non-blocking network servers?

**Things to check:**

- How to combine non-blocking sockets with epoll?
- How to handle EAGAIN and EWOULDBLOCK?
- How to implement a state machine for connections?
- How to handle timeouts?

**Exercise:** Implement a non-blocking HTTP server using epoll. Handle partial reads/writes and manage connection state.

**My notes:**

-

<!-- daily-concept-date: 2026-11-09 -->
<!-- daily-concept-index: 70 -->
## 2026-11-09 — Protocol Buffers

**Core question:** How to design efficient binary protocols?

**Things to check:**

- What is Protobuf serialization format?
- How to use varint encoding?
- What are the field types and tags?
- How to handle protocol evolution?

**Exercise:** Design a simple binary protocol that serializes key-value pairs with varint length prefixes. Implement a reader and writer.

**My notes:**

-

<!-- daily-concept-date: 2026-11-10 -->
<!-- daily-concept-index: 71 -->
## 2026-11-10 — Circular Buffers

**Core question:** How to efficiently buffer streaming data?

**Things to check:**

- What is the producer-consumer buffer pattern?
- How to implement a lock-free circular buffer?
- How to handle overflow and underflow?
- How to use memory-mapped circular buffers?

**Exercise:** Implement a lock-free circular buffer for a producer-consumer pattern using atomic head and tail pointers.

**My notes:**

-

<!-- daily-concept-date: 2026-11-11 -->
<!-- daily-concept-index: 72 -->
## 2026-11-11 — State Machines in C

**Core question:** How to model stateful protocols clearly?

**Things to check:**

- What are the different state machine patterns?
- How to use function pointers for state transitions?
- How to handle events and timeouts?
- How to test state machines?

**Exercise:** Implement a TCP connection state machine (CLOSED, LISTEN, SYN_SENT, SYN_RCVD, ESTABLISHED) with event handlers.

**My notes:**

-

<!-- daily-concept-date: 2026-11-12 -->
<!-- daily-concept-index: 73 -->
## 2026-11-12 — Finite State Machines and Tables

**Core question:** How to implement efficient state transitions?

**Things to check:**

- How to use state transition tables?
- What are the benefits over if/switch?
- How to handle nested states?
- How to generate code from state diagrams?

**Exercise:** Implement a parser for a simple protocol using a state transition table (2D array of next states and actions).

**My notes:**

-

<!-- daily-concept-date: 2026-11-13 -->
<!-- daily-concept-index: 74 -->
## 2026-11-13 — Code Generation and Preprocessing

**Core question:** How to generate boilerplate code automatically?

**Things to check:**

- How to use the C preprocessor for code generation?
- What are X macros and their variations?
- How to use external code generators?
- How to handle conditional compilation?

**Exercise:** Use X macros to generate: an enum, a string array, and a function to parse strings to enums. Keep all definitions in sync.

**My notes:**

-

<!-- daily-concept-date: 2026-11-14 -->
<!-- daily-concept-index: 75 -->
## 2026-11-14 — Unit Testing in C

**Core question:** How to write testable C code?

**Things to check:**

- What are the popular C testing frameworks?
- How to mock dependencies?
- How to test static functions?
- How to measure test coverage?

**Exercise:** Write a test suite for a string library using a testing framework. Include tests for edge cases and memory leaks.

**My notes:**

-

<!-- daily-concept-date: 2026-11-15 -->
<!-- daily-concept-index: 76 -->
## 2026-11-15 — Fuzzing C Programs

**Core question:** How to find bugs through automated testing?

**Things to check:**

- What is fuzzing and how does it work?
- How to use American Fuzzy Lop (AFL)?
- How to write a fuzz target?
- How to reproduce and fix crashes?

**Exercise:** Write a fuzz target for a parser function and run it with AFL. Fix any crashes found.

**My notes:**

-

<!-- daily-concept-date: 2026-11-16 -->
<!-- daily-concept-index: 77 -->
## 2026-11-16 — AddressSanitizer and UndefinedBehaviorSanitizer

**Core question:** How to find memory errors at runtime?

**Things to check:**

- How to enable sanitizers in GCC/Clang?
- What types of bugs does ASan catch?
- How to interpret sanitizer output?
- How to use UBSan for undefined behavior?

**Exercise:** Compile a buggy program with AddressSanitizer and UBSan. Fix all detected issues including buffer overflows and signed integer overflows.

**My notes:**

-

<!-- daily-concept-date: 2026-11-17 -->
<!-- daily-concept-index: 78 -->
## 2026-11-17 — Coverage Analysis

**Core question:** How to measure code coverage?

**Things to check:**

- How to use gcov and lcov?
- What are the different coverage types?
- How to get coverage reports?
- How to improve test coverage?

**Exercise:** Run tests with coverage enabled. Analyze the coverage report and identify untested code paths. Write additional tests.

**My notes:**

-

<!-- daily-concept-date: 2026-11-18 -->
<!-- daily-concept-index: 79 -->
## 2026-11-18 — Symbol Tables and Debug Information

**Core question:** How to preserve and use debugging symbols?

**Things to check:**

- What is DWARF debug information?
- How to compile with debug symbols?
- How to strip binaries for release?
- How to use debug info with GDB?

**Exercise:** Compile a program with and without debug symbols. Compare sizes. Write a script to extract function names from the debug info.

**My notes:**

-

<!-- daily-concept-date: 2026-11-19 -->
<!-- daily-concept-index: 80 -->
## 2026-11-19 — Static Analysis with Clang

**Core question:** How to find bugs without running the program?

**Things to check:**

- What are the common static analyzers?
- How to use clang-tidy?
- What are the false positive handling strategies?
- How to integrate static analysis in CI?

**Exercise:** Set up clang-tidy for a project. Fix all warnings and add comments for suppressed false positives.

**My notes:**

-

<!-- daily-concept-date: 2026-11-20 -->
<!-- daily-concept-index: 81 -->
## 2026-11-20 — String Handling in C

**Core question:** How to avoid common string pitfalls?

**Things to check:**

- What are the secure alternatives to strcpy?
- How to build strings efficiently?
- How to handle Unicode?
- How to use strlcpy and strlcat?

**Exercise:** Rewrite a function that has strcpy and strcat issues. Use safe functions and provide clear error handling.

**My notes:**

-

<!-- daily-concept-date: 2026-11-21 -->
<!-- daily-concept-index: 82 -->
## 2026-11-21 — Dynamic Arrays

**Core question:** How to implement resizable arrays efficiently?

**Things to check:**

- What is the amortized growth strategy?
- How to handle reallocation?
- How to avoid leaks on resize failure?
- How to store user-defined types?

**Exercise:** Implement a dynamic array (vector) with append, pop, and insert operations. Use doubling for growth.

**My notes:**

-

<!-- daily-concept-date: 2026-11-22 -->
<!-- daily-concept-index: 83 -->
## 2026-11-22 — Hash Tables

**Core question:** How to implement efficient key-value storage?

**Things to check:**

- What are the collision resolution strategies?
- How to choose a hash function?
- How to handle rehashing?
- How to make it thread-safe?

**Exercise:** Implement a hash table with chaining. Include operations: insert, lookup, delete, and print distribution.

**My notes:**

-

<!-- daily-concept-date: 2026-11-23 -->
<!-- daily-concept-index: 84 -->
## 2026-11-23 — Trees and Traversals

**Core question:** How to implement hierarchical data structures?

**Things to check:**

- What are the binary tree traversal methods?
- How to implement iterative traversals?
- How to handle balanced trees?
- How to avoid stack overflow in recursion?

**Exercise:** Implement a binary search tree with insert, search, and delete. Write iterative and recursive traversals: inorder, preorder, postorder.

**My notes:**

-

<!-- daily-concept-date: 2026-11-24 -->
<!-- daily-concept-index: 85 -->
## 2026-11-24 — Red-Black Trees

**Core question:** How to implement self-balancing trees?

**Things to check:**

- What are the properties of Red-Black trees?
- How are rotations used for rebalancing?
- How to handle insertion and deletion cases?
- How does it compare to AVL trees?

**Exercise:** Implement a Red-Black tree with insertion and deletion. Include verification of Red-Black properties.

**My notes:**

-

<!-- daily-concept-date: 2026-11-25 -->
<!-- daily-concept-index: 86 -->
## 2026-11-25 — Sorting Algorithms

**Core question:** How to choose the right sorting algorithm?

**Things to check:**

- What are the performance characteristics of each?
- How to implement merge sort?
- How to implement quicksort?
- What are the stability considerations?

**Exercise:** Implement merge sort, quicksort, and heap sort. Benchmark them on various data distributions (random, sorted, reverse sorted).

**My notes:**

-

<!-- daily-concept-date: 2026-11-26 -->
<!-- daily-concept-index: 87 -->
## 2026-11-26 — External Sorting

**Core question:** How to sort data that doesn't fit in memory?

**Things to check:**

- What is the external merge sort algorithm?
- How to choose the number of runs?
- How to handle multi-way merging?
- What are the I/O optimization strategies?

**Exercise:** Implement external sorting for a large file using k-way merge. Sort records and write back to file.

**My notes:**

-

<!-- daily-concept-date: 2026-11-27 -->
<!-- daily-concept-index: 88 -->
## 2026-11-27 — Linked Lists

**Core question:** When should you use linked lists?

**Things to check:**

- What are the advantages over arrays?
- How to implement singly and doubly linked lists?
- How to detect cycles?
- What are the cache locality issues?

**Exercise:** Implement a doubly linked list with insert, delete, and reverse operations. Add cycle detection.

**My notes:**

-

<!-- daily-concept-date: 2026-11-28 -->
<!-- daily-concept-index: 89 -->
## 2026-11-28 — Bloom Filters

**Core question:** How to check set membership with tunable false positives?

**Things to check:**

- How does a Bloom filter work?
- How to choose the number of hash functions?
- What are the space vs false positive tradeoffs?
- How to implement a counting Bloom filter?

**Exercise:** Implement a Bloom filter with support for insert and check. Experiment with different hash function counts.

**My notes:**

-

<!-- daily-concept-date: 2026-11-29 -->
<!-- daily-concept-index: 90 -->
## 2026-11-29 — LRU Cache

**Core question:** How to implement a least-recently-used cache?

**Things to check:**

- What data structures are best for LRU?
- How to combine hash map and linked list?
- How to handle concurrency?
- How to implement expiration?

**Exercise:** Implement an LRU cache with O(1) operations. Include get and put with automatic eviction.

**My notes:**

-

<!-- daily-concept-date: 2026-11-30 -->
<!-- daily-concept-index: 91 -->
## 2026-11-30 — Priority Queues and Heaps

**Core question:** How to manage items by priority?

**Things to check:**

- How to implement a binary heap?
- What are the heapify operations?
- How to implement heap sort?
- How to implement a d-ary heap?

**Exercise:** Implement a max-heap with insert, extract-max, and increase-key operations. Use it to implement heap sort.

**My notes:**

-

<!-- daily-concept-date: 2026-12-01 -->
<!-- daily-concept-index: 92 -->
## 2026-12-01 — Tries and Prefix Trees

**Core question:** How to efficiently store and search strings?

**Things to check:**

- What are the benefits of a trie over a hash table?
- How to implement a compressed trie?
- How to handle string completion?
- How to store additional metadata?

**Exercise:** Implement an auto-complete system using a trie. Support inserting words and retrieving all words with a given prefix.

**My notes:**

-

<!-- daily-concept-date: 2026-12-02 -->
<!-- daily-concept-index: 93 -->
## 2026-12-02 — Graph Algorithms

**Core question:** How to represent and traverse graphs?

**Things to check:**

- What are adjacency lists vs matrices?
- How to implement BFS and DFS?
- How to find shortest paths?
- How to detect cycles?

**Exercise:** Implement a graph with adjacency list. Add BFS and DFS traversals. Implement topological sort.

**My notes:**

-

<!-- daily-concept-date: 2026-12-03 -->
<!-- daily-concept-index: 94 -->
## 2026-12-03 — Dijkstra's Algorithm

**Core question:** How to find shortest paths in weighted graphs?

**Things to check:**

- What is the algorithm's complexity?
- How to use a priority queue?
- How to handle negative edges?
- What are the optimization strategies?

**Exercise:** Implement Dijkstra's algorithm using a min-heap. Test on a road network and print shortest paths.

**My notes:**

-

<!-- daily-concept-date: 2026-12-04 -->
<!-- daily-concept-index: 95 -->
## 2026-12-04 — Minimum Spanning Trees

**Core question:** How to find a minimum spanning tree?

**Things to check:**

- What is the difference between Prim's and Kruskal's?
- How to implement disjoint set union?
- What are the edge-case handling strategies?
- How to prove correctness?

**Exercise:** Implement Kruskal's algorithm with union-find. Test on a graph with cycles.

**My notes:**

-

<!-- daily-concept-date: 2026-12-05 -->
<!-- daily-concept-index: 96 -->
## 2026-12-05 — Regex Engines in C

**Core question:** How to implement pattern matching?

**Things to check:**

- What are the NFA vs DFA approaches?
- How to implement a backtracking engine?
- How to handle Kleene star and alternation?
- What are the performance pitfalls?

**Exercise:** Implement a simple regex matcher supporting '^', '$', '.', '*', and character classes. Use recursive descent.

**My notes:**

-

<!-- daily-concept-date: 2026-12-06 -->
<!-- daily-concept-index: 97 -->
## 2026-12-06 — JSON Parsing in C

**Core question:** How to write an efficient JSON parser?

**Things to check:**

- What are the tokenization stages?
- How to build the parse tree?
- How to handle character encoding?
- How to support streaming parsing?

**Exercise:** Implement a JSON parser that builds a DOM tree. Support parse and pretty-print operations.

**My notes:**

-

<!-- daily-concept-date: 2026-12-07 -->
<!-- daily-concept-index: 98 -->
## 2026-12-07 — Base64 Encoding

**Core question:** How to encode binary data as text?

**Things to check:**

- What is the Base64 alphabet?
- How to handle padding?
- What are the encoding/decoding pitfalls?
- How to optimize for performance?

**Exercise:** Implement Base64 encode and decode functions. Include URL-safe variants and benchmark throughput.

**My notes:**

-

<!-- daily-concept-date: 2026-12-08 -->
<!-- daily-concept-index: 99 -->
## 2026-12-08 — CRC and Checksums

**Core question:** How to detect data corruption?

**Things to check:**

- What are CRC32 and other algorithms?
- How to implement CRC computation?
- How to detect accidental vs malicious corruption?
- How to choose the right checksum?

**Exercise:** Implement CRC32 and compare with a simple checksum. Test on various data patterns.

**My notes:**

-

<!-- daily-concept-date: 2026-12-09 -->
<!-- daily-concept-index: 100 -->
## 2026-12-09 — Hashing Algorithms

**Core question:** How to choose and implement hash functions?

**Things to check:**

- What are the characteristics of a good hash function?
- How to implement FNV, MurmurHash, etc.?
- What is hash table collision handling?
- How to protect against hash flooding attacks?

**Exercise:** Implement FNV-1a hash for strings. Create a benchmark to test distribution and collision rates.

**My notes:**

-

<!-- daily-concept-date: 2026-12-10 -->
<!-- daily-concept-index: 101 -->
## 2026-12-10 — String Algorithms: Levenshtein Distance

**Core question:** How to measure string similarity?

**Things to check:**

- What is the dynamic programming solution?
- How to optimize space usage?
- How to handle Unicode?
- What are the practical applications?

**Exercise:** Implement Levenshtein distance with O(mn) time and O(min(m,n)) space. Add support for weighted costs.

**My notes:**

-

<!-- daily-concept-date: 2026-12-11 -->
<!-- daily-concept-index: 102 -->
## 2026-12-11 — Memory Mapped Files

**Core question:** How to access files as memory?

**Things to check:**

- How to use mmap vs read/write?
- What are the performance implications?
- How to handle file size changes?
- How to use shared memory via mmap?

**Exercise:** Write a program that maps a large file into memory and processes it. Compare performance with read/write loop.

**My notes:**

-

<!-- daily-concept-date: 2026-12-12 -->
<!-- daily-concept-index: 103 -->
## 2026-12-12 — Non-Blocking Sockets

**Core question:** How to handle non-blocking network I/O?

**Things to check:**

- How to set a socket to non-blocking mode?
- How to handle EAGAIN/EWOULDBLOCK?
- How to monitor multiple sockets?
- How to avoid busy loops?

**Exercise:** Write a non-blocking TCP client that connects to a server, sends a request, and handles partial sends/recvs.

**My notes:**

-

<!-- daily-concept-date: 2026-12-13 -->
<!-- daily-concept-index: 104 -->
## 2026-12-13 — Event Loops

**Core question:** How to structure event-driven programs?

**Things to check:**

- What is the event loop pattern?
- How to handle timers and I/O in one loop?
- How to avoid blocking in event handlers?
- How to implement a simple event loop?

**Exercise:** Implement a simple event loop that monitors file descriptors and timers. Add a callback system.

**My notes:**

-

<!-- daily-concept-date: 2026-12-14 -->
<!-- daily-concept-index: 105 -->
## 2026-12-14 — Asynchronous HTTP Client

**Core question:** How to make HTTP requests without blocking?

**Things to check:**

- How to parse HTTP responses?
- How to handle connection reuse?
- How to implement retries and timeouts?
- How to handle multiple requests concurrently?

**Exercise:** Implement an asynchronous HTTP client using non-blocking sockets and epoll. Support HTTP/1.1 with persistent connections.

**My notes:**

-

<!-- daily-concept-date: 2026-12-16 -->
<!-- daily-concept-index: 106 -->
## 2026-12-16 — Load Balancing and Round Robin

**Core question:** How to distribute work across workers?

**Things to check:**

- What are the different load balancing strategies?
- How to implement round robin?
- How to handle worker failures?
- How to implement weighted distribution?

**Exercise:** Implement a round-robin load balancer that distributes client connections to a pool of backend servers.

**My notes:**

-

<!-- daily-concept-date: 2026-12-17 -->
<!-- daily-concept-index: 107 -->
## 2026-12-17 — Rate Limiting

**Core question:** How to control the rate of requests?

**Things to check:**

- What is the token bucket algorithm?
- How to implement the leaky bucket?
- How to handle distributed rate limiting?
- How to avoid lock contention?

**Exercise:** Implement a token bucket rate limiter. Support burst capacity and refill rate. Add thread safety.

**My notes:**

-

<!-- daily-concept-date: 2026-12-18 -->
<!-- daily-concept-index: 108 -->
## 2026-12-18 — Object Pooling

**Core question:** How to reuse expensive objects?

**Things to check:**

- What are the benefits of object pooling?
- How to implement a connection pool?
- How to handle object lifecycle?
- How to test pool implementation?

**Exercise:** Implement a database connection pool that creates connections on demand and reuses them.

**My notes:**

-

<!-- daily-concept-date: 2026-12-19 -->
<!-- daily-concept-index: 109 -->
## 2026-12-19 — RPC Frameworks in C

**Core question:** How to implement remote procedure calls?

**Things to check:**

- What is the serialization and deserialization?
- How to handle transport and marshalling?
- How to manage request-response matching?
- How to handle timeouts?

**Exercise:** Implement a simple RPC system with a protocol that handles serialization, request/response correlation, and retries.

**My notes:**

-

<!-- daily-concept-date: 2026-12-20 -->
<!-- daily-concept-index: 110 -->
## 2026-12-20 — Backpressure and Flow Control

**Core question:** How to avoid overwhelming consumer?

**Things to check:**

- What is backpressure and why is it needed?
- How to implement event-based backpressure?
- How to handle buffer overruns?
- How to implement adaptive flow control?

**Exercise:** Implement a producer-consumer system with backpressure where the producer slows down when the queue is full.

**My notes:**

-

<!-- daily-concept-date: 2026-12-21 -->
<!-- daily-concept-index: 111 -->
## 2026-12-21 — Configurable Logging

**Core question:** How to implement a flexible logging system?

**Things to check:**

- How to support multiple log levels?
- How to format log messages?
- How to configure outputs (file, syslog, stdout)?
- How to make it thread-safe?

**Exercise:** Implement a logging library with configurable levels, formatting, and outputs. Support rotation and thread safety.

**My notes:**

-

<!-- daily-concept-date: 2026-12-22 -->
<!-- daily-concept-index: 112 -->
## 2026-12-22 — Metrics and Monitoring

**Core question:** How to expose application metrics?

**Things to check:**

- How to track request rates and latencies?
- How to expose metrics to monitoring systems?
- How to avoid performance impact?
- How to aggregate metrics?

**Exercise:** Add metrics to a server: request count, request duration, and error count. Expose them via an HTTP endpoint.

**My notes:**

-

<!-- daily-concept-date: 2026-12-23 -->
<!-- daily-concept-index: 113 -->
## 2026-12-23 — Health Checks

**Core question:** How to implement liveness and readiness probes?

**Things to check:**

- What is the difference between liveness and readiness?
- How to implement health endpoints?
- How to check dependencies?
- How to handle startup delays?

**Exercise:** Add liveness and readiness endpoints to a server. Include checks for database and external dependencies.

**My notes:**

-

<!-- daily-concept-date: 2026-12-24 -->
<!-- daily-concept-index: 114 -->
## 2026-12-24 — Signal Handling in Servers

**Core question:** How to handle signals in long-running processes?

**Things to check:**

- How to handle SIGTERM gracefully?
- How to implement hot reload on SIGHUP?
- How to avoid signal race conditions?
- How to use signalfd?

**Exercise:** Implement a server that reloads its configuration on SIGHUP and exits gracefully on SIGTERM.

**My notes:**

-

<!-- daily-concept-date: 2026-12-25 -->
<!-- daily-concept-index: 115 -->
## 2026-12-25 — Compression with zlib

**Core question:** How to compress and decompress data in C?

**Things to check:**

- How to use zlib streaming API?
- How to handle compressed data in chunks?
- How to choose compression level?
- How to handle memory allocation?

**Exercise:** Implement a utility that compresses files using zlib. Add decompression and streaming support.

**My notes:**

-

<!-- daily-concept-date: 2026-12-26 -->
<!-- daily-concept-index: 116 -->
## 2026-12-26 — B-Trees

**Core question:** How to implement a balanced disk-friendly tree?

**Things to check:**

- What are the B-tree properties?
- How to handle split and merge?
- How to optimize for disk I/O?
- How to implement B+ tree?

**Exercise:** Implement an in-memory B-tree with support for insert, search, and range queries.

**My notes:**

-

<!-- daily-concept-date: 2026-12-27 -->
<!-- daily-concept-index: 117 -->
## 2026-12-27 — LSM Trees

**Core question:** How to implement log-structured merge trees?

**Things to check:**

- What are the components of an LSM tree?
- How to handle compaction?
- How to implement memtables and SSTables?
- What are the read amplification concerns?

**Exercise:** Implement a simple LSM tree with in-memory memtable and disk SSTables. Support compaction.

**My notes:**

-

<!-- daily-concept-date: 2026-12-28 -->
<!-- daily-concept-index: 118 -->
## 2026-12-28 — Write-Ahead Logging

**Core question:** How to ensure durability in storage systems?

**Things to check:**

- What is a WAL and why is it needed?
- How to write to a WAL durably?
- How to recover from a WAL?
- How to handle checkpointing?

**Exercise:** Implement a simple key-value store with a write-ahead log for durability. Recover state from the log on startup.

**My notes:**

-

<!-- daily-concept-date: 2026-12-29 -->
<!-- daily-concept-index: 119 -->
## 2026-12-29 — Concurrent Data Structures

**Core question:** How to make data structures thread-safe?

**Things to check:**

- What are the different concurrency strategies?
- How to implement a concurrent queue?
- How to handle lock contention?
- How to use lock-free techniques?

**Exercise:** Implement a thread-safe queue with multiple producers and consumers using mutexes. Then implement a lock-free version.

**My notes:**

-

<!-- daily-concept-date: 2026-12-30 -->
<!-- daily-concept-index: 120 -->
## 2026-12-30 — Readers-Writers Problem

**Core question:** How to manage concurrent access to shared data?

**Things to check:**

- What are the reader-writer solutions?
- How to implement writer-priority?
- How to implement reader-priority?
- How to avoid starvation?

**Exercise:** Implement a shared database with reader-writer locks. Include scenarios where writers have priority.

**My notes:**

-

<!-- daily-concept-date: 2026-12-31 -->
<!-- daily-concept-index: 121 -->
## 2026-12-31 — Producer-Consumer

**Core question:** How to coordinate between producers and consumers?

**Things to check:**

- How to implement a bounded buffer?
- How to handle full/empty conditions?
- How to implement multiple producers/consumers?
- How to use condition variables?

**Exercise:** Implement a bounded buffer with pthreads condition variables. Test with multiple producers and consumers.

**My notes:**

-

<!-- daily-concept-date: 2027-01-01 -->
<!-- daily-concept-index: 122 -->
## 2027-01-01 — Atomic vs Locking Performance

**Core question:** When to use atomic operations vs locks?

**Things to check:**

- What are the performance differences?
- How to measure and compare?
- What are the scalability implications?
- How to choose the right synchronization?

**Exercise:** Benchmark a counter with mutex, spinlock, and atomic operations. Analyze scalability with increasing threads.

**My notes:**

-

<!-- daily-concept-date: 2027-01-02 -->
<!-- daily-concept-index: 123 -->
## 2027-01-02 — Message Passing with MPI

**Core question:** How to implement distributed computing?

**Things to check:**

- What is the MPI programming model?
- How to send/receive messages?
- How to handle collective operations?
- What are the communication patterns?

**Exercise:** Implement a distributed sum across MPI processes. Each process computes a partial sum, and the root aggregates.

**My notes:**

- 
