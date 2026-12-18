# RISC-V Workshop: Day 2
## ABI and basic verification flow

Terminal screenshots with `root@codespaces` are from my own runs. Slides and `kunalg` screenshots are from the VSD course material.

### Application Binary Interface

A program reaches the hardware's registers through the ISA. The part of the ISA open to user programs, together with the rules for using it (register names, argument passing, system calls), forms the ABI.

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

### Memory allocation for doublewords

Memory is byte addressed, so each 64-bit element of an array is 8 bytes after the previous one. Element `i` is at `base + 8*i`. Element 2 is at offset 16.

### Load, add and store

To compute `A[1] = h + A[2]`, with the base of `A` in `x23` and `h` in `x24`:

```
ld  x8, 16(x23)    # load A[2]
add x8, x24, x8    # add h
sd  x8, 8(x23)     # store in A[1]
```

### Instruction formats

| Type | Example | Fields |
|---|---|---|
| R | `add rd, rs1, rs2` | funct7, rs2, rs1, funct3, rd, opcode |
| I | `ld rd, imm(rs1)`, `addi` | imm, rs1, funct3, rd, opcode |
| S | `sd rs2, imm(rs1)` | imm, rs2, rs1, funct3, imm, opcode |

### Why 32 registers

Each register field is 5 bits wide, and 2^5 = 32.

### Lab 1: calling assembly from C

The C program calls an assembly function `load`. By the ABI, the arguments arrive in `a0` and `a1`, and the result returns in `a0`.

Course version of the C file (N = 9):

![Course C program](images/course-1to9-c.png)

My copy of the file, before I changed `count` to 9:

![My C program](images/10-custom-c.png)

Assembly function `load` (course):

![load.S](images/course-load-s.png)

| Instruction | Meaning |
|---|---|
| `add a4,a0,zero` | Sum `a4` = 0 (`a0` is 0 from `main`) |
| `add a2,a0,a1` | Limit `a2` = `count`+1 |
| `add a3,a0,zero` | Counter `a3` = 0 |
| `loop: add a4,a3,a4` | Sum += counter |
| `addi a3,a3,1` | Counter += 1 |
| `blt a3,a2,loop` | Repeat while counter < limit |
| `add a0,a4,zero` | Put the result in `a0` |
| `ret` | Return to `main` |

#### Build and run

A build error I hit first, and its cause:

![Build errors](images/11-error.png)

- `spike` could not open `1ton_custom.o` because it had not been built.
- Native `gcc` was missing `load.S`, so `load` was an undefined reference.

Fix: compile both files together with the RISC-V compiler.

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1ton_custom.o 1ton_custom.c load.S
spike pk 1ton_custom.o
```

#### Disassembly

![Disassembly of main](images/12-custom-disasm.png)

- `main` starts at `100b0`; `load` is at `101bc`.
- `li a1,10` and `li a0,0` set the arguments (`count`+1 and 0), then `jal ra,101bc <load>` calls it.
- `mv a2,a0` moves the result into `a2` for `printf`, and `li a1,9` is `count`.
- `main` has (0x100e8 - 0x100b0) / 4 = **14 instructions**.

### Lab 2: run the C program on a RISC-V CPU

![Lab overview](images/course-cpu-lab.png)

A RISC-V CPU written in Verilog (PicoRV32) fetches a hex file of the compiled program from memory and displays the result.

```bash
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
cd riscv_workshop_collaterals/labs
chmod +x rv32im.sh
./rv32im.sh
```

`rv32im.sh` compiles with `-march=rv32im -mabi=ilp32`, converts the binary to a hex file, and simulates it with Icarus Verilog.

![Course clone step](images/course-clone.png)

Generated hex files: `firmware.hex` stores bytes (8-bit lines), and `firmware32.hex` stores 32-bit words, one instruction per line, as the testbench reads them.

![firmware.hex](images/14-firmware-hex.png)

![firmware32.hex](images/14-firmware32-hex.png)

The first words (`00000093` = `addi x1,x0,0`, `00000113` = `addi x2,x0,0`, and so on) clear the registers at start-up.

![Simulation output](images/15-picorv32-output.png)

### Lab 1 output and Spike check

Add your screenshots from steps 11 and 13 below here:

- `images/11-custom-run.png`: expected `Sum of number from 1 to 9 is 45`.
- `images/13-spike-args.png`: at `101bc`, `a0` = 0 and `a1` = 10.

## Lab commands

Each heading names the screenshot to capture for that step.

Run everything in `/workspaces/vsd-riscv2/samples`. Check the tools first:

```bash
which spike pk iverilog
```

#### Screenshot `10-source-files.png`
```bash
cat 1ton_custom.c load.S
```

#### Screenshot `11-custom-run.png`
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o custom.o 1ton_custom.c load.S
spike pk custom.o
```

#### Screenshot `12-custom-disasm.png`
```bash
riscv64-unknown-elf-objdump -d custom.o | less
```
Search `/<main>:` and `/<load>:`. Note the address of `load`.

#### Screenshot `13-spike-args.png`
```bash
spike -d pk custom.o
```
Use `101bc` for `load` (from your disassembly).
```
until pc 0 101bc
reg 0 a0
reg 0 a1
q
```

#### Screenshot `15-picorv32-output.png`
```bash
cd /workspaces
rm -rf riscv_workshop_collaterals
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
cd riscv_workshop_collaterals/labs
ls
cat rv32im.sh
chmod +x rv32im.sh
./rv32im.sh
```
If `iverilog` is missing, run `apt-get update && apt-get install -y iverilog` first.
