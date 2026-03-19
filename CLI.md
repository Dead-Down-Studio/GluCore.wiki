# CLI Reference

Binary: `ez_main`

Flags:
- `--run` Execute interpreter
- `--build` Build friend modules
- `--plan` Show friend build plan only (no build)
- `--emit-c` Generate C source
- `--build-native` Generate C and compile native executable
- `--run-native` Generate, compile, and execute native executable
- `--prepare` Prepare Nix environment
- `--env-info` Print resolved environment info and exit
- `--no-env` Skip Nix environment activation
- `--non-interactive` Disable prompts and use safe defaults
- `--ignore-conflicts`, `-ic` Skip config/env conflict prompts
- `--json-diagnostics` Emit diagnostics as JSON
- `--quiet` Force quiet output
- `-v`, `--verbose` Show environment, friend plan, compile commands, evaluation results, variable state

Quiet vs Verbose Matrix:
| Feature | Quiet | Verbose |
|---------|-------|---------|
| Environment banner | hidden | shown |
| Friend build plan | hidden in normal run | shown |
| Compile/link commands | hidden | shown |
| Expression results (`=>`) | hidden | shown |
| Variable state | hidden | shown |

Examples:
```
./build/ez_main examples/demo.ez --run
./build/ez_main examples/demo.ez --build --run --verbose
./build/ez_main examples/demo.ez --run --no-env --non-interactive
./build/ez_main examples/math.ez --emit-c
./build/ez_main examples/math.ez --build-native
./build/ez_main examples/math.ez --run-native
./build/ez_main examples/demo.ez --env-info
```
