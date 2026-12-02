# Exp-7--Upcounter
# Design and Verification of a 4-bit Synchronous Up-Counter
## Aim
To design and verify a 4-bit Synchronous Up-Counter using Verilog HDL, and to observe its behaviour using a testbench and VCD waveform.

## Theory / Synopsis
A synchronous up-counter is a sequential circuit whose output increments by one on every active edge of a common clock, all flip-flops being clocked together (hence 'synchronous', as opposed to a ripple counter where each stage clocks the next). Here a 4-bit counter is realized, so the count cycles through 0000 to 1111 (0 to 15 in decimal) and then wraps around (overflows) back to 0000.

An enable input (en) is included so that the counter only increments when en = 1 and simply holds its value when en = 0. An active-high asynchronous reset clears the count to zero irrespective of the clock.

## Functional Description

On every rising edge of clk:

if (rst) count <= 4'b0000;

else if (en) count <= count + 1;   // increments, wraps 1111 -> 0000

else count <= count;                // holds present value

## Design / RTL Program



## Testbench Program




## Operation / Truth Table

State transition (en = 1, rst = 0 unless noted)

<img width="406" height="205" alt="image" src="https://github.com/user-attachments/assets/f67141a6-9926-4baa-b4fc-af002e8f4824" />

## Simulation Procedure

STEP 1 – Open Terminal
Open a terminal in the experiment folder. 

STEP 2 – Load Synopsys Environment
source /synopsys/start.sh

STEP 3 – Compile Using VCS
vcs up_counter.v tb.v -full64
If compilation is successful, VCS generates the simulation executable:
simv

STEP 4 – Run Simulation
./simv
The terminal displays the reset, clock, enable and the resulting count value (in binary and decimal) at every change (via $monitor). A VCD waveform file is also generated:
up_counter.vcd

STEP 5 – Open DVE
dve -full64
Other option:
dve -full64 &
A DVE environment will open.

## DVE Waveform Verification

In DVE:

●	Open the testbench hierarchy.

●	Locate the signals: clk, rst, en, count[3:0].

●	Add the signals to the waveform window.

●	Run / inspect the waveform.

●	Verify that count increments by 1 on every rising edge of clk while en = 1 and rst = 0.

●	Verify that count holds its present value whenever en = 0.

●	Confirm that count wraps from 1111 back to 0000 after the 16th enabled clock edge (overflow).

●	Confirm that count resets to 0000 immediately whenever rst = 1, independent of clk.

The waveform should agree with the state transition table.

## Expected Result

The 4-bit Synchronous Up-Counter was realized using Verilog HDL, with the characteristic behaviour:

count(next) = count + 1   (when en = 1), wrapping from 1111 to 0000

The design was compiled and simulated using Synopsys VCS, and the functionality was verified using DVE waveform analysis, matching the expected state transition table.

## Output

<img width="1600" height="900" alt="exp 7" src="https://github.com/user-attachments/assets/7c383877-6b62-45db-936d-9dd145337272" />


## Viva-Voce Questions

●	What is the difference between a synchronous counter and a ripple (asynchronous) counter?

●	What is the modulus of this counter, and how is it related to the number of bits?

●	What happens to the count value on overflow, and why is this called 'wrap-around'?

●	What is the purpose of the enable (en) input, and what would happen if it were removed?

●	How would you modify this design to create a down-counter?

●	How would you modify this design to create an up/down counter with a direction control input?

●	What is the difference between a synchronous and an asynchronous reset, and which one is used here?

●	Why is a VCD file generated, and what does $dumpvars(0, tb) do?

●	How would you extend this design to an 8-bit or a mod-10 (decade) counter?

## Result

Thus, the 4-bit Synchronous Up-Counter was designed, implemented using Verilog HDL, successfully simulated using Synopsys VCS, and verified using Synopsys DVE.

