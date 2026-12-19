# 07_Market_Microstructure — Market Making & HFT Foundations

**Prerequisite:** `04_Concurrency_Lockfree/` + `05_Performance_SIMD/` complete

---

## 🎯 Topics & Practice Targets

| Topic | Practice Target | Resources |
|-------|-----------------|-----------|
| **Limit Orderbook** | Array-based price levels, `O(log n)` add/cancel/match, price-time priority | *Trading and Exchanges* (Harris) Ch 5–6; *HFT* (Aldridge) Ch 3 |
| **Matching Engine** | Deterministic replay, ITCH/OUCH parsing, trade tape output | Nasdaq ITCH 5.0 Spec; *HFT* (Aldridge) Ch 4 |
| **Avellaneda-Stoikov** | Optimal market making: reservation price, spread, inventory risk | *High-Frequency Trading* (Aldridge) Ch 7; *Optimal Trading* (Cartea) Ch 6 |
| **Adverse Selection** | VPIN, toxicity, informed flow detection, spread adjustment | *Market Microstructure Theory* (O'Hara) Ch 3; *VPIN* paper (Easley et al.) |
| **Queue Position** | Queue modeling, fill probability, cancel/replace strategies | *Market Making* (Guilbaud/Pham) Ch 3; *Queue Position* papers |
| **Latency Budgeting** | End-to-end: network → parse → risk → match → ack < 10μs | *Systems Performance* (Gregg) Ch 2; *Low Latency* (Garcia) |

---

## 📚 Required Resources

| Resource | Type | Chapters/Sections |
|----------|------|-------------------|
| *Trading and Exchanges* (Harris) | Book | Ch 1–6, 9–10 |
| *High-Frequency Trading* (Aldridge) | Book | Ch 3–4, 6–7 |
| *Market Microstructure Theory* (O'Hara) | Book | Ch 1–4 |
| *Algorithmic Trading* (Cartea/Jaimungal/Penalva) | Book | Ch 4–6 |
| *Market Making* (Guilbaud/Pham) | Book | Ch 1–3 |
| Nasdaq ITCH 5.0 Spec | Spec | Messages S, R, H, Y, L, V, W, J, K, P, Q, B, I, N, O, C |
| VPIN Paper (Easley et al. 2012) | Paper | Full |

---

## 🛠️ Practice Projects

| Project | Description | Success Criteria |
|---------|-------------|------------------|
| **Orderbook Simulator** | Array-based price levels, add/cancel/match, ITCH parser | 1M orders/sec, TSan clean |
| **Avellaneda-Stoikov Simulator** | Simulate MM P&L vs inventory risk, optimal spread | Matches analytical solution |
| **Adverse Selection Detector** | VPIN calculation, toxicity scoring on replayed data | Detects informed flow > 80% precision |
| **Latency Profiler** | End-to-end measurement with `perf`/`eBPF` | p99 < 10μs end-to-end |

---

## 🎯 Gate to Next Phase

- [ ] Orderbook: 1M ops/sec, TSan clean, ITCH parser works
- [ ] Avellaneda-Stoikov: P&L matches analytical within 5%
- [ ] Adverse selection: VPIN detects informed flow on replay
- [ ] Latency: p99 < 10μs end-to-end measured with `perf`

---

## 📚 After This → `08_Stochastic_Calculus/`
