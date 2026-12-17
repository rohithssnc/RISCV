# RISC-V Lab: Toolchain, ABI and Number Representation

Screenshots from the `codespaces` terminal are from my own run. Slides and `kunalg@kunalg-VirtualBox` screenshots are from the VSD course material, included for reference.

## Contents

1. [From application to hardware](#1-from-application-to-hardware)
2. [RISC-V instructions](#2-risc-v-instructions)
3. [Registers, memory and the ABI](#3-registers-memory-and-the-abi)
4. [Number representation](#4-number-representation)
5. [Lab: sum of 1 to N](#5-lab-sum-of-1-to-n)
6. [Simulating and debugging with Spike](#6-simulating-and-debugging-with-spike)
7. [Lab: highest and lowest numbers](#7-lab-highest-and-lowest-numbers)

## 1. From application to hardware

![Layers from application to hardware](images/abi-layers.png)

| Layer or boundary | Role |
|---|---|
| Application program | What the user runs, such as an email client |
| Standard libraries | Ready-made functions, such as those declared in `stdio.h` |
| API | The source-level interface between a program and its libraries |
| Operating system | Manages memory, files and devices |
| ISA | The instructions the processor understands (RISC-V, ARM, x86) |
| RTL | The hardware description that implements the ISA |
| Hardware | The physical layout on the chip |

The **ABI** (Application Binary Interface) is the binary-level contract: which registers carry arguments and results, how data types are sized and aligned, and how system calls are made. It lets separately compiled code work together.

### Assembly to machine code

The compiler turns C into instructions. The **assembler** encodes them as binary, which a RISC-V implementation executes.

![Assembler flow](images/assembler.png)

## 2. RISC-V instructions

RISC-V is an open instruction set built from a small base plus optional extensions.

| Set | Contents |
|---|---|
| RV64I | 64-bit base integer: add, subtract, logic, shifts, loads, stores, branches |
| M | Multiply and divide, such as `mulw` and `divw` |
| F, D | Single and double precision floating point |
| C | 16-bit compressed instructions |

With `-march=rv64i` there are no multiply or divide instructions, so the compiler uses library routines when it needs them at run time.

### Pseudo instructions

These are convenient names that the assembler expands into real instructions.

| Pseudo | Real instruction | Meaning |
|---|---|---|
| `li a1,9` | `addi a1,zero,9` | Load a small constant (large ones need more instructions) |
| `mv a1,a0` | `addi a1,a0,0` | Copy a register |
| `ret` | `jalr zero,0(ra)` | Return |
| `j label` | `jal zero,label` | Jump |
| `beqz a5,label` | `beq a5,zero,label` | Branch if zero |

![Pseudo and base instructions](images/pseudo.png)

### Instruction length

RV64I instructions are 4 bytes. The `swap.c` example below also shows 2-byte compressed instructions (C extension).

![swap.c disassembly and layout](images/swap.png)

## 3. Registers, memory and the ABI

![Registers and little-endian memory](images/abi-registers.png)

**XLEN** is the register width: 64 bits in RV64. There are 32 integer registers.

| Register | ABI name | Use |
|---|---|---|
| `x0` | `zero` | Always 0 |
| `x1` | `ra` | Return address |
| `x2` | `sp` | Stack pointer |
| `x3` | `gp` | Global pointer |
| `x4` | `tp` | Thread pointer |
| `x5`-`x7`, `x28`-`x31` | `t0`-`t6` | Temporaries |
| `x8`, `x9`, `x18`-`x27` | `s0`-`s11` | Saved registers |
| `x10`-`x17` | `a0`-`a7` | Arguments (`a0`, `a1` also return values) |

A value can be placed in a register directly, or stored in memory first and then loaded with `ld`.

**Little-endian:** the least significant byte is stored at the lowest address. A 64-bit value takes 8 consecutive byte addresses, so a doubleword at address `A` uses `A` to `A+7`.

## 4. Number representation

| Unit | Bits | Bytes |
|---|---|---|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

![A 64-bit doubleword](images/doubleword.png)

Bit 0 is the least significant and bit 63 the most significant.

- **Unsigned** 64-bit range: 0 to 2^64 - 1 (18,446,744,073,709,551,615).
- **Signed** 64-bit range (two's complement): -2^63 (-9,223,372,036,854,775,808) to 2^63 - 1 (9,223,372,036,854,775,807).
- In two's complement, bit 63 is the sign bit. To negate a number, invert all bits and add 1.
- Integer and floating-point values are encoded differently and use different instructions.

## 5. Lab: sum of 1 to N

### Files

![samples folder](images/samples.png)

### Program

```c
int i, sum=0, n=9;
for(i=1;i<=n;i++)
    sum = sum + i;
printf("Sum from 1 to %d is %d \n",n,sum);
```

Check: N(N+1)/2 = 9 x 10 / 2 = 45.

### Run with native GCC

```bash
gcc sum1ton.c
./a.out
```

![Native output](images/native-output.png)

### Compile for RISC-V

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
ls -ltr sum1ton.o
```

| Option | Meaning |
|---|---|
| `-O1` | Basic optimization |
| `-Ofast` | Aggressive optimization that may relax standards compliance |
| `-mabi=lp64` | `long` and pointers are 64 bits |
| `-march=rv64i` | Target the 64-bit base integer set |

![Compilation](images/compile.png)

### Disassemble

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

In `less`, `/<main>:` searches and `q` quits. Ctrl+Z only suspends it (shown as `Stopped`).

![Start of the disassembly](images/objdump-start.png)

![main compiled with -O1](images/main-o1.png)

**Instruction count:** (0x101b0 - 0x10184) / 4 = 44 / 4 = **11 instructions**.

| Instructions | What they do |
|---|---|
| `addi sp,sp,-16`, `sd ra,8(sp)` | Make stack space and save the return address |
| `li a2,45`, `li a1,9` | Load the sum and `n` as arguments |
| `lui a0,0x21`, `addi a0,a0,384` | Build the format string address, `0x21180` |
| `jal ra,10408 <printf>` | Call `printf` |
| `li a0,0` | Set the return value |
| `ld ra,8(sp)`, `addi sp,sp,16`, `ret` | Restore and return |

There is no loop: the compiler worked out the result (45) at compile time.

## 6. Simulating and debugging with Spike

Spike is a RISC-V ISA simulator. `pk` (proxy kernel) provides the basic services the program needs.

```bash
spike pk sum1ton.o
spike -d pk sum1ton.o
```

The course example uses N = 100 and `-Ofast`:

![Spike run](images/spike-run.png)

| Debugger command | Action |
|---|---|
| `until pc 0 100b0` | Run core 0 until the program counter is `100b0` |
| `reg 0 a2` | Show register `a2` |
| Enter | Execute one instruction |
| `q` | Quit |

Take the address for `until` from your own `objdump` output; here `main` starts at `10184`.

![Debug session](images/spike-debug.png)

![Stack pointer before and after](images/spike-sp.png)

- `lui a2,0x1` puts `0x1000` in `a2`, because `lui` loads a value shifted left by 12 bits.
- `addi sp,sp,-16` changes `sp` from `0x7f7e9b50` to `0x7f7e9b40`.

## 7. Lab: highest and lowest numbers

![Data types](images/datatypes.png)

| Type | Range |
|---|---|
| `unsigned int` | 0 to 4,294,967,295 |
| `int` | -2,147,483,648 to 2,147,483,647 |
| `unsigned long long int` | 0 to 2^64 - 1 |
| `long long int` | -2^63 to 2^63 - 1 |

### Unsigned

![Program using pow](images/unsigned-code.png)

![Outputs](images/unsigned-output.png)

- `pow(2,10) - 1` gives 1023.
- `pow(2,64) - 1` printed 18446744073709551615. `pow` returns a `double`, and converting an out-of-range `double` to an integer is undefined in C. The RISC-V result here is the maximum value.
- The last run printed 0, which is what a negative value gives on this target. Its source is not shown.

### Signed

![Signed program from the course](images/signed-code.png)

This version casts with `(int)`, which limits the results to the 32-bit range even though the variables are `long long`. A reliable version uses `limits.h`:

```c
#include <stdio.h>
#include <limits.h>

int main() {
    printf("highest long long int is %lld\n", LLONG_MAX);
    printf("lowest long long int is %lld\n", LLONG_MIN);
    printf("highest unsigned long long int is %llu\n", ULLONG_MAX);
    return 0;
}
```
