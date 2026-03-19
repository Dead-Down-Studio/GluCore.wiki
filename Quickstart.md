# Quickstart

Goal: Run your first EZ program and a friend native module.

## 1. Create a file
`examples/hello.ez`:
```
env native;
print("Hello EZ");
```
Run:
```
./build/ez_main examples/hello.ez --run
```
CI-safe/non-interactive run:
```
./build/ez_main examples/hello.ez --run --no-env --non-interactive
```
Output (quiet):
```
Hello EZ
```

## 2. Add arithmetic
```
env native;
int x = 1 + 2 * 3;
print("x =", x);
```

## 3. Use a friend module
`examples/native_math.cpp` already provided; declare in `.ez`:
```
env native;
friend native_math: cpp as m;
print("sum:", m.add(3,2));
```
Build + run:
```
./build/ez_main examples/demo.ez --build --run
```
Verbose:
```
./build/ez_main examples/demo.ez --build --run --verbose
```

## 4. Try the C/native backend
Generate C:
```
./build/ez_main examples/math.ez --emit-c
```
Build native:
```
./build/ez_main examples/math.ez --build-native
```
Run native:
```
./build/ez_main examples/math.ez --run-native
```

Compare interpreter vs compiled-native outputs for a supported sample:
```
./scripts/compare_backends.sh ./tests/test_simple_printf.ez
```

Note: compiled backend is a subset and currently does not support friend calls.

## 5. Explore verbose mode
Quiet hides environment/build plan; verbose reveals them.

## 6. Next Steps
- Read [[Tour]] for incremental features
- See [[Friend-Modules]] for native integration details
