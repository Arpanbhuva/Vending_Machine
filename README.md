# Vending Machine Controller

A Finite State Machine (FSM) based Vending Machine Controller implemented in Verilog HDL. The system processes coin inputs, verifies the total amount, dispenses the selected item, and returns change if required — demonstrating digital logic design and sequential control. Simulated and verified using Intel Quartus.

---

## How It Works

1. User inserts coins — system accumulates the total amount
2. FSM verifies if the inserted amount meets the item price
3. If sufficient, the item is dispensed
4. If excess amount was inserted, change is returned
5. System resets to idle state, ready for the next transaction

---

## FSM Design

| State | Description |
|---|---|
| IDLE | Waiting for coin input |
| COLLECT | Accumulating inserted coins |
| CHECK | Verifying total against item price |
| DISPENSE | Dispensing the selected item |
| CHANGE | Returning excess change to user |
| RESET | Returning to idle after transaction |

---

## Project Files

| File | Description |
|---|---|
| `Vending_Machine.v` | Main FSM-based Verilog design |
| `Vending_Machine_Testbench.v` | Testbench for functional verification |
| `Stae Diagram.png` | FSM state transition diagram |
| `Simulation waveform_Functional.png` | Functional simulation waveform |
| `Simulation waveform_Timing_1.png` | Timing simulation waveform 1 |
| `Simulation waveform_Timing_2.png` | Timing simulation waveform 2 |
| `Testbench Waveform.png` | Testbench output waveform |

---

## State Diagram

![State Diagram](Stae%20Diagram.png)

---

## Simulation Waveforms

**Functional Simulation**

![Functional Waveform](Simulation%20waveform_Functional.png)

**Timing Simulation 1**

![Timing Waveform 1](Simulation%20waveform_Timing_1.png)

**Timing Simulation 2**

![Timing Waveform 2](Simulation%20waveform_Timing_2.png)

---

## Testbench Waveform

![Testbench Waveform](Testbench%20Waveform.png)

---

## Simulation Setup

**Tool:** Intel Quartus

**Steps to simulate:**

1. Clone the repository
   ```
   git clone https://github.com/Arpanbhuva/Vending_Machine.git
   ```

2. Open Quartus and create a new project

3. Add `Vending_Machine.v` as the design file

4. Add `Vending_Machine_Testbench.v` as the simulation testbench

5. Run Functional Simulation and Timing Simulation from the Processing menu

---

## Key Learnings

- FSM design for transaction-based control systems in Verilog HDL
- Coin accumulation logic and conditional state transitions
- Change calculation and dispensing logic at the hardware level
- Multi-stage timing simulation and waveform verification in Quartus

---

## Author

**Arpan Bhuva**  
ECE | Digital Design & RTL  
[GitHub Profile](https://github.com/Arpanbhuva)
