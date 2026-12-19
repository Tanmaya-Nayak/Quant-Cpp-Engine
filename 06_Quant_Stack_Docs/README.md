# 06_Quant_Stack_Docs — Post-Episode 110 (DOCS ONLY)

**⚠️ AFTER EP 110: STOP WATCHING VIDEOS. READ OFFICIAL DOCS. PRACTICE.**

| Topic | Official Docs | Practice Focus |
|-------|---------------|----------------|
| **Eigen (Linear Algebra)** | [eigen.tuxfamily.org](https://eigen.tuxfamily.org/dox/group__Tutorial.html) | Cholesky, QR, SVD, custom kernels, MC path generation |
| **nanobind (Python Bindings)** | [nanobind.readthedocs.io](https://nanobind.readthedocs.io/en/latest/) | Zero-copy `np.ndarray`, opaque types, GIL management |
| **ITCH 5.0 / SBE** | [Nasdaq ITCH Spec](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/NQTVITCHSpecification.pdf) | ITCH parser → Orderbook replay |
| **Adept (Auto Diff)** | [github.com/autodiff/adept](https://github.com/autodiff/adept) | AAD Greeks — 100× faster than bump/reval |
| **Modern CMake** | [cliutils.gitlab.io/modern-cmake](https://cliutils.gitlab.io/modern-cmake/) | `FetchContent`, sanitizers, CI matrix, packaging |
| **Profiling (perf/eBPF/VTune)** | [brendangregg.com/perf.html](https://www.brendangregg.com/perf.html) | Flame graphs, p50/p99 latency, cache misses |
| **liburing (io_uring)** | [github.com/axboe/liburing](https://github.com/axboe/liburing) | Async I/O for market data ingestion |
| **C++ Reference (Advanced)** | [en.cppreference.com](https://en.cppreference.com/w/) | `concepts`, `mdspan`, `expected`, `memory_order`, `atomic` |

---

## How to Use This Folder

1. **Pick one topic** at a time
2. **Read the official docs** (links above)
3. **Write practice code** in this folder
4. **Build with CMake** using `FetchContent` for deps
5. **Benchmark** with `perf` / `VTune`

**No videos. Pure docs → code → benchmark.**
