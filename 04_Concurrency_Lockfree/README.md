# 04_Concurrency_Lockfree — Episodes 81–98

**Topics:** `std::thread`, `mutex`, `lock_guard`, `unique_lock`, `condition_variable`, `atomic`, `memory_order` (seq_cst, acquire, release, relaxed, consume), Lock-Free Programming (CAS, ABA problem), MPSC Ring Buffer, Hazard Pointers concept, Thread Pool.

**Practice Focus:**
- Thread-safe `OrderBook` with `mutex`
- **MPSC Ring Buffer** — `atomic<size_t> head/tail` with acquire/release
- Memory model: explain acquire vs release vs seq_cst
- Lock-free vs mutex benchmark
- ThreadSanitizer clean runs

**Episodes:** 81–98  
**Build:** Add `-fsanitize=thread` for lock-free tests
