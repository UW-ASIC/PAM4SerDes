# dfe1_unrolled_hr

| Field | Value |
|---|---|
| Owner (from git history) | deaconsham |
| Kind | leaf (behavioural model) |
| Model | [`va/Receiver/dfe1_unrolled_hr.va`](../../va/Receiver/dfe1_unrolled_hr.va) |
| Used in | [rx_decision](rx_decision.md), once (`dfe`) |
| Section | [Receiver](README.md) |

## Architecture

One-tap, unrolled, half-rate decision feedback equalizer. The header writes the received signal as `r[n] = x[n] + alpha * x[n-1]`. The slicers compare against thresholds already shifted for every value the previous symbol could have had, and this block picks the right comparison afterwards, so no decision is fed back within a symbol period.

- References: `ref[g] = T_k + alpha * L_h` for slicer g = 12 x phase + 3 x h + k, with T_k = {-1, 0, +1} x `v_thr` and L_h = {-3, -1, +1, +3} x `v_level`. [rx_decision](rx_decision.md) leaves these outputs unconnected: each slicer's reference comes from its own [threshold_dac](threshold_dac.md).
- Selection: per phase, the 3 slicer outputs whose hypothesis h equals the level the other phase decided one unit interval earlier. They are that phase's thermometer code, and their sum is the level handed to the other phase.
- Timing: phase 0 samples on the rising clock edge and is resolved on the falling edge, reading phase 1's level; phase 1 samples on the falling edge and is resolved on the rising edge. Each selection reads a value that is not changing.

In [rx_decision](rx_decision.md): candidates from the 24 [slicer](slicer.md)s, thermometer code to the two [pam4_dec](pam4_dec.md), clock `clk14` from [rx_clkgen](../Clocking/rx_clkgen.md).

### Ports

| Port | Direction | Carries |
|---|---|---|
| `clk_p`, `clk_n` | input | 14 GHz CML clock |
| `cand_p[0:23]`, `cand_n[0:23]` | input | The 24 slicer decisions. Positive means the input is above that slicer's reference |
| `ref_p[0:23]`, `ref_n[0:23]` | output | The 24 ideal slicer references, as differential voltages. Not connected in `rx_decision` |
| `therm_p[0:5]`, `therm_n[0:5]` | output | Thermometer code, three bits per phase: index 3 x phase + k, at -`v_thr`, 0, +`v_thr` |

### Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `vdd` | 1.0 V | Supply the output levels follow. `rx_decision` sets 0.7 V |
| `v_swing` | 0.3 V | Swing of each output leg |
| `v_cm` | `vdd` - `v_swing`/2 | Common mode of the references and of the outputs |
| `alpha` | 0.08548 | The tap: first post-cursor / main cursor. Passed by `rx_decision`, like `v_level` and `v_thr` |
| `v_level` | 50 mV | PAM4 levels are -3, -1, +1, +3 times this |
| `v_thr` | 100 mV | Thresholds are -1, 0, +1 times this |
| `tt` | 10 ps | Output rise and fall time |
| `init_level` | 0 | Level assumed before the first symbol |

**Not modelled:** multiplexer delay and setup time on the candidates (the selection is instant), adaptation of `alpha` to the channel (it is a fixed parameter), supply pins.

**Checked by:** [`test/tb_datapath.sp`](../../test/tb_datapath.sp) (transmitter, flat test channel, receiver, ideal clocks).

## Topology research

> **Data flow**
>
> - **In:** 4 candidate thermometer codes per phase (12 slicer decisions) + the other phase's previous decision
> - **Out:** 1 thermometer code (ABC) per phase
> - **Does:** Uses the previous decision to pick which pre-computed candidate is correct. Cancels the 0.0855·x[n−1] tail without a subtraction in the critical loop.

**Purpose:** remove the first post-cursor that the CTLE leaves behind. The slicers already compared against every possible shifted threshold, so all this block does is choose.

### Requirements

| Requirement | Value | Source |
|---|---|---|
| Tap | r[n] = x[n] + α·x[n−1], **α = 0.08548** (first post-cursor / main cursor, after FFE + CTLE) | `dfe1_unrolled_hr.va` (`alpha`) |
| Threshold shifts | α × {−150, −50, +50, +150} mV = **{−12.82, −4.27, +4.27, +12.82} mV** | `dfe1_unrolled_hr.va` (`alpha`, `v_level`) |
| Slicers | 3 thresholds × 4 hypotheses × 2 phases = **24** | `dfe1_unrolled_hr.va`, [rx_decision](rx_decision.md) |
| Rate | half rate, each phase at 14 GBd, 1 UI = 35.71 ps | `dfe1_unrolled_hr.va` |
| Feedback loop | select must finish in 0.8 UI = **28.57 ps**; estimated select delay 5.934 ps | timing derivations, not in the repo yet |
| Slicer regeneration | 0.75 UI = 26.79 ps → sensitivity 2.58 mV | timing derivations |
| Decoder + retimer time | 2 UI − 5.934 = **65.49 ps** after the select | timing derivations |
| Thresholds as built | 6-bit [threshold_dac](threshold_dac.md), 5.206 mV steps over ±166.6 mV. Rounding moves the shifted thresholds by up to **2.41 mV** | `rx_decision.va` codes |
| Offset allowance | 5 mV per slicer | timing derivations, [slicer](slicer.md) (`offset`) |
| Not specified yet | power, area, slicer load, adapting α | — |

### Candidates

| Topology | How | Good | Bad |
|---|---|---|---|
| **Half-rate unrolled, 12 slicers/phase + 4:1 select** | each phase compares against all 12 shifted thresholds at once, the other phase's level picks 3 of them (Kasturia & Winters) | the loop only holds the select: 5.934 ps vs 28.57 ps. Nothing analog fed back | 4× the slicers of plain PAM4 (24 vs 6) → 4× VGA load, 24 DACs, more clock load |
| Direct DFE, summer before 3 slicers/phase | previous decision steers current into the summing node, then 3 slicers decide | 6 slicers, 6 DACs; tap can adapt | loop = slicer regen + summer = 26.79 + 5.934 = **32.7 ps > 28.57 ps**. Doesn't close with our slicer budget. Im et al. close it at 56 Gb/s PAM4 in 16 nm, with a much faster slicer |
| Summer inside the slicer (Wang & Lee) | tap current injected inside the flop | shorter loop than a separate summer | shown at 21 Gb/s NRZ full rate; slicer still regenerates inside the loop |
| Direct DFE + track-and-regenerate slicer | faster slicer lets the direct loop close (Chen, Kuo & Emami, 60 Gb/s PAM4, 28 nm) | keeps 3 slicers/phase | needs regen well under 0.75 UI |
| Reduced-comparator speculation (12 → 8 levels) | if h1 = 0.5·h0, some shifted thresholds land on top of each other and slicers get shared (Cevrero et al., ISSCC 2019) | ~1/3 fewer slicers; shared ones can also feed a baud-rate CDR | needs α = 0.5. Ours is 0.085, so the CTLE + FFE would have to reshape the channel |

**Select without decoding the level:** in a thermometer code, B tells you which half you're in. B = 0 → level 0 or 1 (A decides), B = 1 → level 2 or 3 (C decides). So each bit is a 2-level tree of 2:1 muxes: A picks h0/h1, C picks h2/h3, B picks between those. 3 trees per phase, one per thermometer bit. (One-hot weights 1−A, A−B, B−C, C also work but need the decode first.)

### Choice

**Half-rate loop-unrolled DFE, 12 slicers/phase + 4:1 select.**

- only candidate whose loop closes with our numbers: select alone is 5.934 ps vs the 28.57 ps budget; a direct DFE needs 32.7 ps
- reduced speculation needs α = 0.5, ours is 0.085
- cost: 4× the slicers, DACs and VGA load (24 vs 6)
- **revisit if** sizing shows the slicer regenerating well under 0.75 UI (~20 ps or less). Then the direct DFE closes like in Im et al. and saves 18 slicers

### Open questions

> **Gap: DAC rounding.** The 6-bit DACs move the shifted thresholds by up to 2.41 mV, about half the 5 mV offset allowance. Either live with it in the offset budget or give the DFE thresholds a finer DAC.

- the model's `ref` outputs aren't connected ([rx_decision](rx_decision.md) uses DACs instead). Drop them or use them?
- α is fixed. Channel variation would need adaptation (e.g. sign-sign LMS on an error slicer); neither the model nor [rx_decision](rx_decision.md) has it
- 24 slicer inputs on one VGA output; check against the 39.16 GHz per-stage CTLE/VGA bandwidth target
- slicer output common mode is 0.5 V vs 0.55 V for the other CML. The select only reads the difference, but a real CML select needs a defined common mode
- the timing derivations need to go in the repo

### References

- S. Kasturia and J. H. Winters, "Techniques for high-speed implementation of nonlinear cancellation," IEEE JSAC, vol. 9, no. 5, pp. 711-717, Jun. 1991 (loop unrolling).
- H. Wang and J. Lee, "A 21-Gb/s 87-mW transceiver with FFE/DFE/analog equalizer in 65-nm CMOS technology," IEEE JSSC, vol. 45, no. 4, Apr. 2010; the base paper's DFE reference. [PDF](http://cc.ee.ntu.edu.tw/~jrilee/publications/21GTRx_EQU_J.pdf)
- J. Lee et al., "Design of 56 Gb/s NRZ and PAM4 SerDes transceivers in CMOS technologies," IEEE JSSC, vol. 50, no. 9, Sep. 2015; the project's base paper. [PDF](https://cc.ee.ntu.edu.tw/~jrilee/publications/56G_NRZPAM4_J.pdf)
- Z. Li, M. Tang, T. Fan and Q. Pan, "A 56-Gb/s PAM4 receiver analog front-end with fixed peaking frequency and bandwidth in 40-nm CMOS," IEEE TCAS-II, vol. 68, no. 9, pp. 3058-3062, Sep. 2021 (half-rate 1-tap unrolled DFE). [ResearchGate](https://www.researchgate.net/publication/351029768_A_56-Gbs_PAM4_Receiver_Analog_Front-End_With_Fixed_Peaking_Frequency_and_Bandwidth_in_40-nm_CMOS)
- A. Cevrero et al., "A 100Gb/s 1.1pJ/b PAM-4 RX with dual-mode 1-tap PAM-4 / 3-tap NRZ speculative DFE in 14nm CMOS FinFET," ISSCC 2019, paper 6.1. [IBM](https://research.ibm.com/publications/61-a-100gbs-11pjb-pam-4-rx-with-dual-mode-1-tap-pam-4-3-tap-nrz-speculative-dfe-in-14nm-cmos-finfet)
- K.-C. Chen, W. W.-T. Kuo and A. Emami, "A 60-Gb/s PAM4 wireline receiver with 2-tap direct decision-feedback equalization employing track-and-regenerate slicers in 28-nm CMOS," IEEE JSSC. [PDF](https://core.ac.uk/download/345075379.pdf)
- J. Im et al., "A 40-to-56 Gb/s PAM-4 receiver with ten-tap direct decision-feedback equalization in 16-nm FinFET," IEEE JSSC, vol. 52, no. 12, pp. 3486-3502, Dec. 2017 (direct h1 feedback to cut the slicer count).
- B. Razavi, "The StrongARM latch," IEEE Solid-State Circuits Magazine, Spring 2015 (the usual slicer). [PDF](https://www.seas.ucla.edu/brweb/papers/Journals/BR_Magzine4.pdf)

## Sizing research

*To be filled in by the owner once the topology is chosen.*

Target specs (with source), sizing method, device table, results against the targets, corners checked, open issues.
