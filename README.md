# SWYNEX---Specify---logic
VLSI Design Internships Task 01 - Specify logic
Name: Pallavi Doddi

### Objective
To specify the logic of a simulated digital controller using practice-data.csv.

### Logic Found
I checked all 16 records. Output is 1 only in case T08, when reset=0, enable=1, input_a=1, and input_b=1. In all other cases, output is 0.

Logic Equation: output = (NOT reset) AND enable AND input_a AND input_b

### Truth Table
| Reset | Enable | Input A | Input B |  Output |
|---|---|---|---|---|
| 1 | X | X | X | 0 |
| 0 | 0 | X | X | 0 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 |

X means don't care.

### Clock and Reset Assumptions
1. Reset is active-high. When reset=1, output is 0.
2. Enable is active-high. When enable=0, output is 0.
3. Clock is not given in the data. I assume a synchronous system where output is checked on the clock edge.

### Validation Cases
| Case | Expected | Observed | Result | Evidence |
|---|---|---|---|---|
| T08: reset=0, enable=1, A=1, B=1 | 1 | 1 | Pass | Row T08 |
| T04: reset=0, enable=0, A=1, B=1 | 0 | 0 | Pass | Row T04 |
| T16: reset=1, enable=1, A=1, B=1 | 0 | 0 | Pass | Row T16 |

### Limitations
This is a fictional practice case. No real client data or personal information was used.
