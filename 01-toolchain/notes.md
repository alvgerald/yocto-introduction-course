# Notes: Cross-Compiled C Application and Shared Library

## Toolchain

- Host: x86_64, Ubuntu 24.04
- Cross toolchain: Ubuntu's `gcc-aarch64-linux-gnu` package, `aarch64-linux-gnu-gcc` 13.3.0, with glibc for AArch64
- Prefix: `CROSS_COMPILE=aarch64-linux-gnu-`. For a Bootlin toolchain, set it to `aarch64-linux-` and put its `bin/` directory on `PATH`. `CROSS_COMPILE` is the only setting the Makefile needs.

## Build command

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
make clean && make
```

The default target `all` produces `hello` and `libmessage.so`. `make clean` removes both of them and every `*.o` file. The full, unedited log is in `build.log`, and `commands.txt` lists every command needed to reproduce the build and the checks.

## Build structure

| Step | Rule | Notes |
|---|---|---|
| Library object | `message.o: message.c message.h` | compiled with `-fPIC` |
| Shared library | `libmessage.so: message.o` | `-shared -Wl,-soname,libmessage.so` |
| App object | `main.o: main.c message.h` | ordinary compile |
| Executable | `hello: main.o libmessage.so` | `-L. -lmessage` (by name, never `message.c`) and `-Wl,-rpath,'$ORIGIN'` |

Because both objects depend on `message.h`, editing the header rebuilds them both. I checked this by running `touch message.h`.

## Questions

**Which compiler option produces position-independent code, and why is it used for shared-library objects?**
The option is `-fPIC`. The dynamic loader can map a shared library at a different address in each process, so its code must not depend on a fixed load address. With PIC, the code reaches global data and external functions through relative addressing, the GOT (Global Offset Table) and the PLT (Procedure Linkage Table). That lets the loader place the library anywhere without patching the `.text` section, so one read-only copy of the code can be shared by every process that uses it. On AArch64, the linker refuses to build a `.so` from objects that aren't PIC and contain absolute relocations.

**Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?**
The cross-compiler runs on x86_64 but produces AArch64 machine code. A successful build only shows that the toolchain could translate and link the code for the target. The host CPU can't execute ARM64 instructions, so `./hello` on the PC fails with `cannot execute binary file: Exec format error`. The binary also asks for the AArch64 dynamic loader `/lib/ld-linux-aarch64.so.1` and AArch64 libraries, which the host doesn't have.

## Dynamic linkage (from `verify.log`)

- **NEEDED entry for the library:** `hello` contains `(NEEDED) Shared library: [libmessage.so]`. The name comes from the library's SONAME, which is set with `-Wl,-soname,libmessage.so`.
- **Where `print_message` is undefined and defined:** in `hello`'s dynamic symbol table it is `FUNC GLOBAL DEFAULT UND print_message`, meaning undefined. In `libmessage.so` it is `FUNC GLOBAL DEFAULT 11 print_message`, defined in section 11 (`.text`).
- **Library that supplies the output routine:** `libc.so.6`. In `message.c`, GCC compiles a `printf`/`puts` call with a constant string ending in a newline into `puts`. `libmessage.so` lists `UND puts@GLIBC_2.17` and has `(NEEDED) libc.so.6`.
- **How the loader finds `libmessage.so` on another machine:** through `DT_RUNPATH` `$ORIGIN`, explained in the next section.

## Runtime-loader choice: `$ORIGIN` RUNPATH

Linking with `-lmessage` and finding the library at run time are separate steps. `-L. -lmessage` only tells the build-time linker where the library is. To handle run time, I link `hello` with `-Wl,-rpath,'$ORIGIN'`. That stores `RUNPATH [$ORIGIN]` in the dynamic section, and `ld-linux-aarch64.so.1` expands `$ORIGIN` to the directory that holds the executable.

I chose this over `LD_LIBRARY_PATH` for three reasons:
- `hello` works from any directory, provided `libmessage.so` sits next to it. You don't need to set an environment variable or edit a wrapper script before running it.
- No absolute path from the build host is stored in the binary. I checked with `readelf -d`.
- It is self-documenting: anyone can check it with `readelf -d hello`.

In the Makefile, `$$ORIGIN` passes a literal `$ORIGIN` through make, and the single quotes stop the shell from expanding it. If `LD_LIBRARY_PATH` were preferred, it would still work, because the loader searches `LD_LIBRARY_PATH` before `RUNPATH`. The command would be `LD_LIBRARY_PATH=. ./hello`.

## Problems solved

- **Escaping `$ORIGIN`:** a plain `-Wl,-rpath,$ORIGIN` loses the `$ORIGIN` text, either in make (as `$O` + `RIGIN`) or in the shell (as an empty variable). Writing `'$$ORIGIN'` keeps the literal string.
- **NEEDED name:** without a SONAME, the NEEDED entry would record whatever path the linker was given. Setting `-soname,libmessage.so` makes it the bare name, so it resolves through RUNPATH.
- **Running on the host:** as expected, `./hello` on the x86_64 host fails with `Exec format error`. As the assignment says, I didn't use QEMU.

## Optional target run

Not done: no ARM64 hardware was available. The commands to use are listed in the OPTIONAL section of `commands.txt`. The expected output is `Hello from a shared library!`.
