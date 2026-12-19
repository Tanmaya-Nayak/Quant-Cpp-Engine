# 09_System_Design — Quant System Design Practice

**Prerequisite:** `07_Market_Microstructure/` + `08_Stochastic_Calculus/` complete

---

## 🎯 Goal

Master quant system design interviews at Jane Street, Citadel, HRT, Two Sigma.

**Format:** 45-min design discussion → 15-min deep dive.

---

## 🎯 Core Design Problems (Practice Each)

| Problem | Key Requirements | Deep Dive Areas |
|---------|------------------|-----------------|
| **Limit Orderbook** | 1M ops/sec, price-time priority, ITCH feed, snapshot recovery | Lock-free price levels, memory layout, snapshot isolation |
| **Matching Engine** | Deterministic replay, cancel/replace, self-trade prevention, self-trade prevention | Lock-free MPSC, deterministic ordering, audit trail |
| **Risk Engine** | Real-time Greeks, position limits, margin, pre-trade checks < 10μs | AAD Greeks, pre-trade checks, circuit breakers |
| **Market Data Gateway** | ITCH/OUCH parsing, gap detection, snapshot recovery, multicast | Kernel bypass, gap detection, sequence numbers |
| **Risk Engine** | Real-time VaR/ES, position limits, margin, pre-trade < 10μs | Streaming VaR, circuit breakers, pre-trade checks |
| **Smart Order Router** | Multi-venue, fee tiers, queue position, latency arbitration | Venue models, fee optimization, latency measurement |
| **Market Maker Engine** | Avellaneda-Stoikov, inventory risk, quote refresh < 100μs | Inventory management, adverse selection, quote logic |

---

## 📋 Design Template (Use for Every Problem)

```
1. Requirements (3 min)
   - Functional: throughput, latency, features
   - Non-functional: availability, consistency, audit
   - Scale: orders/sec, venues, symbols

2. High-Level Architecture (5 min)
   - Components, data flow, protocols
   - Language choice per component (C++ vs Python)

3. Data Structures (10 min)
   - Orderbook: price levels, order storage
   - Risk: position tracking, Greeks cache
   - Market data: sequence buffers, gap buffers

4. Concurrency & Latency (10 min)
   - Thread model: reactor, thread-per-core, thread pool
   - Lock-free vs mutex: where, why
   - Memory layout: cache lines, false sharing

5. Persistence & Recovery (5 min)
   - WAL, snapshots, replay, gap detection
   - Exactly-once, at-least-once semantics

6. Monitoring & Operations (5 min)
   - Metrics: p50/p99 latency, throughput, error rates
   - Alerts: gap detected, latency spike, risk breach
```

---

## 🎯 Practice Problems (Do All)

| Problem | Time | Reference Implementation |
|---------|------|--------------------------|
| **Limit Orderbook** | 45 min | Your `07_Market_Microstructure/` orderbook |
| **Matching Engine** | 45 min | Your `07_Market_Microstructure/` matching engine |
| **Risk Engine** | 45 min | `08_Stochastic_Calculus/` AAD Greeks + streaming |
| **Market Data Gateway** | 45 min | ITCH parser from `07_Market_Microstructure/` |
| **Smart Order Router** | 45 min | Multi-venue fee models, queue position |
| **Market Maker Engine** | 45 min | Avellaneda-Stoikov from `07_Market_Microstructure/` |

---

## 📚 Resources

| Resource | Type | Focus |
|----------|------|-------|
| *Designing Data-Intensive Applications* (Kleppmann) | Book | Ch 1–6, 9 |
| *System Design Primer* (GitHub) | Repo | Quant-specific designs |
| *Trading and Exchanges* (Harris) | Book | Ch 5–6, 9–10 |
| *Algorithmic Trading* (Cartea) | Book | Ch 6, 8 |
| Jane Street Tech Blog | Blog | System design posts |
| *High-Frequency Trading* (Aldridge) | Book | Ch 4–5 |

---

## 🎯 Practice Method

1. **Solo (30 min):** Draw architecture, data structures, concurrency model on paper
2. **Mock (45 min):** Peer interviews you, asks deep-dive questions
3. **Review (15 min):** What did you miss? Latency budget? Consistency? Audit trail?
4. **Iterate:** Redo same problem next week, improve

---

## 🎯 Gate to Interviews

- [ ] Can design all 6 systems in 45 min each
- [ ] Can defend latency budget, consistency, audit trail for each
- [ ] Can explain C++ vs Python boundaries for each component
- [ ] Can discuss monitoring, alerting, disaster recovery

---

## 📚 After This → Interview Ready
