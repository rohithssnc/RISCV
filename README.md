# RISC-V Lab: Sum of 1 to N

Compiling a C program with the RISC-V GNU toolchain and inspecting its assembly.

## Environment

- GitHub Codespaces
- Repository folder: `/workspaces/vsd-riscv2`

## 1. Go to the samples folder

```bash
cd /workspaces/vsd-riscv2/samples
ls
```

Files present:

```
1ton_custom.c  Makefile  load.S  sum1ton.c
```

## 2. Check the program with native GCC

```bash
cat sum1ton.c
gcc sum1ton.c -o sum1ton.out
./sum1ton.out
```

## 3. Compile for RISC-V

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
ls -ltr sum1ton.o
```

Output:

```
-rwxrwxrwx 1 root root 167512 Dec 16 17:39 sum1ton.o
```

| Option | Meaning |
|---|---|
| `-O1` | Basic optimization level |
| `-mabi=lp64` | ABI with 64-bit `long` and pointers |
| `-march=rv64i` | 64-bit RISC-V base integer instruction set |
| `-o sum1ton.o` | Output file name |

Note: because `-c` is not used, `sum1ton.o` is a linked executable despite the `.o` extension.

## 4. View the assembly

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

- `-d` disassembles the executable sections.
- Inside `less`, type `/<main>:` and press Enter to find `main`.
- Press `n` for the next match and `q` to quit.
