# Stony Brook CSE 320: Final Exam Review

[![Course: CSE 320](https://img.shields.io/badge/Course-CSE%20320-red.svg)](https://www.cs.stonybrook.edu/)
[![University: Stony Brook](https://img.shields.io/badge/University-Stony%20Brook-blue.svg)](https://www.stonybrook.edu/)

A concise practice question bank spanning all core topics of the **CSE 320 (System Fundamentals II)** course at **Stony Brook University (SBU)**. Ideal for preparing for final exams (such as Erez Zadok's curriculum). Each standalone LaTeX file contains conceptual multiple-choice questions with a detailed **Answer Key** and pedagogical explanations at the bottom.

---

## 📚 Core Topics Covered

1. **[Caches.tex](Caches.tex)** – Associativity, replacement policies, misses, strides, matrix traversal.
2. **[VirtualMemory.tex](VirtualMemory.tex)** – Multi-level page tables, TLB, page faults, demand paging, Copy-on-Write (COW).
3. **[SignalProcesses.tex](SignalProcesses.tex)** – Process control (`fork`, `execvp`, `waitpid`), signal masks/handlers, async-signal-safety, deadlocks.
4. **[IO.tex](IO.tex)** – File descriptors, sharing (`dup2`), standard buffered I/O, EOF.
5. **[Networking.tex](Networking.tex)** – TCP/UDP sockets (`bind`, `listen`, `accept`), DNS, HTTP, 1D/2D parity.
6. **[Heaps.tex](Heaps.tex)** – Allocators (`malloc`, `free`), free lists, fragmentation, coalescing, garbage collection.
7. **[Threads.tex](Threads.tex)** – Pthreads, mutexes, counting semaphores, reader-writer starvation, false sharing.

### 🛠️ Stony Brook Homework Practice Questions
* **[HW4.tex](HW4.tex) – Coverage-Guided Fuzzer**: Signal handling, pipes, `dup2`, shared memory, and child process synchronization.
* **[HW5.tex](HW5.tex) – Concurrent Snake Server**: Multithreaded socket servers, synchronization, and thread safety.

---

## 🚀 How to Use

1. **Clone the repo**:
   ```bash
   git clone https://github.com/YOUR_GITHUB_USERNAME/CSE320FinalReview.git
   cd CSE320FinalReview
   ```
2. **Compile any topic to PDF**:
   ```bash
   pdflatex Caches.tex
   ```
3. **Review Answers**: Detailed explanations are included at the end of each `.tex` file.

*Keywords: SBU, Stony Brook, CSE 320, final exam review, Erez Zadok, practice questions, system fundamentals II, fuzzer, snake server.*
