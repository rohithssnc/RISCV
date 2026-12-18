# RISC-V Workshop: Day 1
## Introduction to RISC-V and the GNU toolchain

Terminal screenshots with `root@codespaces` are from my own runs. Slides and `kunalg` screenshots are from the VSD course material.


### 1.1 Introduction to RISC-V

#### From application to hardware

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

#### Assembly to machine code

The compiler turns C into instructions. The **assembler** encodes them as binary, which a RISC-V implementation executes.

![Assembler flow](images/assembler.png)

#### Instructions

RISC-V is an open instruction set built from a small base plus optional extensions.

| Set | Contents |
|---|---|
| RV64I | 64-bit base integer: add, subtract, logic, shifts, loads, stores, branches |
| M | Multiply and divide, such as `mulw` and `divw` |
| F, D | Single and double precision floating point |
| C | 16-bit compressed instructions |

With `-march=rv64i` there are no multiply or divide instructions, so the compiler uses library routines when it needs them at run time.

#### Pseudo instructions

These are convenient names that the assembler expands into real instructions.

| Pseudo | Real instruction | Meaning |
|---|---|---|
| `li a1,9` | `addi a1,zero,9` | Load a small constant (large ones need more instructions) |
| `mv a1,a0` | `addi a1,a0,0` | Copy a register |
| `ret` | `jalr zero,0(ra)` | Return |
| `j label` | `jal zero,label` | Jump |
| `beqz a5,label` | `beq a5,zero,label` | Branch if zero |

![Pseudo and base instructions](images/pseudo.png)

#### Instruction length

RV64I instructions are 4 bytes. The `swap.c` example below also shows 2-byte compressed instructions (C extension).

![swap.c disassembly and layout](images/swap.png)

### 1.2 Lab: GNU toolchain and Spike

#### Files

![samples folder](images/01-samples.png)

#### Program

```c
int i, sum=0, n=9;
for(i=1;i<=n;i++)
    sum = sum + i;
printf("Sum from 1 to %d is %d \n",n,sum);
```

Check: N(N+1)/2 = 9 x 10 / 2 = 45.

#### Run with native GCC

```bash
gcc sum1ton.c
./a.out
```

![Native output](images/02-native-output.png)

#### Compile for RISC-V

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

![Compilation](images/03-compile-o1.png)

#### Disassemble

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

In `less`, `/<main>:` searches and `q` quits. Ctrl+Z only suspends it (shown as `Stopped`).

![main compiled with -O1](images/04-main-o1.png)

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

#### Compare with -Ofast

![main compiled with -Ofast](images/05-compile-ofast.png)

#### Spike simulation and debugging

Spike is a RISC-V ISA simulator. `pk` (proxy kernel) provides the basic services the program needs.

```bash
spike pk sum1ton.o
spike -d pk sum1ton.o
```

![Spike output](images/06-spike-run.png)

| Debugger command | Action |
|---|---|
| `until pc 0 10184` | Run core 0 until the program counter reaches `main` |
| `reg 0 sp` | Show the stack pointer |
| Enter | Execute one instruction |
| `q` | Quit |

![Spike debug session](images/07-spike-debug.png)

`addi sp,sp,-16` lowers the stack pointer by 16 (hex 10).

### 1.3 Integer number representation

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

#### Lab: highest and lowest numbers

![Data types](images/datatypes.png)

| Type | Range |
|---|---|
| `unsigned int` | 0 to 4,294,967,295 |
| `int` | -2,147,483,648 to 2,147,483,647 |
| `unsigned long long int` | 0 to 2^64 - 1 |
| `long long int` | -2^63 to 2^63 - 1 |

#### Unsigned

Course program:

![Course unsigned program](images/course-unsigned-code.png)

`pow(2,64) - 1` is a `double`, too large for the integer type, so converting it is undefined in C. `limits.h` gives the exact limit.

![Unsigned limits](images/08-unsigned.png)

#### Signed

Course program:

![Course signed program](images/course-signed-code.png)

Its `(int)` cast limits both results to the 32-bit range, even though the variables are `long long`. My version below avoids this.

My runs (`-Ofast`, `spike pk`):

![My unsigned output](images/08-unsigned.png)

The unsigned result is the full 64-bit maximum, 18446744073709551615.

![My signed output](images/09-signed.png)

The signed run printed 2147483647 and -2147483648. These are 32-bit `int` limits, because the `(int)` cast truncates the value. Replacing `(int)` with `(long long int)` gives 9223372036854775807 and -9223372036854775808.

## Lab commands

Each heading names the screenshot to capture for that step.

Run everything in `/workspaces/vsd-riscv2/samples`. Check the tools first:

```bash
which spike pk iverilog
```

#### Screenshot `05-compile-ofast.png`
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton_fast.o sum1ton.c
riscv64-unknown-elf-objdump -d sum1ton_fast.o | less
```
Type `/<main>:`, capture `main`, then press `q`.

#### Screenshot `06-spike-run.png`
```bash
spike pk sum1ton.o
```
Expect `Sum from 1 to 9 is 45`.

#### Screenshot `07-spike-debug.png`
```bash
spike -d pk sum1ton.o
```
At the prompt, type these. The empty line means press Enter.
```
until pc 0 10184
reg 0 sp

reg 0 sp
q
```

#### Screenshot `08-unsigned.png`
```bash
cat > unsigned.c <<'EOF'
#include <stdio.h>
#include <limits.h>
int main() {
    printf("highest unsigned long long int is %llu\n", ULLONG_MAX);
    return 0;
}
EOF
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsigned.o unsigned.c
spike pk unsigned.o
```

#### Screenshot `09b-signed-fixed.png`
```bash
sed 's/(int)/(long long int)/g' signedHighest.c > signedFixed.c
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signedFixed.o signedFixed.c
spike pk signedFixed.o
```
Optional: shows the true 64-bit limits.

#### Screenshot `09-signed.png`
```bash
cat > signed.c <<'EOF'
#include <stdio.h>
#include <limits.h>
int main() {
    printf("highest long long int is %lld\n", LLONG_MAX);
    printf("lowest long long int is %lld\n", LLONG_MIN);
    return 0;
}
EOF
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signed.o signed.c
spike pk signed.o
```
