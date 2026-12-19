# 02_OOP_RAII — Episodes 16–45

**Topics:** Classes, Constructors/Destructors, Member Init Lists, `this`, Access Specifiers, `const`, `static`, Operator Overloading, Inheritance, Polymorphism, `virtual`, `override`, `final`, Abstract Classes, Smart Pointers (`unique_ptr`, `shared_ptr`, `weak_ptr`), RAII, Rule of 5/0, Move Semantics, Perfect Forwarding.

**Practice Focus:**
- Design `Portfolio` class with RAII, move-only semantics
- Implement `Strategy` base class + derived strategies
- Smart pointer ownership graphs, zero leaks
- Rule of 5 vs Rule of 0 decisions

**Episodes:** 16–45  
**Build:** Same production flags + sanitizers

---

## Key Exercises
- `Portfolio` with `vector<unique_ptr<Position>>`
- `Order` with comparison operators (`==`, `<`, `<<`)
- `Strategy` hierarchy with virtual destructor
- Move-only types, perfect forwarding
