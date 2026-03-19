# Code Generation (C)

The C backend translates a supported subset of EZ into C and can optionally build/run a native binary.

Stages:
1. Parse and semantic-check source.
2. Emit C source to `<source_dir>/.ezenv/build/<stem>.c` with `--emit-c`.
3. Compile native binary to `<source_dir>/.ezenv/build/<stem>` with `--build-native`.
4. Execute compiled binary with `--run-native`.

Currently supported in C backend:
- Top-level variable declarations (`int`, `boolean`, `string`)
- Expression statements
- User function declarations with parameter lists and return statements
- Arithmetic/comparison/logical operators used in supported expressions
- Built-in `print`/`printf` mapping to C `printf`

Limitations:
- Friend calls are not lowered in the C path.
- Backend coverage is narrower than interpreter mode.
- Advanced control flow/forms are not fully lowered in the current C backend.

Roadmap:
- Generate wrappers for friend calls
- Expand control-flow lowering parity with interpreter mode
