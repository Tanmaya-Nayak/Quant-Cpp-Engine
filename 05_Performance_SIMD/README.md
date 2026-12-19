# 05_Performance_SIMD — Episodes 99–110

**Topics:** Cache Lines (64B), False Sharing (`alignas(64)`), Prefetch (`__builtin_prefetch`), Branch Prediction (`[[likely]]`), `perf` Basics, Custom Allocators (`std::allocator`, `std::pmr`, Arena/Pool), SIMD: Auto-vectorization, AVX2 Intrinsics (`_mm256_add_pd`), Eigen Intro.

**Practice Focus:**
- **Arena Allocator** for `Order` objects — 2× faster than `new`
- **MPSC Queue** benchmark: mutex vs lock-free
- **AVX2 Dot Product** with intrinsics
- `perf record/report`, flame graphs
- False sharing demo with/without `alignas(64)`

**Episodes:** 99–110  
**Build:** `-O3 -march=native` + `perf` integration
