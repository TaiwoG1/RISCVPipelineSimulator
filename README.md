# RISC-V Pipeline Simulator: Data Hazards, Forwarding & Branch Prediction

## Overview

A cycle-accurate simulator of a five-stage RISC-V pipeline (IM, Reg, ALU, DM, Reg), written in Python. The simulator executes RISC-V assembly programs with real register and memory values, then times every executed instruction clock cycle by clock cycle. It was used to measure how data hazards and branches slow a pipeline, and how much forwarding hardware, instruction rearrangement and branch prediction recover.

Five processor configurations were compared against each other:

- **Single-cycle baseline** with CPI = 1 and a 2.0 ns clock
- **Pipeline without forwarding**, where the hazard detection unit inserts stalls
- **Rearrangement without forwarding**, where independent instructions are scheduled into the stall slots
- **Pipeline with forwarding** through paths A, B and C
- **Forwarding and rearrangement** combined

All pipeline configurations use a 0.6 ns clock. Branches can be handled with five policies: stall, predict not taken, predict taken, a 1-bit dynamic predictor and a 2-bit dynamic predictor.

## Key Components & Technologies:

- **Python 3** for the simulator, the experiment scripts and the unit tests
- **Matplotlib** for timing diagrams and result graphs
- **RISC-V assembly** input with registers x0 to x31 and ABI names (a0, t0, s0, ...), labels, pseudo-instructions and initial register and memory values
- **Two-step simulation:** functional execution produces the dynamic instruction trace and the real branch outcomes, and the timing engine then assigns each instruction its IM, Reg, ALU, DM and Reg cycles
- **Hazard detection unit** that holds an instruction until its operands are ready, so earlier stalls are never counted twice
- **Forwarding unit** with path B (ALU to ALU), path A (DM stage to ALU) and path C (into the DM stage for store data)
- **Instruction scheduler** that only reorders within a basic block and never breaks a RAW, WAR or WAW dependency or the order of memory operations around a store
- **Branch predictors** with static policies and 1-bit and 2-bit dynamic tables indexed per branch
- **unittest** suite of 23 tests

## Project Steps & Highlights:

- **Lecture validation:** Every timing-diagram example from the course was encoded as a RISC-V program and reproduced exactly, including the clock cycles needed, the penalty, the CPI and the forwarding path used for each value.
- **Timing diagrams:** The simulator draws stage-by-stage diagrams in the IM, Reg, ALU, DM, Reg format, with stalls shown as nop rows and forwarding paths marked with arrows.

  ![Timing diagrams for lw, sub, addi, sw, ori](figures/exp1_timing_ex3_lw_sub_addi_sw_ori.png)
  *Lecture example timed three ways: no forwarding (13 CC), rearranged without forwarding (9 CC) and forwarding (10 CC).*

- **Safe rearrangement:** The scheduler found the same instruction order as the lecture solution (lw, addi, ori, sub, sw) and removed every stall without forwarding hardware. The original and rearranged programs are executed and their final registers and memory compared, and the tests check this on 3,000 generated programs.
- **Random program study:** Tens of thousands of random programs made of add, sub, lw and sw were generated with a controllable dependency probability and run through every configuration.
- **Branch study:** Five loop workloads (for loop, array sum, while loop, nested loop and bubble sort) were run with each branch policy.
- **Reproducibility:** All random experiments use fixed seeds, so every run regenerates the same numbers, CSV files and figures.

## Results:

Results for 50,000 random programs of ten instructions each, with dependency probability 0.5 (seed 2026):

| Configuration | Mean penalty (CC/program) | CPI | Time (ns) | Speedup |
|---|---|---|---|---|
| Single-cycle baseline | n/a | 1.000 | 20.00 | 1.00x |
| No forwarding | 5.029 ± 0.020 | 1.503 | 9.02 | 2.22x |
| Rearrangement, no forwarding | 2.981 ± 0.020 | 1.298 | 7.79 | 2.57x |
| Forwarding | 0.601 ± 0.007 | 1.060 | 6.36 | 3.14x |
| Forwarding and rearrangement | 0.189 ± 0.004 | 1.019 | 6.11 | 3.27x |

CPI follows the course convention, CPI = (CC - 4) / IC, and time = IC x CPI x clock period. The ideal speedup under these clock periods is 2.0 / 0.6 = 3.33x. The ± values are 95% confidence intervals.

![Evaluation of 50,000 random programs](figures/evaluation_50000_rounds.png)
*Execution time, CPI, speedup, penalty distribution, running average and stall breakdown for the 50,000-program run.*

![CPI vs dependency probability](figures/exp2_cpi_vs_dependency.png)
*CPI rises with the dependency probability in every configuration. Forwarding gives the largest reduction.*

![Penalty breakdown](figures/exp3_penalty_breakdown.png)
*Forwarding removes all ALU-use stalls. On the loop programs, branch penalties become the main cost.*

![Branch prediction results](figures/exp5_branch_prediction.png)
*CPI and misprediction rate for the five branch policies on the loop programs.*

Fill-adjusted CPI and wrong predictions (in parentheses) with forwarding enabled:

| Workload | Instructions | Branches | Stall | Not taken | Taken | 1-bit | 2-bit |
|---|---|---|---|---|---|---|---|
| for_sum | 45 | 21 | 1.93 (21) | 1.49 (11) | 1.44 (10) | 1.09 (2) | 1.13 (3) |
| nested_loop | 540 | 72 | 1.39 (72) | 1.35 (63) | 1.15 (9) | 1.19 (18) | 1.17 (13) |
| bubble_sort | 646 | 232 | 1.82 (232) | 1.51 (131) | 1.41 (101) | 1.25 (47) | 1.22 (38) |

No single branch policy won everywhere. The 1-bit predictor was best on the simple loop, the 2-bit predictor was better on the nested loop and bubble sort, and static predict taken was best on the nested loop because its branches are taken seven times out of eight.

Additional figures cover speedup per workload (`exp4_speedup.png`), convergence of the averages (`exp6_convergence.png`) and a sample size study with a comparison against the initial prototype (`exp7_rounds_v1_vs_v2.png`). All numbers are collected in [results/summary.md](results/summary.md).

## How to Run:

Requires Python 3.8 or newer.

```
pip install -r requirements.txt
```

Interactive control panel:

```
python3 pipeline_evaluator_v2.py
```

The control panel offers four modes: random program evaluation, lecture examples with timing diagrams, branch prediction on the loop programs, and running any RISC-V assembly file.

Command-line examples:

```
python3 pipeline_evaluator_v2.py --rounds 10000 --instructions 10 --dep 0.5
python3 pipeline_evaluator_v2.py --lecture
python3 pipeline_evaluator_v2.py --loops
python3 pipeline_evaluator_v2.py --file programs/loops/bubble_sort.s --branch 2bit
```

| Option | Meaning |
|---|---|
| `--rounds N` | number of random programs to evaluate |
| `--instructions N` | instructions per random program |
| `--dep P` | dependency probability, from 0 to 1 |
| `--seed N` | random seed (default 2026) |
| `--branch` | `stall`, `not_taken`, `taken`, `1bit` or `2bit` |
| `--style` | timing diagram style: `nop` rows or `stall` cells |
| `--no-plot` | skip saving the evaluation graphs |

Run the tests and regenerate every figure and table:

```
python3 -m unittest -v test_pipeline_v2
python3 run_experiments_v2.py
```

Example assembly input (`programs/loops/for_sum.s`):

```
        addi s0, zero, 0
        addi t0, zero, 0
        addi t1, zero, 10
loop:   bge  t0, t1, exit
        add  s0, s0, t0
        addi t0, t0, 1
        beq  zero, zero, loop
exit:   addi s1, s0, 0
```

## Repository Structure:

```
pipeline_evaluator_v2.py   simulator, models, predictors, timing diagrams, control panel
run_experiments_v2.py      runs all experiments and saves figures and CSV results
test_pipeline_v2.py        23 unit tests
programs/lecture/          lecture timing examples with expected values
programs/loops/            loop workloads for the branch study
figures/                   result graphs (.png) and vector versions (.pdf)
results/                   CSV data and summary.md
```

## Background:

The project started from a CS 5375 Computer Architecture group assignment on pipeline simulation. This repository is my own implementation, extended with the cycle-accurate timing engine, safe instruction scheduling, branch predictors, the experiment pipeline and the test suite.

## Outcomes & Learning:

- Gained a detailed understanding of how RAW dependencies turn into stall cycles, and why a load-use dependency still costs one cycle even with forwarding.
- Learned how much each hazard solution is worth in practice: forwarding cut the average data penalty by about 88%, and adding rearrangement brought the reduction to about 96%.
- Saw that rearrangement is only useful when it is safe, which required tracking RAW, WAR and WAW dependencies and memory ordering, and comparing final program state on thousands of generated programs.
- Found that branch prediction quality depends on the branch pattern, so a predictor has to be judged on more than one workload.
- Practiced building a reproducible experiment pipeline with fixed seeds, confidence intervals and automated tests, so every result in this repository can be regenerated from the code.

## Limitations:

- Clock periods are fixed assumptions, and the reported CPI and time exclude the four pipeline fill cycles.
- Branch outcomes come from functional execution, so wrong-path instructions are not simulated.
- Caches, memory latency and structural hazards are not modeled.
- Random programs use only add, sub, lw and sw, and the instruction set is a subset of RV32I.
