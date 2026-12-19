# 08_Stochastic_Calculus — Stochastic Calculus for Quant Finance

**Prerequisite:** MIT 6.431 (Probability) + `05_Performance_SIMD/` complete

---

## 🎯 Topics & Practice Targets

| Topic | Practice Target | Resources |
|-------|-----------------|-----------|
| **Brownian Motion** | Simulate BM, verify QV = t, scaling property | Shreve Vol 1 Ch 3; Glasserman Ch 3 |
| **Itô Integral** | Implement Itô integral for simple processes, verify Itô isometry | Shreve Vol 1 Ch 3; Øksendal Ch 3 |
| **Itô's Lemma** | Implement 1D/2D Itô's lemma: `d(log S)`, `d(S²)`, `d(exp(S))` | Shreve Vol 1 Ch 4; Øksendal Ch 4 |
| **SDEs** | Euler-Maruyama, Milstein, strong/weak convergence | Kloeden/Platen; Glasserman Ch 6 |
| **GBM** | Exact simulation, Monte Carlo paths, antithetic/control variates | Glasserman Ch 3–4; Shreve Vol 1 Ch 5 |
| **Heston Model** | Characteristic function (Heston), COS method, MC with control variates | Gatheral *Volatility Surface* Ch 2; *Heston 1993* |
| **Adept AAD** | Automatic adjoint differentiation for Greeks | Adept docs; *Evaluating Derivatives* (Griewank) |
| **Greeks** | Delta, Gamma, Vega, Theta, Rho via AAD vs bump/reval | *Paul Wilmott on Quantitative Finance* |

---

## 📚 Required Resources

| Resource | Type | Chapters/Sections |
|----------|------|-------------------|
| *Stochastic Calculus for Finance II* (Shreve) | Book | Ch 1–5 |
| *Monte Carlo Methods in Financial Engineering* (Glasserman) | Book | Ch 3–6, 8 |
| *The Volatility Surface* (Gatheral) | Book | Ch 1–3, 6 |
| *Evaluating Derivatives* (Griewank) | Book | Ch 1–4 |
| Adept Docs | Docs | Getting Started, Reverse Mode |
| *Paul Wilmott on Quantitative Finance* | Book | Vol 1 Ch 5–7 |

---

## 🛠️ Practice Projects

| Project | Description | Success Criteria |
|---------|-------------|------------------|
| **BM Simulator** | Simulate BM paths, verify QV = t, scaling | QV error < 1% |
| **Euler-Maruyama / Milstein** | Strong/weak convergence tests | Strong order 0.5, weak order 1.0 |
| **Heston MC + COS** | Price European options, compare COS vs MC | Price error < 1bp |
| **Adept AAD Greeks** | Delta, Gamma, Vega, Theta via AAD vs bump/reval | AAD 100× faster, accuracy 1e-12 |
| **Greeks Verification** | Delta, Gamma, Vega, Theta, Rho for European | Finite diff match < 1e-6 |

---

## 🛠️ Build Config

```bash
# Adept requires C++17, link with -ladept
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=17
# Add to CMakeLists.txt:
# find_package(Adept REQUIRED)
# target_link_libraries(your_target Adept::Adept)
```

---

## 📚 After This → `09_System_Design/`
