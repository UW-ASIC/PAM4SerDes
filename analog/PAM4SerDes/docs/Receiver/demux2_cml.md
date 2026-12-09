# demux2_cml

| Field | Value |
|---|---|
| Owner (from git history) | deaconsham |
| Kind | leaf (behavioural model) |
| Model | [`va/Receiver/demux2_cml.va`](../../va/Receiver/demux2_cml.va) |
| Used in | [rx_deser_path](rx_deser_path.md), six per path (two in stage 1, four in stage 2) |
| Section | [Receiver](README.md) |

## Architecture

CML 1:2 demultiplexer for the first two deserializer stages. The clock runs at half the input bit rate: the rising edge stores the earlier bit of a pair, and the falling edge puts it on `q0` and the input at that moment, the later bit, on `q1`. Both outputs change together.

In [rx_deser_path](rx_deser_path.md), with the default parameters (note the default `vdd` of 1.0 V): two in stage 1 (`clk7`, 14 to 7 Gb/s, inputs from the two [rx_dec_retime](rx_dec_retime.md)) and four in stage 2 (`clk3p5`, 7 to 3.5 Gb/s, outputs to the inline CML-to-CMOS conversion).

### Ports

| Port | Direction | Carries |
|---|---|---|
| `d_p`, `d_n` | input | Data in, differential, compared at 0 V difference |
| `clk_p`, `clk_n` | input | Clock at half the input bit rate |
| `q0_p/n` | output | The earlier bit of each pair |
| `q1_p/n` | output | The later bit of each pair |

### Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `vdd` | 1.0 V | Supply the output levels follow. Not overridden in the hierarchy |
| `v_swing` | 0.3 V | Swing of each output leg |
| `v_cm` | `vdd` - `v_swing`/2 | Output common mode |
| `tt` | 10 ps | Output rise and fall time |
| `init_q0`, `init_q1` | 0, 0 | Output bits at start-up |

**Not modelled:** clock-to-output delay (the output edge starts at the clock edge), setup and hold checks, jitter, noise, bias and supply pins.

**Checked by:** [`test/tb_datapath.sp`](../../test/tb_datapath.sp) (transmitter, flat test channel, receiver, ideal clocks).

## Topology research

Known from the model (defaults are assumptions to confirm):

- Stage 1: 14 Gb/s in, two 7 Gb/s lanes out, clock 7 GHz (`demux2_cml.va`, header)
- Stage 2: 7 Gb/s in, two 3.5 Gb/s lanes out, clock 3.5 GHz (`rx_deser_path.va`, instance lines)
- The clock runs at half the input bit rate; the earlier bit of each pair is stored on the rising edge, and both outputs change together on the falling edge (`demux2_cml.va`, header)
- Differential signals; each output leg swings 0.3 V around `vdd` - 0.15 V (`demux2_cml.va`, header and parameters `v_swing`, `v_cm`)
- Output edge 10 ps in the model (`demux2_cml.va`, parameter `tt`)
- Stage 1 samples just after the 14 GHz clock's rising edge, because the 7 GHz clock toggles there (`rx_top.va`, header)

### Notes

- Timing window: clock-to-q + next setup ≤ 0.8 × bit: 57.1 ps (stage 1), 114.3 ps (stage 2) (timing derivations, not in the repo yet)
- Latch delay estimate: 1.5 × 3.956 = 5.934 ps per CML stage (timing derivations, same as `tpd` in `mux2_cml_hr.va`)
- Supply: 0.7 V core, but the model defaults `vdd` to 1.0 V and nothing overrides it (docs [README](../README.md), `rx_deser_path.va`)
- Count: 6 per path, 12 in the receiver (`rx_deser_path.va`)
- In from [rx_dec_retime](rx_dec_retime.md), out to the inline CML-to-CMOS conversion ([rx_deser_path](rx_deser_path.md))
- Not specified yet: tail current, load, power, area, noise

### Candidate topologies

| Topology | Pros | Cons |
|---|---|---|
| 5-latch master-slave CML | the standard one (Kehrer et al., 40 Gb/s); outputs line up, which the next stage expects; static latch works over 5–20 Gb/s (Zhang et al.) | 5 tail currents always on; 3 transistors stacked, so headroom is tight at 0.7 V |
| TSPC for stages 1–2 | no static current; no headroom problem; TSPC demux tree up to 60 Gb/s, works from 0.6–1.2 V (Sadiye et al.); our TSPC cell passes 14 Gb/s in ASAP7 at 0.7 V ([demux2_cmos](demux2_cmos.md) Sizing) | CML-to-CMOS moves to the front of the tree; needs CMOS clocks at 3.5 / 7 GHz |

### Choice

- 5-latch master-slave, static CML latches (keeping CML for now)
  - standard topology for these rates
  - aligned outputs, which is what [rx_deser_path](rx_deser_path.md) assumes
  - static latch keeps working if the data rate changes
  - no shunt peaking: 71.43 ps per bit is ~12× the latch delay estimate
  - implement from: Zhang et al. 2009 (full text open, five latches)

### Schematic

- Block diagram: see Fig. 2 of Zhang et al. 2009
- Latch circuit: see Fig. 3 of Zhang et al. 2009
- Structure: 5 latches
  - `ma` (open clk low) → `sa` (open clk high) → `ra` (open clk low) → `q0`, the earlier bit
  - `mb` (open clk high) → `sb` (open clk low) → `q1`, the later bit
- Each latch: resistor loads → tracking pair (follows `d`) or cross-coupled hold pair → clock pair → tail current. Swing = I × R per leg

### Open questions

- Supply and headroom: model runs at `vdd` = 1.0 V, so these lanes sit around 0.85 V, not 0.55 V like the rest of the CML. At 0.7 V a 3-high latch has no room for a 0.3 V swing (measured, see Sizing research). Options: separate supply, low-voltage latch (Chalvatzis et al.), or TSPC
- Should stages 1–2 be TSPC? The TSPC cell passes 14 Gb/s in ASAP7 on its own ([demux2_cmos](demux2_cmos.md) Sizing), so all 6 CML cells per path could go. Still needs a 14 Gb/s CML-to-CMOS and CMOS clocks at 7 / 3.5 GHz
- No bias input on the model yet. [rx_bias](../Biasing/rx_bias.md) already makes `ib_demux[11:0]`, 100 µA per cell, but the wires end at the top level. The cell needs an `ib` pin and the wire run down to it ([Biasing](../Biasing/README.md))
- Clock-to-q is zero in the model; with a real delay, check the margin into stage 2 and into the CML-to-CMOS
- Timing derivations need to go in the repo

### References

- Zhang Changchun, Wang Zhigong, Shi Si and Li Wei, "A 20-Gb/s 1:2 demultiplexer in 0.18-µm CMOS," Journal of Semiconductors, vol. 30, no. 5, May 2009 (Fig. 2 block diagram, Fig. 3 latch). [PDF](https://www.jos.ac.cn/fileBDTXB/oldPDF/08112401.pdf)
- D. Kehrer, H.-D. Wohlmuth, H. Knapp, M. Wurzer and A. L. Scholtz, "40-Gb/s 2:1 multiplexer and 1:2 demultiplexer in 120-nm standard CMOS," IEEE JSSC, vol. 38, no. 11, pp. 1830-1837, Nov. 2003. [ResearchGate](https://www.researchgate.net/publication/2982383_40-Gbs_21_multiplexer_and_12_demultiplexer_in_120-nm_standard_CMOS)
- B. Sadiye, M. Iftekhar, W. Müller and J. C. Scheytt, "60-Gb/s 1:4 demultiplexer in 22-nm FD-SOI technology using TSPC logic: a circuit-to-system-level analysis and design," IEEE TVLSI, vol. 34, no. 2, pp. 366-378, Feb. 2026. [Summary](https://www.hni.uni-paderborn.de/en/sct/hall-of-fame/7-demux)
- T. Chalvatzis, K. H. K. Yau, R. A. Aroca, P. Schvan, M.-T. Yang and S. P. Voinigescu, "Low-voltage topologies for 40-Gb/s circuits in nanoscale CMOS," IEEE JSSC, 2007. [PDF](https://www.eecg.utoronto.ca/~sorinv/papers/theo_retimer_JSSC_07.pdf)

## Sizing research

- Doesn't work in ASAP7 at 0.7 V. The 3-high CML latch has no headroom and fails at every sizing tried
- Works at 1.0 V (the model's default `vdd`) with sizing D below, every corner tried
- Setup: ASAP7 r1p7 BSIM-CMG from OSNAP7 v0.2.1 (the version `.flows/env/osnap7.nix` pins), ngspice 45, l = 20 nm, sized in fins. Corners tt / ss / ff at −40, 27, 125 °C. Random bit pattern in, every output bit checked
- Power = average supply current × supply, start-up included, so it's an upper bound
- Clock driven with its common mode 0.3 V below the data's (the clock pair sits under the data pair), like a level-shifted CML clock buffer would

### Target specs

- Every bit right, earlier bit on `q0`, both outputs change on the falling edge (`demux2_cml.va`)
- 14 Gb/s (stage 1) and 7 Gb/s (stage 2)
- clock-to-q + next setup < 57.1 ps / 114.3 ps; one CML stage estimated 5.934 ps (timing derivations)
- 0.3 V per leg (0.6 Vppd) (`demux2_cml.va`, `v_swing`)
- 0.7 V core supply; model defaults to 1.0 V
- Load: one next-stage latch input per output

### Sizing method

- Swing first: I × R = 0.3 V
- Latch only regenerates if gm × R > 1, so the pairs need enough fins to switch all the tail current with a 0.3 V input
- Simulated each sizing bit by bit at 14 Gb/s, raised gm × R where it failed:

| Sizing | R | Tail | Pair fins (data, hold / clock) | Result |
|---|---|---|---|---|
| first | 1 kΩ | 300 µA | 4 / 4 | fails at 1.0 V and 0.7 V (19/28): gain < 1, outputs ~0.08 V |
| A | 2 kΩ | 150 µA | 8 / 8 | 1.0 V tt, ss −40, ff −40 pass; ss 125 °C fails (8/20) |
| C | 1 kΩ | 300 µA | 16 / 12 | fails (6/8): more current at the same R doesn't raise the gain |
| D | 3 kΩ | 100 µA | 12 / 8 | every corner tried at 1.0 V passes; 0.7 V fails |

### Device table (sizing D)

| Device | Job | Fins | Value |
|---|---|---|---|
| `Rp`, `Rn` | loads to the supply | | 3 kΩ each (ideal) |
| `Nt1`, `Nt2` | tracking pair | 12 each | |
| `Nh1`, `Nh2` | hold pair (cross-coupled) | 12 each | |
| `Nc1`, `Nc2` | clock pair | 8 each | |
| `Ntail` | tail, 100 µA | 4 | mirror ×2 from `Nd` |

- That's one latch, ×5 per cell, all `rvt`
- Plus one mirror diode `Nd` (2 fins) fed 50 µA
- 36 transistors, 10 resistors, 342 fins per cell
- ~0.55 mW per cell at 1.0 V by design (5 × 100 µA + 50 µA)

### Results against the targets

| Rate | Supply | Corner | Errors | Worst clock-to-q | Power (cell + 2 load stages) |
|---|---|---|---|---|---|
| 14 Gb/s | 1.0 V | tt 27 °C | 0 / 16 | 4.7 ps | 0.65 mW |
| 14 Gb/s | 1.0 V | ss 125 °C | 0 / 16 | 5.0 ps | 0.60 mW |
| 14 Gb/s | 1.0 V | ss −40 °C | 0 / 16 | 4.5 ps | 0.63 mW |
| 14 Gb/s | 1.0 V | ff −40 °C | 0 / 16 | 4.4 ps | 0.69 mW |
| 7 Gb/s | 1.0 V | tt 27 °C | 0 / 16 | 4.9 ps | 0.65 mW |
| 14 Gb/s | 0.7 V | tt 27 °C | 8 / 16 | 10.3 ps | 0.22 mW (tails starved) |

- 4.4–5.0 ps clock-to-q, inside the 5.934 ps estimate and way inside 57.1 ps. No peaking needed
- At 0.7 V the tails collapse (0.22 vs ~0.65 mW): data common mode at 0.55 V leaves nothing for the clock pair and tail
- vs TSPC: [demux2_cmos](demux2_cmos.md) passes 14 Gb/s from 0.7 V with 5–11 µW, 50–100× less power

### Corners checked

- 1.0 V: tt 27, ss −40, ss 125, ff −40 at 14 Gb/s; tt 27 at 7 Gb/s
- 0.7 V: tt 27 (fails)
- Not checked: ff 125 °C, supply ±10%, mismatch, parasitics. Resistors are ideal (no resistor device in OSNAP7)

### Open issues

- 0.7 V doesn't work with this topology. Options: 1.0 V supply for these 12 cells, low-voltage 2-high latch (Chalvatzis et al.), or TSPC. Reopens the Topology choice
- Clock must arrive 0.3 V below the data common mode. Whatever makes `clk7` / `clk3p5` has to provide it: the two [div2_cml](../Clocking/div2_cml.md) dividers in [rx_clkgen](../Clocking/rx_clkgen.md), still ideal placeholders
- Bias: sized with a 50 µA reference, but [rx_bias](../Biasing/rx_bias.md) gives 100 µA per cell (`ib_demux`), so make the mirror 1:1 (diode 4 fins)
- ff 125 °C not run for sizing D
- Netlists and benches aren't in the repo yet
