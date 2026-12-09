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

> **Data flow**
>
> - **In:** 1 differential lane @ 14 Gb/s (stage 1) or 7 Gb/s (stage 2), CML
> - **Out:** 2 lanes @ half the rate, both updated on the falling clock edge
> - **Does:** Same job as [demux2_cmos](demux2_cmos.md), at the fast end of the tree. Earlier bit → `q0`, later bit → `q1`.

**Purpose:** the two fastest deserializer stages, right after the retimers. CML because of the speed: small differential swings switch faster than full CMOS logic.

### Requirements

| Requirement | Value | Source |
|---|---|---|
| Stage 1 | 14 Gb/s in (71.43 ps per bit), clock 7 GHz | `demux2_cml.va` header |
| Stage 2 | 7 Gb/s in (142.86 ps per bit), clock 3.5 GHz | `rx_deser_path.va` |
| Levels | each leg 0.3 V around `vdd` − 0.15 V | `demux2_cml.va` (`v_swing`, `v_cm`) |
| Timing window | clock-to-q + next setup ≤ 0.8 × bit: **57.1 ps** (stage 1), **114.3 ps** (stage 2) | timing derivations (20% headroom), not in the repo yet |
| Latch delay estimate | 1.5 × 3.956 = **5.934 ps** per CML stage | timing derivations (same number as `tpd` in `mux2_cml_hr.va`) |
| Supply | 0.7 V core, but the model defaults `vdd` to 1.0 V and nothing overrides it | docs [README](../README.md), `rx_deser_path.va` |
| Count | 6 per path → 12 total | `rx_deser_path.va` |
| Neighbours | in from [rx_dec_retime](rx_dec_retime.md), out to the inline CML-to-CMOS | [rx_deser_path](rx_deser_path.md) |
| Clock phase | stage 1 samples just after the 14 GHz rising edge, since the 7 GHz clock toggles there | `rx_top.va` header |
| Not specified yet | tail current, load, power, area, noise | — |

### Candidates

| Topology | How | Good | Bad |
|---|---|---|---|
| **5-latch master-slave CML** | two CML flops on opposite clock phases grab the earlier and later bit, a 5th latch holds the earlier bit until the falling edge | the standard one (Kehrer et al., 40 Gb/s). Outputs line up, which the next stage expects. Static latches work over a wide rate range (5–20 Gb/s, Zhang et al.) | 5 tail currents per cell, always on |
| 4-latch CML | just the two flops, no aligning latch | one less latch | outputs change half a clock apart → next stage has to sample each lane on a different edge |
| Low-voltage CML latch | 2 transistors stacked instead of 3, clock switches the tail or loads (Chalvatzis et al.) | fits a lower supply. Shown as a 40 Gb/s retiming flop in 90 nm from 1.2 V | not a demux, still above 0.7 V, fewer references |
| Charge steering | latches that steer a fixed charge (Atharav & Razavi) | way less power: their 56 Gb/s receiver's DFE + demuxes draw 5.8 mW total | return-to-zero output needs extra latches |
| TSPC for stage 2 (or both) | use [demux2_cmos](demux2_cmos.md) from 7 or 14 Gb/s down | no static current, no headroom problem at 0.7 V. 13 Gb/s at fan-out 2 in 65 nm (Wang & Lee), a TSPC tree up to 60 Gb/s from 0.6–1.2 V in 22 nm (Sadiye et al.) | CML-to-CMOS moves to the front of the tree; needs CMOS clocks at 3.5 / 7 GHz; not shown in FinFET yet |

Shunt peaking inductors can go on any of the CML loads if bandwidth runs short (Kehrer et al., Zhang et al.).

### Choice

**5-latch master-slave, static CML latches.**

- standard topology for these rates
- aligned outputs → matches what [rx_deser_path](rx_deser_path.md) assumes
- static latch keeps working if the data rate changes
- shunt peaking left out for now: 71.43 ps per bit is ~12× the latch delay estimate. Kept as an option for sizing

### Cell structure

Five CML latches (schematic still to draw: `../img/demux2_cml_5latch.svg`). Each latch = tail current source → clock pair steering it → a tracking pair (follows the input) or a cross-coupled pair (holds it), resistor loads to the supply.

| Latch | Transparent when | In | Job |
|---|---|---|---|
| `ma` | clk low | `d` | master of the rising-edge flop |
| `sa` | clk high | `ma` | holds the earlier bit from the rising edge |
| `ra` | clk low | `sa` | moves the earlier bit to the falling edge → `q0` |
| `mb` | clk high | `d` | master of the falling-edge flop |
| `sb` | clk low | `mb` | holds the later bit → `q1` |

### Open questions

> **Gap: supply and headroom.** The model runs at `vdd` = 1.0 V, so these lanes sit around 0.85 V, not 0.55 V like the rest of the CML. At 0.7 V a 3-high CML latch probably doesn't have room for a 0.3 V swing. Either give these cells a higher supply or go low-voltage.

> **Gap: maybe stages 1–2 should be TSPC.** Sadiye et al. run TSPC at 60 Gb/s from as low as 0.6 V, which gets rid of the static current and the headroom problem. If TSPC holds up at 14 Gb/s in ASAP7, all 6 CML cells per path go away (4 if only at 7 Gb/s). *Keeping CML for now.*

- no bias input on the model yet; which [Biasing](../Biasing/README.md) block feeds the 5 tail currents?
- clock-to-q is zero in the model; with a real delay, check the margin into stage 2 and into the CML-to-CMOS
- the timing derivations need to go in the repo

### References

- D. Kehrer, H.-D. Wohlmuth, H. Knapp, M. Wurzer and A. L. Scholtz, "40-Gb/s 2:1 multiplexer and 1:2 demultiplexer in 120-nm standard CMOS," IEEE JSSC, vol. 38, no. 11, pp. 1830-1837, Nov. 2003. [ResearchGate](https://www.researchgate.net/publication/2982383_40-Gbs_21_multiplexer_and_12_demultiplexer_in_120-nm_standard_CMOS)
- Zhang Changchun, Wang Zhigong, Shi Si and Li Wei, "A 20-Gb/s 1:2 demultiplexer in 0.18-µm CMOS," Journal of Semiconductors, vol. 30, no. 5, May 2009. [PDF](https://www.jos.ac.cn/fileBDTXB/oldPDF/08112401.pdf)
- "1V supply CMOS DEMUX for 40-Gb/s optical communication systems" (0.13 µm; authors and venue not verified). [ResearchGate](https://www.researchgate.net/publication/4350589_1V_supply_CMOS_DEMUX_for_40-Gbs_optical_communication_systems)
- T. Chalvatzis, K. H. K. Yau, R. A. Aroca, P. Schvan, M.-T. Yang and S. P. Voinigescu, "Low-voltage topologies for 40-Gb/s circuits in nanoscale CMOS," IEEE JSSC, 2007. [PDF](https://www.eecg.utoronto.ca/~sorinv/papers/theo_retimer_JSSC_07.pdf)
- B. Sadiye, M. Iftekhar, W. Müller and J. C. Scheytt, "60-Gb/s 1:4 demultiplexer in 22-nm FD-SOI technology using TSPC logic: a circuit-to-system-level analysis and design," IEEE TVLSI, vol. 34, no. 2, pp. 366-378, Feb. 2026. [Summary](https://www.hni.uni-paderborn.de/en/sct/hall-of-fame/7-demux)
- A. Atharav and B. Razavi, "A 56Gb/s 50mW NRZ receiver in 28nm CMOS," ISSCC 2021, paper 11.7. [PDF](https://www.seas.ucla.edu/brweb/papers/Conferences/Atharav_ISSCC2021.pdf)
- H. Wang and J. Lee, IEEE JSSC, Apr. 2010 (TSPC vs CML). [PDF](http://cc.ee.ntu.edu.tw/~jrilee/publications/21GTRx_EQU_J.pdf)

## Sizing research

*To be filled in by the owner once the topology is chosen.*

Target specs (with source), sizing method, device table, results against the targets, corners checked, open issues.
