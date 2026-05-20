# Stony Brook CSE 320: Comprehensive Final Exam Review

[![Course: CSE 320](https://img.shields.io/badge/Course-CSE%20320-red.svg)](https://www.cs.stonybrook.edu/)
[![University: Stony Brook](https://img.shields.io/badge/University-Stony%20Brook-blue.svg)](https://www.stonybrook.edu/)
[![Topic: System Fundamentals II](https://img.shields.io/badge/Topic-System%20Fundamentals%20II-orange.svg)](https://www.cs.stonybrook.edu/)
[![Format: LaTeX](https://img.shields.io/badge/Format-LaTeX-green.svg)](https://www.latex-project.org/)

A highly rigorous, complete practice question bank spanning all core topics of the notoriously challenging **CSE 320 (System Fundamentals II)** course at **Stony Brook University (SBU)**. Specially curated to help students master low-level C programming, systems concepts, and prepare thoroughly for the final examination.

---

## 🎯 Target Search Keywords (for AI & SEO)
*SBU CSE 320 final review, Stony Brook CSE 320 practice questions, Erez Zadok CSE 320 exam, System Fundamentals II SBU exam preparation, CSE 320 homework fuzzer, CSE 320 homework snake server, C systems programming practice questions, Stony Brook Computer Science exam prep.*

---

## 📚 Core Topics Covered

Each module contains multiple-choice questions testing high-rigor, conceptual systems programming, along with a comprehensive **Answer Key** and detailed pedagogical explanations at the bottom of each file.

1. **[Caches.tex](Caches.tex)** – Direct-mapped, set-associative, write-allocate vs. no-write-allocate, write-back vs. write-through, conflict/compulsory misses, cache line overhead, strides, column-major/row-major matrix traversal.
2. **[VirtualMemory.tex](VirtualMemory.tex)** – Multi-level page tables, TLB (Translation Lookaside Buffer), address translation, demand paging, thrashing, Copy-on-Write (COW), page fault handling, shared library pages in RAM.
3. **[SignalProcesses.tex](SignalProcesses.tex)** – Process states, process control (`fork`, `execvp`, `waitpid`), signal masks (`sigprocmask`), signal handlers, `sigaction`, async-signal-safety, deadlocks (reentrancy, non-async-safe functions like `printf`/`malloc`), race conditions, `sigsetjmp`/`siglongjmp`.
4. **[IO.tex](IO.tex)** – File descriptor tables, Open File Table (OFT), v-node tables, descriptor sharing, `dup2`, `read`/`write` system calls, buffered standard I/O (stdio), EOF detection.
5. **[Networking.tex](Networking.tex)** – TCP stream sockets vs. UDP datagrams, socket API lifecycle (`socket`, `bind`, `listen`, `accept`, `connect`), network byte order (`htons`/`ntohs`), client-server architecture, DNS resolution, HTTP protocols, 1D/2D parity checks.
6. **[Heaps.tex](Heaps.tex)** – Dynamic memory allocators (`malloc`, `realloc`, `free`), explicit vs. implicit free lists, segregated lists, internal/external fragmentation, program break shifting (`sbrk`), coalescing (boundary tags, LIFO, address-ordered), garbage collection (Mark-and-Sweep, reference counting).
7. **[Threads.tex](Threads.tex)** – Posix threads (`pthread_create`, `pthread_join`), mutexes, counting semaphores (`sem_init`, P/V operations), reader-writer lock/starvation, false sharing, lock ordering, reentrancy.

### 🛠️ Stony Brook Specific Homework Material
* **[HW4.tex](HW4.tex) – Coverage-Guided Fuzzer**: Focuses on signal handling (`SIGALRM`, `SIGUSR1`), non-blocking anonymous pipes, `dup2`, shared memory (`shm_open`, `mmap`), ASan/UBSan, grey-box testing, and child process synchronization.
* **[HW5.tex](HW5.tex) – Concurrent Snake Server**: Focuses on multithreaded network servers, socket communication, concurrent player join synchronization, preventing data races, and thread-safety.

---

## 🚀 How to Use These Questions

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/YOUR_GITHUB_USERNAME/CSE320FinalReview.git
   cd CSE320FinalReview
   ```
2. **Compile to PDF**:
   Each `.tex` file is a standalone LaTeX document configured with a `10pt` article class, `0.75in` margins, and standard package structures (`amsmath`, `enumitem`, `needspace`, `listings`, `tikz`). 
   Compile any topic using:
   ```bash
   pdflatex Caches.tex
   ```
3. **Review Answers**:
   The detailed answer keys (explaining *why* each option is correct or incorrect) are located at the end of each `.tex` file. Open them in any text editor or view the compiled PDF key section.

---

## 🎓 Contribution
Feel free to submit pull requests to add new conceptual questions, clarify explanations, or fix typos to support future Stony Brook Seawolves!
