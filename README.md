# Vending Machine Controller in Verilog

This controller accepts coins worth **1, 2 or 5 units** and asserts `op` for a purchase costing **5 units**. Five FSM states encode the credit remaining toward the next purchase. There is one dispense output and no change-return port.

For example, inserting **2 → 2 → 2** leaves **1 unit** of credit after the machine dispenses an item. A subsequent 5-unit coin dispenses another item and preserves that 1-unit balance.

[RTL](Vending_Machine.v) · [Testbench](Vending_Machine_Testbench.v) · [Original state diagram](Stae%20Diagram.png) · [Waveforms](#waveforms)

## Interface

| Port | Direction | Behavior |
|---|---|---|
| `clk` | Input | Samples a coin on each rising edge |
| `rst` | Input | Active-high asynchronous reset clears credit and output |
| `in[2:0]` | Input | `001` = 1 unit, `010` = 2 units, `101` = 5 units |
| `op` | Output | Registered dispense indication |

Present a coin code for one rising edge per coin. Holding a valid code across several rising edges counts it repeatedly.

## State transitions

The design uses a single clocked block. Both the next credit and the registered output depend on the current credit and coin input. For a valid coin, the controller dispenses when the total reaches 5 and retains the remainder.

Each cell shows **next credit / op** immediately after the rising edge.

| Current credit | State bits | +1 | +2 | +5 |
|---:|:---:|:---:|:---:|:---:|
| 0 | `000` | 1 / 0 | 2 / 0 | 0 / 1 |
| 1 | `001` | 2 / 0 | 3 / 0 | 1 / 1 |
| 2 | `010` | 3 / 0 | 4 / 0 | 2 / 1 |
| 3 | `011` | 4 / 0 | 0 / 1 | 3 / 1 |
| 4 | `100` | 0 / 1 | 1 / 1 | 4 / 1 |

**Idle behavior matters.** From a legal state, unrecognized inputs including `000` preserve both registers. If a purchase is followed by idle cycles, `op` stays high. It is therefore unsafe to assume a one-cycle pulse. An illegal internal state recovers to zero credit with `op = 0` on the next rising edge.

## FSM diagram

Each state S0 through S4 represents the remaining credit. Labels show **coin / dispense output**. Asserting reset from any state immediately returns the controller to S0 and clears `op`.

```mermaid
stateDiagram-v2
    [*] --> S0
    S0 --> S1 : 1 / 0
    S0 --> S2 : 2 / 0
    S0 --> S0 : 5 / 1
    S1 --> S2 : 1 / 0
    S1 --> S3 : 2 / 0
    S1 --> S1 : 5 / 1
    S2 --> S3 : 1 / 0
    S2 --> S4 : 2 / 0
    S2 --> S2 : 5 / 1
    S3 --> S4 : 1 / 0
    S3 --> S0 : 2 / 1
    S3 --> S3 : 5 / 1
    S4 --> S0 : 1 / 1
    S4 --> S1 : 2 / 1
    S4 --> S4 : 5 / 1
```

## Worked transaction

Start with reset asserted, then release it before the first coin. The table gives expected RTL behavior.

| Rising edge | Input | Credit after edge | op | Interpretation |
|---:|:---:|---:|---:|---|
| 1 | `010` | 2 | 0 | First coin |
| 2 | `010` | 4 | 0 | One unit short |
| 3 | `010` | 1 | 1 | Dispense and retain one unit |
| 4 | `000` | 1 | 1 | Idle holds the previous output |
| 5 | `001` | 2 | 0 | Add one unit to the retained credit |

## Run an RTL simulation

The supplied testbench instantiates `EC61`, while the design declares `Vending_Machine`. The commands below use Icarus Verilog and create a corrected simulation copy in a temporary directory. The tracked sources stay unchanged.

```bash
git clone https://github.com/Arpanbhuva/Vending_Machine.git
cd Vending_Machine
work=$(mktemp -d)
sed 's/EC61 uut/Vending_Machine uut/' Vending_Machine_Testbench.v > "$work/tb.v"
cat > "$work/trace.v" <<'VERILOG'
module trace;
  Vending_Machine_Testbench tb();
  initial begin
    $dumpfile("vending.vcd");
    $dumpvars(0, trace);
    $monitor("t=%0t rst=%b clk=%b in=%b credit=%b op=%b",
             $time, tb.rst, tb.clk, tb.in, tb.uut.state, tb.op);
  end
endmodule
VERILOG
iverilog -g2012 -s trace -o "$work/sim" Vending_Machine.v "$work/tb.v" "$work/trace.v"
vvp "$work/sim"
```

Open `vending.vcd` in GTKWave. Inspect `trace.tb.uut.state` for the actual credit. The separate `state` register declared in the testbench is undriven.

For a GUI simulator, replace the instance in the testbench with the following line and select `Vending_Machine_Testbench` as the simulation top.

```verilog
Vending_Machine uut (.in(in), .op(op), .rst(rst), .clk(clk));
```

## Verification scope

The supplied testbench manually toggles the clock at uneven intervals and applies directed stimulus. It has no automated result checks. Reset release and some input changes coincide with rising edges, which can cause simulation races. The module-name correction resolves elaboration only.

For repeatable tests, drive inputs on falling edges and inspect the registered outputs after each rising edge settles. Check all 15 valid transitions above, idle after a dispense, repeated coin codes and asynchronous reset with credit remaining.

## Waveforms

The repository includes the following simulation captures. Compare them with the transition table when reviewing a new run.

![Functional simulation](Simulation%20waveform_Functional.png)

[Timing simulation 1](Simulation%20waveform_Timing_1.png) · [Timing simulation 2](Simulation%20waveform_Timing_2.png) · [Testbench waveform](Testbench%20Waveform.png)

## Author

[Arpan Bhuva](https://github.com/Arpanbhuva) · Electronics and Communication Engineering · Dharmsinh Desai University
