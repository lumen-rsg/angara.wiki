# The Angara Programming Language Guide

## Foreword: Philosophy

Angara is a modern, statically-typed systems programming language designed for clarity, safety, and performance. It compiles to human-readable C, providing a transparent and powerful bridge to existing low-level ecosystems.

The core philosophy of Angara rests on three pillars:

1.  **Explicit is Better than Implicit:** The language requires explicit type annotations (as <type>), making code self-documenting and easier to reason about. There are no complex, "magic" type inference rules that can obscure the programmer's intent.
    
2.  **Safety by Default:** Modern features like optionals (?), algebraic data types (enum), and a strict distinction between safe Angara code and the foreign interface provide strong compile-time guarantees against common errors like null pointer exceptions.
    
3.  **Pragmatic Interoperability:** Angara embraces the real world. Instead of reinventing every wheel, its first-class Foreign Function Interface (FFI) allows developers to directly and efficiently call into the vast, battle-tested ecosystem of C libraries, from libc to custom hardware drivers.