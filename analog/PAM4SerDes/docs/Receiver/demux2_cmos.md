# demux2_cmos

| Field | Value |
|---|---|
| Owner (from git history) | deaconsham |
| Kind | leaf (behavioural model) |
| Model | [`va/Receiver/demux2_cmos.va`](../../va/Receiver/demux2_cmos.va) |
| Used in | [rx_deser_path](rx_deser_path.md), 24 per path (8 in stage 3, 16 in stage 4) |
| Section | [Receiver](README.md) |

## Architecture

CMOS 1:2 demultiplexer for the last two deserializer stages: the same function as [demux2_cml](demux2_cml.md) with single-ended, rail-to-rail signals. The clock runs at half the input bit rate: the rising edge stores the earlier bit of a pair, and the falling edge puts it on `q0` and the input at that moment, the later bit, on `q1`. Both outputs change together.

In [rx_deser_path](rx_deser_path.md), with the default parameters, which are for the 0.7 V supply: 8 in stage 3 (`clk1p75`, 3.5 to 1.75 Gb/s, inputs from the inline CML-to-CMOS conversion) and 16 in stage 4 (`clk0p875`, 1.75 to 0.875 Gb/s, outputs to the output register).

### Ports

| Port | Direction | Carries |
|---|---|---|
| `d` | input | Data in, CMOS |
| `clk` | input | Clock at half the input bit rate, CMOS |
| `q0` | output | The earlier bit of each pair |
| `q1` | output | The later bit of each pair |

### Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `vdd` | 0.7 V | Output high level |
| `vth` | `vdd`/2 | Data and clock threshold |
| `tt` | 10 ps | Output rise and fall time |
| `init_q0`, `init_q1` | 0, 0 | Output bits at start-up |

**Not modelled:** clock-to-output delay (the output edge starts at the clock edge), setup and hold checks, jitter, supply pins.

**Checked by:** [`test/tb_datapath.sp`](../../test/tb_datapath.sp) (transmitter, flat test channel, receiver, ideal clocks).

## Topology research

Known from the model (defaults are assumptions to confirm):

- Stage 3: 3.5 Gb/s in, two 1.75 Gb/s lanes out, clock 1.75 GHz (`demux2_cmos.va`, header)
- Stage 4: 1.75 Gb/s in, two 0.875 Gb/s lanes out, clock 0.875 GHz (`rx_deser_path.va`, instance lines)
- The clock runs at half the input bit rate; the earlier bit of each pair is stored on the rising edge, and both outputs change together on the falling edge (`demux2_cmos.va`, header)
- CMOS levels, single-ended, 0 to 0.7 V, threshold at half the supply (`demux2_cmos.va`, header and parameters `vdd`, `vth`)
- Output edge 10 ps in the model (`demux2_cmos.va`, parameter `tt`)

### Notes

- Timing window: clock-to-q + next setup ≤ 0.8 × bit: 228.6 ps (stage 3), 457.1 ps (stage 4) (timing derivations, not in the repo yet)
- Gate delay: FO4 = 7.986 ps × 1.85 = 14.77 ps (timing derivations)
- Count: 24 per path, 48 in the receiver (`rx_deser_path.va`)
- In from the inline CML-to-CMOS conversion, out to the output register ([rx_deser_path](rx_deser_path.md))
- Cells we already have: [div2_tspc](../Clocking/div2_tspc.md) is 30 ps clock-to-q, [dff_tspc_x8](../Clocking/dff_tspc_x8.md) has 15 ps setup, so ~45 ps of the 228.6 ps window. Lots of slack
- Not specified yet: power, area, load, supply noise

### Candidate topologies

| Topology | Pros | Cons |
|---|---|---|
| TSPC flip-flops | one clock wire; no static current; small; same style as [div2_tspc](../Clocking/div2_tspc.md) and [dff_tspc_x8](../Clocking/dff_tspc_x8.md); ~1/10 the power of CML at 10 Gb/s (Wang & Lee) | dynamic nodes leak, so there's a lowest clock frequency; cares about clock edge rate |
| Static CMOS master-slave (TG / C2MOS) | works at any clock rate; works at every corner | needs clk and clkb, so twice the clock wiring plus skew; more transistors |

### Choice

- TSPC flip-flops
  - ≤ 3.5 Gb/s is nowhere near TSPC's limit (13 Gb/s at fan-out 2 in 65 nm, Wang & Lee)
  - no static power across 48 cells
  - only needs the single CMOS clocks [rx_clkgen](../Clocking/rx_clkgen.md) already makes with TSPC dividers
  - leakage limit covered: [div2_tspc](../Clocking/div2_tspc.md) is already spec'd down to 743.75 MHz, below stage 4's 0.875 GHz
  - implement from: Sadiye et al. (TSPC demux tree), need the full text

### Schematic

- TSPC latch: see Fig. 11 of Wang & Lee 2010
- TSPC demux tree: see Sadiye et al. 2026
- Structure: 3 TSPC flops on one clock
  - `xa` (rising edge) grabs the earlier bit → `xr` (falling edge) → `q0`
  - `xb` (falling edge) grabs the later bit → `q1`
  - `xr` moves the earlier bit to the falling edge so both outputs change together. A single latch (open clk low) would do the same job: 5 latches instead of 6

### Open questions

- Clock phase stage 3 → 4: [div2_tspc](../Clocking/div2_tspc.md) toggles 30 ps after the falling edge of `clk1p75`, the same edge stage 3's outputs change on. Fine in the ideal model (outputs switch instantly); with a real clock-to-q, stage 4 samples soon after its data changes. Passes at tt, see Sizing research, open issues
- The inline CML-to-CMOS has zero delay in the model; its real delay eats into stage 3's window
- Do the dynamic nodes hold for half a 0.875 GHz period at fast-hot? Answered: yes, see Sizing research (1.75 Gb/s, ff 125 °C)
- Timing derivations (0.8 window rule, FO4) need to go in the repo

### References

- H. Wang and J. Lee, "A 21-Gb/s 87-mW transceiver with FFE/DFE/analog equalizer in 65-nm CMOS technology," IEEE JSSC, vol. 45, no. 4, Apr. 2010 (TSPC vs CML, Fig. 11 TSPC latch). [PDF](http://cc.ee.ntu.edu.tw/~jrilee/publications/21GTRx_EQU_J.pdf)
- B. Sadiye, M. Iftekhar, W. Müller and J. C. Scheytt, "60-Gb/s 1:4 demultiplexer in 22-nm FD-SOI technology using TSPC logic: a circuit-to-system-level analysis and design," IEEE TVLSI, vol. 34, no. 2, pp. 366-378, Feb. 2026. [Summary](https://www.hni.uni-paderborn.de/en/sct/hall-of-fame/7-demux)
- J. Yuan and C. Svensson, "High-speed CMOS circuit technique," IEEE JSSC, vol. 24, no. 1, pp. 62-70, Feb. 1989 (original TSPC)

## Sizing research

- Works in ASAP7 at 0.7 V, lots of margin
- Setup: ASAP7 r1p7 BSIM-CMG from OSNAP7 v0.2.1 (the version `.flows/env/osnap7.nix` pins), ngspice 45, l = 20 nm, sized in fins. Corners tt / ss / ff at −40, 27, 125 °C. Random bit pattern in, every output bit checked
- Power = average supply current × supply; most runs include the start-up from 0 V, so treat it as an upper bound

### Target specs

- Every bit right, earlier bit on `q0`, both outputs change on the falling edge (`demux2_cmos.va`)
- 3.5 Gb/s (stage 3) and 1.75 Gb/s (stage 4) (`rx_deser_path.va`)
- clock-to-q + next setup < 228.6 ps / 457.1 ps (timing derivations)
- 0.7 V, rail to rail, threshold 0.35 V (`demux2_cmos.va`)
- Dynamic nodes hold for half a 0.875 GHz period (571 ps) at fast-hot
- Load: each output drives one stage-4 cell = 2 flop inputs (`rx_deser_path.va`); bench used 2 inverters (2 fins) per output

### Sizing method

- Started from minimum devices (2 fins), checked against the targets, no change needed
- TSPC delay is set by the 2-device stacks, not width, so wider doesn't buy much
- Calibration: FO4 in these models at 0.7 V = 5.85 ps (tt), 6.69 ps (ss), 5.22 ps (ff). Faster than the 7.986 ps the derivations assume

### Device table

| Flop | Edge | In → out | Devices | Fins each |
|---|---|---|---|---|
| `xa` | rising | `d` → earlier bit | 9 TSPC + 2 output inverter | 2 |
| `xr` | falling | `xa` → `q0` | 9 TSPC + 2 output inverter | 2 |
| `xb` | falling | `d` → `q1` | 9 TSPC + 2 output inverter | 2 |

- All `rvt`, 33 devices, 66 fins per cell
- Rising-edge flop = Yuan–Svensson TSPC; falling-edge flop = its dual (n and p swapped). Both non-inverting

### Results against the targets

| Rate | Corner | Errors | Worst clock-to-q | Power |
|---|---|---|---|---|
| 3.5 Gb/s | tt 27 °C | 0 / 60 | 19.1 ps | 2.4 µW |
| 3.5 Gb/s | ss 125 °C | 0 / 60 | 21.6 ps | 1.3 µW |
| 3.5 Gb/s | ss −40 °C | 0 / 60 | 20.6 ps | 2.1 µW |
| 3.5 Gb/s | ff 125 °C | 0 / 60 | 16.4 ps | 1.7 µW |
| 3.5 Gb/s | ff −40 °C | 0 / 60 | 16.9 ps | 2.6 µW |
| 1.75 Gb/s | tt 27 °C | 0 / 60 | 19.2 ps | 1.2 µW |
| 1.75 Gb/s | ff 125 °C (leakage) | 0 / 20 | 16.4 ps | 2.5 µW |
| 1.75 Gb/s | ss 125 °C | 0 / 20 | 21.7 ps | 2.0 µW |
| 1.75 Gb/s | ss −40 °C | 0 / 20 | 20.7 ps | 1.7 µW |

- Worst clock-to-q is 21.7 ps, about 10% of the 228.6 ps window
- Slowest clock at fast-hot (worst leakage): no errors
- ~1–2.6 µW per cell, so ≤ ~0.13 mW for all 48
- Same cell, faster (for the [demux2_cml](demux2_cml.md) question):
  - 7 Gb/s: tt / ss 125 / ss −40 all pass, 18.8 / 21.4 / 20.2 ps
  - 14 Gb/s: tt / ss 125 / ss −40 / ff −40 all pass, 17.2 / 20.5 / 17.8 / 14.7 ps, 5–11 µW
  - 28 Gb/s: tt / ss 125 pass, 15.6 / 19.2 ps

### Corners checked

- 3.5 Gb/s: tt 27, ss / ff at −40 and 125 °C
- 1.75 Gb/s: tt 27, ss −40, ss 125, ff 125 (ff −40 not run)
- Not checked: supply ±10%, mismatch (no Monte Carlo models in OSNAP7), layout parasitics

### Open issues

- Stage 3 → 4 handoff: stage 4's clock comes ~30 ps after the falling edge of `clk1p75` ([div2_tspc](../Clocking/div2_tspc.md)), so stage 4 samples soon after stage 3's outputs change. Simulated stages 3 + 4 together at tt with that 30 ps clock: passes, 0 / 64 errors, stage 4 samples 11 ps after its data changes. Other corners and a real TSPC divider still to run
- Input edges were 15 ps here; the real CML-to-CMOS edge rate is unknown
- Supply ±10% not run
- Netlists and benches aren't in the repo yet
