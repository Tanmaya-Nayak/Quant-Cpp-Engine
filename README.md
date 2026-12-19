# C++ Learning Journey — Quant Developer Track

> **Goal:** Master C++ from basics through advanced systems programming for quant development — lock-free systems, SIMD kernels, zero-copy Python bindings, custom allocators — using Cherno (Ep 1–110) then official docs only.

---

## 🎯 Target: Jane Street / Citadel / HRT Quant Developer

**Current Level:** Basic STL (`vector`, `map`, `string`), no C++ OOP, no RAII  
**Target Level:** Write lock-free systems, SIMD kernels, zero-copy Python bindings, custom allocators — **reading only cppreference/official docs after Ep 110**

---

## 📺 PHASE 1–3: CHERNO EPISODES 1–110 (Weeks 1–14)

| Phase | Episodes | Folder | Topics | Practice Target |
|-------|----------|--------|--------|-----------------|
| **1: Fundamentals & OOP** | **1–45** | `01_Fundamentals/` + `02_OOP_RAII/` | Variables → Pointers → Classes → Smart Pointers → Inheritance → Move Semantics | `Portfolio` class: RAII, `unique_ptr<Position>`, move-only, Valgrind clean |
| **2: Modern C++ & STL** | **46–80** | `03_Modern_Cpp_STL/` | Templates → Lambdas → `optional`/`variant` → Containers → Algorithms → `chrono` | `OrderBook` with `map<Price, vector<Order>, Comp>`, `lower_bound`, no raw loops |
| **3: Systems & Performance** | **81–110** | `04_Concurrency_Lockfree/` + `05_Performance_SIMD/` | `thread`/`mutex`/`atomic` → Memory Model → Lock-Free MPSC → Cache Optimization → Custom Allocators → SIMD Intro | **MPSC Ring Buffer < 50ns** (TSan clean) + **Arena Allocator 2× faster** + **AVX2 Dot Product** |

---

## 📅 WEEKLY SCHEDULE

| Day | Activity | Time |
|-----|----------|------|
| Mon/Wed/Fri | Watch 2 Cherno episodes + code along | 2 hrs |
| Tue/Thu/Sat | Practice exercises / re-implement from memory | 1.5 hrs |
| Sun | Sanitizer runs, benchmarks, Anki review, plan next week | 2 hrs |

**Episode Pace:** ~8 episodes/week → **Phases 1–3 done in 14 weeks**

---

## 📂 FOLDER STRUCTURE (Pure Learning/Practice)

```
Learn_Cpp/
├── 01_Fundamentals/        # Ep 1–15: Variables, pointers, functions, control flow
├── 02_OOP_RAII/            # Ep 16–45: Classes, smart pointers, inheritance, move semantics
├── 03_Modern_Cpp_STL/      # Ep 46–80: Templates, lambdas, STL, algorithms, optional/variant
├── 04_Concurrency_Lockfree/ # Ep 81–98: thread, mutex, atomic, memory_order, MPSC queue
├── 05_Performance_SIMD/    # Ep 99–110: Cache, allocators, AVX2 intro, perf basics
├── 06_Quant_Stack_Docs/    # POST-EP-110: Eigen, nanobind, ITCH, Adept, CMake, perf (DOCS ONLY)
└── README.md
```

**Each folder = practice code for that episode range. No capstone projects. Pure learning exercises.**

---

## 🔗 PHASE 4: POST-EP-110 — QUANT STACK (DOCS ONLY)

**After Episode 110: STOP WATCHING VIDEOS. READ DOCS. PRACTICE.**

| Topic | Official Docs / Specs | Practice Focus |
|-------|----------------------|----------------|
| **Eigen (Linear Algebra)** | https://eigen.tuxfamily.org/dox/group__Tutorial.html | Cholesky, QR, SVD, custom kernels, MC path generation |
| **nanobind (Python Bindings)** | https://nanobind.readthedocs.io/en/latest/ | Zero-copy `np.ndarray` bindings, opaque types, GIL management |
| **ITCH 5.0 / SBE (Market Data)** | https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/NQTVITCHSpecification.pdf | ITCH parser → Orderbook replay |
| **Adept (Automatic Differentiation)** | https://github.com/autodiff/adept | AAD Greeks — 100× faster than bump/reval |
| **Modern CMake** | https://cliutils.gitlab.io/modern-cmake/ | `FetchContent`, sanitizers, CI matrix, packaging |
| **Profiling (perf/eBPF/VTune)** | https://www.brendangregg.com/perf.html | Flame graphs, p50/p99 latency, cache misses |
| **liburing (io_uring)** | https://github.com/axboe/liburing | Async I/O for market data ingestion |
| **C++ Reference (Advanced)** | https://en.cppreference.com/w/ | `concepts`, `mdspan`, `expected`, `memory_order`, `atomic` |

---

## 📋 CHERNO EPISODE MAP (Your Syllabus)

| Episodes | Topic | Practice Exercise |
|----------|-------|-------------------|
| **1–10** | Hello World, Variables, Types, Operators, Control Flow, Functions, Pointers, References, Arrays, Strings | Compile & run basics |
| **11–15** | Pointers deep dive, References, Memory Layout, Stack vs Heap | Explain pointer arithmetic |
| **16–25** | Classes, Constructors, Destructors, Member Init Lists, `this`, Access Specifiers, `const`, `static` | `Portfolio` class |
| **26–30** | Operator Overloading (`+`, `<<`, `==`, `()`, `[]`) | `Order` comparison operators |
| **31–40** | Inheritance, `virtual`, `override`, `final`, Abstract Classes, `dynamic_cast`, Slicing, Virtual Destructor | `Strategy` base class |
| **41–45** | Smart Pointers (`unique_ptr`, `shared_ptr`, `weak_ptr`), RAII, Rule of 5 | `vector<unique_ptr<Position>>` |
| **46–50** | Move Semantics, `&&`, `std::move`, `std::forward`, Perfect Forwarding, Rule of 0 | Move-only `Portfolio` |
| **51–55** | Templates (func/class), Deduction, Specialization, Variadic, Fold Expressions, **Concepts (C++20)** | Generic `OrderBook<T>` |
| **56–60** | Lambdas (capture, mutable, generic), `std::function`, `std::invoke`, `std::bind` | Comparator lambdas |
| **61–68** | STL Containers: `vector`, `map`/`unordered_map`, `set`, `priority_queue`, custom comparators | `OrderBook` price levels |
| **69–75** | STL Algorithms: `sort`, `find`, `transform`, `accumulate`, `lower_bound`, `partition` | No raw loops |
| **76–80** | `optional`, `variant`, `tuple`, `any`, `chrono`, `filesystem`, `span`, `format` | Time-stamped orders |
| **81–85** | (Skip/Review) | — |
| **86–92** | Concurrency: `thread`, `mutex`, `lock_guard`, `condition_variable`, `atomic`, `memory_order` | Thread-safe `OrderBook` |
| **93–95** | Memory Model: `memory_order_seq_cst`, `acquire`, `release`, `relaxed`, `consume` | Explain acquire/release |
| **96–98** | Lock-Free: CAS, ABA, **MPSC Ring Buffer**, Hazard Pointers concept | **MPSC Queue < 50ns** |
| **99–102** | Performance: Cache Lines (64B), False Sharing (`alignas(64)`), Prefetch, Branch Prediction, `perf` | Benchmark mutex vs lock-free |
| **103–106** | Custom Allocators: `std::allocator`, `std::pmr`, Arena/Pool, `vector` with custom allocator | **Arena Allocator 2× faster** |
| **107–110** | SIMD: Auto-vectorization, AVX2 Intrinsics (`_mm256_add_pd`), Eigen intro | **AVX2 Dot Product** |

---

## ✅ MILESTONES (Self-Check)

```
PHASE 1 DONE: [ ] Portfolio class: RAII, move-only, unique_ptr, const-correct, Valgrind clean
PHASE 2 DONE: [ ] OrderBook: map + lower_bound, custom comparator, no raw loops
PHASE 3 DONE: [ ] MPSC Queue < 50ns (TSan clean) + Arena Allocator 2× faster + AVX2 Dot Product
PHASE 4 DONE: [ ] Eigen Cholesky + nanobind bindings + ITCH parser + AAD Greeks + CI green
```

---

## 🛠️ BUILD CONFIG (Use Everywhere)

```bash
# Compile flags (every file, every practice)
g++ -std=c++20 -O3 -march=native -Wall -Wextra -pedantic \
    -fsanitize=address,undefined -fno-omit-frame-pointer -g

# Release benchmark
g++ -std=c++20 -O3 -march=native -DNDEBUG -o bench bench.cpp

# ThreadSanitizer (lock-free)
g++ -std=c++20 -O1 -fsanitize=thread -g -o test_tsan test.cpp

# CMake (Modern)
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=20
cmake --build build -- -j$(nproc)
```

---

## 📚 REQUIRED BOOKS (Reference, Not Cover-to-Cover)

| Book | Chapters | Why |
|------|----------|-----|
| **C++ Primer 5e** (Lippman) | 1–7, 12–16, 19 | Language reference |
| **Effective Modern C++** (Meyers) | Items 1–42 | Best practices |
| **C++ Concurrency in Action 2e** (Williams) | 1–7, Appendix A | Lock-free, memory model |
| **Optimizing Software in C++** (Agner Fog) | Ch 1–5, 7–10 | **Free PDF** — micro-optimization bible |
| **C++ Templates 2e** (Vandevoorde) | 1–8, 10–12 | When you hit template walls |

---

## 🚫 WHAT TO SKIP IN CHERNO

| Episodes | Reason |
|----------|--------|
| **111+** | Game Engine (ECS, Rendering, OpenGL, ImGui) — not quant |
| Any "Game" specific | Not relevant |

---

## 🎯 START COMMAND (Run Now)

```bash
cd /home/xstream/Learn_Coding/Learn_Cpp

# 1. Watch Cherno Ep 1 & 2 (your playlist)
# 2. Code in 01_Fundamentals/hello.cpp:
#    #include <iostream>
#    int main() { std::cout << "Quant C++\n"; }
# 3. Compile with production flags:
g++ -std=c++20 -O3 -march=native -Wall -Wextra -pedantic \
    -fsanitize=address,undefined -fno-omit-frame-pointer -g \
    -o 01_Fundamentals/hello 01_Fundamentals/hello.cpp
# 4. Run: ./01_Fundamentals/hello
# 5. Git commit:
git add . && git commit -m "Ep 1-2: Hello world, production flags"
```

---

## 📌 RULES

1. **Code along every episode** — pause, type, compile, run
2. **Re-implement from memory next day** — no copy-paste
3. **Every file compiles with `-Wall -Wextra -pedantic -fsanitize=address,undefined`**
4. **Git commit after every episode block** — clean history
5. **After Ep 110: NO MORE VIDEOS. Only docs. Practice advanced topics.**

---

## 📌 FOLDER PURPOSE

| Folder | Purpose |
|--------|---------|
| `01_Fundamentals/` | Ep 1–15 practice: variables, pointers, functions, control flow |
| `02_OOP_RAII/` | Ep 16–45 practice: classes, smart pointers, inheritance, move |
| `03_Modern_Cpp_STL/` | Ep 46–80 practice: templates, lambdas, STL, algorithms |
| `04_Concurrency_Lockfree/` | Ep 81–98 practice: thread, mutex, atomic, MPSC queue |
| `05_Performance_SIMD/` | Ep 99–110 practice: cache, allocators, AVX2, perf |
| `06_Quant_Stack_Docs/` | **Post-Ep-110**: Read docs, write practice code for Eigen, nanobind, ITCH, Adept, CMake, perf |

**This is a learning repository. Every file is a practice exercise. No products.**

---

**Last Updated:** 2024-12-19  
**Next Review:** After Ep 45 (Phase 1 Complete)