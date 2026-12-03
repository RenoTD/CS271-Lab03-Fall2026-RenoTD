# Lab 03: The Pipeline Detective

**Student name:** YOUR NAME HERE

## Instructions

1. Run `make sim` from the repository root.
2. Open the generated `dump.vcd` in Surfer.
3. Use Writeback and Execute signals to investigate the five mystery instructions.
4. Record what you observed. Explain any interpretation with evidence from the waveform.

## Clue collection

Use `WB_write_en` to locate each meaningful register write. At each event, record the cycle, destination register, and value. Register addresses may appear in hexadecimal or decimal. For example, `0xa` is register `X10`.

| Instruction # | Cycle reaching WB | Destination register (`WB_rd_addr`) | Value written (`WB_ex_out`) |
|---|---:|---|---:|
| 1 | 5 | 9 | 7 |
| 2 | 9 | 10 | 12 |
| 3 | 13 | 11 | 19 |
| 4 | 17 | 12 | 15 |
| 5 | 21 | 13 | 15 |


If a value does not match your expectations, record what appeared and check the signal format, scope, and cursor position before changing your answer.

## Datapath deduction

### Instruction 3

Inspect the Execute-stage activity for Instruction 3 and compare it with the corresponding Writeback result.

**What values entered the ALU? Identify the signals you used.**

> Answer: 7 and 12 entered the ALU from EX_exec_n (7), and EX_exec_m (12).

**What operation best explains those inputs and the result? Show the calculation or logical relationship.**

> Answer: It's an ADD, because 7+12 = 19, which is the ALU out

### Instruction 4

**What Execute-stage evidence supports your interpretation of Instruction 4?**

> Answer: alu_out = 15, EX_exec_n = 19, and EX_exec_m = 4, and since 19-4 = 15, it has to be SUB instruction

### Instruction 5

**What Execute-stage evidence supports your interpretation of Instruction 5?**

> Answer: EX_exec_n is 15, and EX_exec_7 is 7, and alu_out is 15. 

## Reading the waveform yourself

These questions require you to inspect your own waveform.

**1. What cycle does Instruction 1 reach Writeback? What cycle does Instruction 2 reach Writeback?**

> Instruction 1: at cycle 5
>
> Instruction 2: at cycle 9

**2. How many cycles apart are consecutive Writeback events? What in the program accounts for that spacing?**

> Answer: Pipelining. All instruction WB's are 4 cycles after the previous instruction's WB.

## Reconstructed instruction sequence

Write your best-supported assembly interpretation. Include the destination register and the source register or immediate for each instruction.

```assembly
// 1. LDR X9, #7
// 2. LDR X10, #12
// 3. ADD X11, X9, X10
// 4. SUB X12, X11, #4
// 5. CMP X13, X12, X9
```

## Evidence and confidence

Which signals gave you the strongest evidence? Where are you least certain, and what additional signal or observation would help you decide?

> Answer: I'm the least certain about the last one, but everything else I'm pretty confident about. The best signals were alu_out and the two EX_exec variables.
