
# EXP-7-Upcounter

## EXPERIMENT 7
### DESIGN AND VERIFICATION OF A 4-BIT SYNCHRONOUS UP-COUNTER

## Aim

To develop a 4-bit synchronous up-counter using Verilog HDL and verify its counting sequence through simulation and waveform observation.

## Theory / Overview

A synchronous up-counter is a sequential digital circuit that increases its binary count by one whenever an active clock edge occurs. All the flip-flops receive the same clock signal, allowing the counter stages to change together.

The counter designed in this experiment uses four bits and can represent sixteen different states, starting from 0000 and ending at 1111. After reaching the maximum count, it automatically returns to 0000 and begins counting again.

An enable signal (en) is used to control the counting operation. When enable is HIGH, the counter advances to the next state. When enable is LOW, the current count is maintained.

The design also includes an active-HIGH asynchronous reset, which clears the counter output to zero immediately when activated.

## Functional Description

The counter operates according to the following conditions at every rising edge of the clock:

- When rst = 1, the count is cleared to 0000.
- When rst = 0 and en = 1, the count increases by one.
- When rst = 0 and en = 0, the existing count is retained.
- After reaching 1111, the next increment returns the counter to 0000.

**Counting Operation:**

```verilog
count <= count + 1;
```

## Files Used

| File Name | Description |
|---|---|
| up_counter.v | Contains the 4-bit up-counter design |
| tb.v | Generates clock, reset and enable inputs |
| up_counter.vcd | Stores the simulation waveform information |

## Design / RTL Program

## Testbench Program

## Operation / Truth Table

The following state transition table represents the counting sequence when enable is HIGH and reset is inactive.

<img width="406" height="205" alt="Counter State Transition Table" src="https://github.com/user-attachments/assets/f67141a6-9926-4baa-b4fc-af002e8f4824" />

The counter advances through all sixteen binary states before returning to its initial state.

## Simulation Procedure

### STEP 1 – Open Terminal

Launch the Linux terminal and navigate to the folder containing the experiment files.

### STEP 2 – Initialize Synopsys Environment

Load the required Synopsys environment:

```bash
source /synopsys/start.sh
```

### STEP 3 – Compile the Verilog Files

Compile the design and testbench using:

```bash
vcs up_counter.v tb.v -full64
```

After successful compilation, the executable file `simv` will be generated.

### STEP 4 – Execute the Simulation

Run the generated simulation executable:

```bash
./simv
```

The terminal displays the reset condition, clock, enable input and corresponding counter values in binary and decimal formats.

The waveform data is saved in:

`up_counter.vcd`

### STEP 5 – Launch DVE

Start the waveform viewer:

```bash
dve -full64 &
```

The DVE graphical interface will open for signal inspection.

## DVE Waveform Verification

Perform the following operations in DVE:

1. Expand the testbench hierarchy.
2. Identify the signals clk, rst, en and count[3:0].
3. Add these signals to the waveform window.
4. Run the simulation and observe the counter transitions.
5. Check that the count increases by one at every rising clock edge when enable is HIGH.
6. Verify that the counter retains its previous value when enable is LOW.
7. Observe the transition from 1111 to 0000 after the maximum count.
8. Activate the reset and confirm that the counter immediately returns to 0000, irrespective of the clock.

Compare the observed waveform with the expected state transition sequence.

## Expected Result

The 4-bit synchronous up-counter is implemented using Verilog HDL with the following counting behaviour:

**count(next) = count + 1**

This operation takes place when enable is HIGH and reset is inactive. The counter automatically returns to zero after reaching its maximum value.

The design is simulated using Synopsys VCS and its functionality is verified using Synopsys DVE.

## OUTPUT

## Viva-Voce Questions

1. What is the main purpose of a digital counter?
2. How many unique states can be represented using four binary bits?
3. What is the highest decimal value represented by a 4-bit counter?
4. Why must all flip-flops receive a common clock in a synchronous counter?
5. What is the meaning of counter initialization?
6. What is meant by a clock pulse?
7. How does an enable signal affect the operation of a counter?
8. What is the difference between a binary counter and a decade counter?
9. Why is a 4-bit counter also called a MOD-16 counter?
10. What happens when the counter reaches its maximum binary value?
11. What is the importance of the reset condition in sequential circuits?
12. Which Verilog data type is commonly used to represent a multi-bit counter?
13. What is the purpose of using a testbench to verify a counter?
14. Mention two applications of digital counters.

## Result

Thus, the 4-bit synchronous up-counter was successfully designed and implemented using Verilog HDL. Its counting sequence, enable operation and reset functionality were simulated using Synopsys VCS and verified through waveform analysis in Synopsys DVE.
