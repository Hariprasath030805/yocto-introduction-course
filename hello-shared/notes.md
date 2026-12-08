# Homework 01 — Cross-Compiled C Application and Shared Library


## 1. Development Environment

- Host architecture: x86_64
- Host operating system: Ubuntu Linux
- Target architecture: AArch64 (ARM64)
- Cross-compiler: aarch64-linux-gnu-gcc
- GCC version: 15.2.0
- Build system: GNU Make

## 2. Build Procedure

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
make clean
make
```

The build generates an ARM64 executable named `hello` and a shared library named `libmessage.so`.

The clean build completed with exit status 0.

## 3. Position-Independent Code

The `-fPIC` compiler option generates position-independent code.

It allows shared-library code to execute at different virtual memory addresses without depending on a fixed loading address.

## 4. Cross-Compilation and Architecture

The application was cross-compiled on an x86_64 Linux host for an AArch64 Linux target.

Successful compilation does not guarantee native execution on the host because x86_64 and AArch64 use different instruction set architectures.

The `file` utility confirms that both generated artifacts use the AArch64 architecture.

## 5. Dynamic Library Dependency

The `NEEDED` entry for `libmessage.so` in the executable's ELF dynamic section confirms that the application depends on the shared library.

The executable also depends on `libc.so.6`.

## 6. Symbol Resolution

The `print_message` symbol is undefined in the executable and defined in `libmessage.so`.

The dynamic linker resolves this symbol using the shared library at runtime.

## 7. C Standard Library

The standard output routine used by the shared library is supplied by the GNU C Library, `libc.so.6`.

The compiler may optimize the `printf` call into an equivalent `puts` call.

## 8. Runtime Library Search Path

The executable is linked using:

```bash
-Wl,-rpath,'$ORIGIN'
```

The resulting ELF RUNPATH contains `$ORIGIN`, which represents the directory containing the executable.

Therefore, the runtime loader can locate `libmessage.so` when both files are placed in the same directory.

This avoids embedding an absolute path from the development host.

The `-lmessage` option establishes the library dependency during linking, while `$ORIGIN` helps locate the library during execution.

## 9. Verification Results

- Clean cross-compilation: Successful
- Build exit status: 0
- Executable architecture: AArch64
- Shared library architecture: AArch64
- Dynamic dependency: libmessage.so
- Runtime search path: $ORIGIN
- Exported function: print_message

## 10. Problems and Observations

No compilation or linking errors were encountered during the recorded clean build.

The optional physical ARM64 hardware test was not performed.

## 11. Conclusion

The application and shared library were successfully cross-compiled for AArch64 Linux. Host-side ELF inspection confirms the expected architecture, dynamic dependency, exported symbol and runtime library search path.
