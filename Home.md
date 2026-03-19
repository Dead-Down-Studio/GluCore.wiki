# Welcome to EZ Language

EZ Language is a simple, extensible programming language with native code integration capabilities.

## Current MVP Status (2026-03-19)

Verified working now:
- Interpreter path with typed variables (`int`, `float`, `boolean`, `string`, `void`), functions, returns, and unary minus
- Control flow in interpreter: `if / else if / else`, `while`, C-style `for`, `break`, `continue`
- Friend modules for `c`, `cpp`, and `python`
- C backend flow via `--emit-c`, `--build-native`, `--run-native`

Validation snapshot:
- Test suite: `26 PASSED, 0 FAILED, 1 XFAIL`
- Backend comparison script: `./scripts/compare_backends.sh` passes on `./tests/test_simple_printf.ez`

Known limitations:
- C/native backend is a subset and does not compile friend calls
- `foreach`, classes, and full `try/catch/finally` runtime behavior are incomplete

## Quick Start

Run your first EZ program:
```bash
./build/ez_main examples/demo.ez --run
```
Add `--verbose` for detailed output.

## Documentation

### Getting Started
- [[Quickstart]] – Run your first EZ program in 5 minutes
- [[Tour]] – Deeper feature tour

### Core Concepts
- [[Environment]] – Execution contexts
- [[Friend-Modules]] – Integrate native C/C++/Python code
- [[Functions]] – Function declarations and calls
- [[Types]] – Type system and type checking
- [[Expressions]] – Expression syntax and evaluation
- [[Visibility]] – Access control and modifiers

### Reference
- [[CLI]] – Command-line interface and flags
- [[Grammar]] – Language syntax specification
- [[Configuration]] – Project configuration
- [[Diagnostics]] – Error messages and warnings
- [[Nix]] – Nix package configuration

### Architecture
- [[Architecture-Overview]] – Compiler/interpreter pipeline
- [[Semantic-Pass]] – Validation and semantic checks
- [[Codegen]] – Code generation
- [[Design-Rationale]] – Design decisions

### Guides
- [[Embedding-Native-Code]] – Working with native modules
- [[Printing-And-Debugging]] – Debug your programs

### Contributing
- [[Setup]] – Development environment setup
- [[Style]] – Code style guidelines
- [[Roadmap]] – Future plans and milestones

### Additional Resources
- [[Glossary]] – Term definitions
- [[Changelog]] – Version history
