# Module 0 notes

- **Source code**: instructions I write for the computer, in readable text, saved in `.py` files.
- **Machine code**: 0s and 1s that the CPU understands directly.
- **Interpreter**: reads my code and runs it step by step (no separate machine-code file, unlike a compiler).
- **Bytecode**: an in-between form of my code (simple steps like LOAD_FAST, BINARY_OP). NOT machine code.
- **PVM (Python Virtual Machine)**: the part of CPython that reads each bytecode step and does it. It does not convert bytecode to machine code; it is already machine code itself.
- **CPython**: the standard Python interpreter, written in C. It has a compiler part (source → bytecode) and the PVM.
- **`__pycache__`**: folder where Python saves bytecode (`.pyc`) so it can skip converting again next time.
- **REPL**: the `>>>` prompt: Read, Eval, Print, Loop.

Chain: source code → (compiler part) → bytecode → PVM reads each step and does it.
Analogy: recipe → simple step list → chef follows the steps.
