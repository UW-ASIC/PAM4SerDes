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

> **Data flow**
>
> - **In:** 1 wire @ 3.5 Gb/s (stage 3) or 1.75 Gb/s (stage 4), CMOS
> - **Out:** 2 wires @ half the rate, both updated on the falling clock edge
> - **Does:** Splits one lane into two. Earlier bit of each pair → `q0`, later bit → `q1`. Bit values never change, only timing does.

**Purpose:** the two slowest deserializer stages. Speed is easy here, so power is what matters: 48 of these in the receiver.

### Requirements

| Requirement | Value | Source |
|---|---|---|
| Stage 3 | 3.5 Gb/s in (285.7 ps per bit), clock 1.75 GHz | `demux2_cmos.va` header, `rx_deser_path.va` |
| Stage 4 | 1.75 Gb/s in (571.4 ps per bit), clock 0.875 GHz | `rx_deser_path.va` |
| Levels | 0 / 0.7 V, threshold 0.35 V | `demux2_cmos.va` (`vdd`, `vth`), [Receiver](README.md) |
| Timing window | clock-to-q + next setup ≤ 0.8 × bit: **228.6 ps** (stage 3), **457.1 ps** (stage 4) | timing derivations (20% headroom), not in the repo yet |
| Gate delay | FO4 = 7.986 ps × 1.85 = 14.77 ps | timing derivations |
| Count | 24 per path → 48 total | `rx_deser_path.va` |
| Neighbours | in from the inline CML-to-CMOS, out to the output register | [rx_deser_path](rx_deser_path.md) |
| Not specified yet | power, area, load, supply noise | — |

**Rough timing from cells we already have:** [div2_tspc](../Clocking/div2_tspc.md) is 30 ps clock-to-q, [dff_tspc_x8](../Clocking/dff_tspc_x8.md) has 15 ps setup. So ~45 ps of the 228.6 ps window. Lots of slack.

### Candidates

| Topology | How | Good | Bad |
|---|---|---|---|
| **TSPC flip-flops** | rising-edge flop grabs the earlier bit, falling-edge flop grabs the later bit, one extra latch holds the earlier bit until the falling edge | one clock wire, no static current, small. Same style as [div2_tspc](../Clocking/div2_tspc.md) and [dff_tspc_x8](../Clocking/dff_tspc_x8.md). ~1/10 the power of CML at 10 Gb/s in 65 nm (Wang & Lee). Shown up to 60 Gb/s from 0.6–1.2 V in 22 nm (Sadiye et al.) | dynamic nodes leak → lowest clock frequency; cares about clock edge rate |
| Static CMOS master-slave (C2MOS / TG) | same three-flop setup, static latches | works at any clock rate, robust | needs clk and clkb → double the clock wiring + skew; more transistors |
| Charge steering | steers a fixed charge instead of a constant current (Jung & Razavi) | faster than CMOS, way less power than CML | return-to-zero output needs another latch. Overkill at these rates |
| CML (reuse [demux2_cml](demux2_cml.md)) | same cell as stages 1–2 | already designed | constant tail current × 48 cells; needs CML clocks at 1.75 / 0.875 GHz, which [rx_clkgen](../Clocking/rx_clkgen.md) only makes in CMOS |

### Choice

**TSPC flip-flops.**

- ≤ 3.5 Gb/s is nowhere near TSPC's limit (13 Gb/s at fan-out 2 in 65 nm, Wang & Lee)
- no static power across 48 cells
- only needs the single CMOS clocks [rx_clkgen](../Clocking/rx_clkgen.md) already makes with TSPC dividers
- the leakage limit is covered: [div2_tspc](../Clocking/div2_tspc.md) is already spec'd down to 743.75 MHz, below stage 4's 0.875 GHz

### Cell structure

Five latches (schematic still to draw: `../img/demux2_cmos_tspc.svg`):

| Latch | Transparent when | In | Job |
|---|---|---|---|
| `ma` | clk low | `d` | master of the rising-edge flop |
| `sa` | clk high | `ma` | holds the earlier bit from the rising edge |
| `ra` | clk low | `sa` | moves the earlier bit to the falling edge → `q0` |
| `mb` | clk high | `d` | master of the falling-edge flop |
| `sb` | clk low | `mb` | holds the later bit → `q1` |

### Open questions

> **Gap: clock phase between stages 3 and 4.** [div2_tspc](../Clocking/div2_tspc.md) toggles 30 ps after the falling edge of `clk1p75`, which is the same edge stage 3's outputs change on. The ideal model is fine because its outputs switch instantly. A real flop with ~20–30 ps clock-to-q means stage 4 samples right as its data is changing. Simulate stages 3 + 4 together with the real divided clock.

- the inline CML-to-CMOS has zero delay in the model; its real delay eats into stage 3's window
- check the dynamic nodes hold for half a 0.875 GHz period (571 ps) at the fast-hot corner
- the timing derivations (0.8 window rule, FO4) need to go in the repo so these numbers have a source

### References

- H. Wang and J. Lee, "A 21-Gb/s 87-mW transceiver with FFE/DFE/analog equalizer in 65-nm CMOS technology," IEEE JSSC, vol. 45, no. 4, Apr. 2010. [PDF](http://cc.ee.ntu.edu.tw/~jrilee/publications/21GTRx_EQU_J.pdf)
- B. Sadiye, M. Iftekhar, W. Müller and J. C. Scheytt, "60-Gb/s 1:4 demultiplexer in 22-nm FD-SOI technology using TSPC logic: a circuit-to-system-level analysis and design," IEEE TVLSI, vol. 34, no. 2, pp. 366-378, Feb. 2026. [Summary](https://www.hni.uni-paderborn.de/en/sct/hall-of-fame/7-demux)
- B. Razavi, "TSPC logic [A circuit for all seasons]," IEEE Solid-State Circuits Magazine, Fall 2016. [PDF](https://www.seas.ucla.edu/brweb/papers/Journals/BRFall16TSPC.pdf)
- "9.5 Gb/s 20-channel 1:8 DEMUX for a coherent optical receiver DSPU ASIC input interface," Paderborn University (tree demux, last stage CMOS). [PDF](https://ei.uni-paderborn.de/fileadmin/elektrotechnik/fg/ont/docs/auto/publication/9.5_Gbits_20_Channel_18_DEMUX_for_a_Coherent_Optical_Receiver_DSPU_ASIC_Input_Interface.pdf)
- J. K. Jung and B. Razavi, "A 25-Gb/s 5-mW CMOS CDR/deserializer," IEEE JSSC, Mar. 2013 (charge steering). [PDF](https://www.seas.ucla.edu/brweb/papers/Journals/J&RMar13.pdf)

## Sizing research

*To be filled in by the owner once the topology is chosen.*

Target specs (with source), sizing method, device table, results against the targets, corners checked, open issues.
