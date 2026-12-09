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

Known from the model (defaults are assumptions to confirm):

- One tap: received signal r[n] = x[n] + alpha * x[n-1], with alpha = 0.08548 (first post-cursor over main cursor) (`dfe1_unrolled_hr.va`, header and parameter `alpha`)
- 24 references, ref = T + alpha * L, with T = -100, 0, +100 mV and L = -150, -50, +50, +150 mV (`dfe1_unrolled_hr.va`, header and parameters `v_thr`, `v_level`)
- Half rate: two phases, each at 14 GBd (`dfe1_unrolled_hr.va`, header)
- Timing: phase 0 samples on the rising clock edge and is resolved on the falling edge; phase 1 samples on the falling edge and is resolved on the rising edge. Each selection therefore reads the other phase's result half a clock period after it was made (`dfe1_unrolled_hr.va`, header)
- Output: a 3-bit thermometer code per phase, at -100, 0 and +100 mV (`dfe1_unrolled_hr.va`, header)
- Output levels: each leg swings 0.3 V around `vdd` - 0.15 V, edges 10 ps in the model (`dfe1_unrolled_hr.va`, parameters `v_swing`, `v_cm`, `tt`)

### Notes

- Threshold shifts: α × {−150, −50, +50, +150} mV = **{−12.82, −4.27, +4.27, +12.82} mV**
- Slicers: 3 thresholds × 4 hypotheses × 2 phases = **24** ([rx_decision](rx_decision.md))
- Feedback loop: select must finish in 0.8 UI = **28.57 ps**; estimated select delay 5.934 ps (timing derivations, not in the repo yet)
- Slicer regeneration: 0.75 UI = 26.79 ps → sensitivity 2.58 mV (timing derivations)
- Decoder + retimer time after the select: 2 UI − 5.934 = **65.49 ps** (timing derivations)
- Thresholds as built: 6-bit [threshold_dac](threshold_dac.md), 5.206 mV steps → rounding moves the shifted thresholds by up to **2.41 mV** (`rx_decision.va` codes)
- Offset allowance: 5 mV per slicer (timing derivations, [slicer](slicer.md))
- Not specified yet: power, area, slicer load, adapting α

### Candidate topologies

| Topology | Pros | Cons |
|---|---|---|
| **Half-rate unrolled, 12 slicers/phase + 4:1 select** | loop only holds the select: 5.934 ps vs 28.57 ps; nothing analog fed back | 4× the slicers of plain PAM4 (24 vs 6) → 4× VGA load, 24 DACs, more clock load |
| Direct DFE (summer + 3 slicers/phase) | 6 slicers, 6 DACs; tap can adapt | loop = slicer regen + summer = 26.79 + 5.934 = **32.7 ps > 28.57 ps**; needs a faster slicer; Im et al. close a direct loop at 56 Gb/s PAM4 in 16 nm |

### Choice

- **Half-rate loop-unrolled DFE, 12 slicers/phase + 4:1 select**
  - only one whose loop closes with our numbers: 5.934 ps vs the 28.57 ps budget; direct needs 32.7 ps
  - cost: 4× the slicers, DACs and VGA load (24 vs 6)
  - **revisit if** sizing shows the slicer regenerating well under 0.75 UI (~20 ps or less) → direct DFE closes like in Im et al., saves 18 slicers
  - implement from: Li et al. 2021 (half-rate 1-tap unrolled PAM4 at 56 Gb/s), need the full text
  - note: the base paper uses Wang & Lee's DFE instead, which is direct and full rate (NRZ). Our derivations moved to half rate + 24 slicers

### Schematic

- PAM4 RX architecture: see Fig. 7 of Lee et al. 2015
- Unrolled DFE: see Li et al. 2021
- Select without a decoder, per thermometer bit:
  - level 1: A picks hypothesis 0 / 1, C picks 2 / 3
  - level 2: B picks between them (B = 0 → level 0 or 1, B = 1 → level 2 or 3)
  - A, B, C come from the other phase's flops → that phase's flop
  - 3 trees per phase, phase 1 mirrors phase 0 on the other clock edge

### Open questions

- **DAC rounding:** 6-bit DACs move the shifted thresholds by up to 2.41 mV, about half the 5 mV offset allowance. Live with it or give the DFE thresholds a finer DAC
- The model's `ref` outputs aren't connected ([rx_decision](rx_decision.md) uses DACs instead). Drop them or use them?
- α is fixed; channel variation would need adaptation (e.g. sign-sign LMS on an error slicer)
- 24 slicer inputs on one VGA output; check against the 39.16 GHz per-stage CTLE/VGA bandwidth target
- Slicer output common mode is 0.5 V vs 0.55 V for the other CML; fine for the model, a real CML select needs a defined common mode
- Timing derivations need to go in the repo

### References

- J. Lee et al., "Design of 56 Gb/s NRZ and PAM4 SerDes transceivers in CMOS technologies," IEEE JSSC, vol. 50, no. 9, Sep. 2015 (base paper, Fig. 7 PAM4 RX). [PDF](https://cc.ee.ntu.edu.tw/~jrilee/publications/56G_NRZPAM4_J.pdf)
- Z. Li, M. Tang, T. Fan and Q. Pan, "A 56-Gb/s PAM4 receiver analog front-end with fixed peaking frequency and bandwidth in 40-nm CMOS," IEEE TCAS-II, vol. 68, no. 9, pp. 3058-3062, Sep. 2021 (half-rate 1-tap unrolled DFE). [ResearchGate](https://www.researchgate.net/publication/351029768_A_56-Gbs_PAM4_Receiver_Analog_Front-End_With_Fixed_Peaking_Frequency_and_Bandwidth_in_40-nm_CMOS)
- J. Im et al., "A 40-to-56 Gb/s PAM-4 receiver with ten-tap direct decision-feedback equalization in 16-nm FinFET," IEEE JSSC, vol. 52, no. 12, pp. 3486-3502, Dec. 2017 (direct DFE)
- H. Wang and J. Lee, "A 21-Gb/s 87-mW transceiver with FFE/DFE/analog equalizer in 65-nm CMOS technology," IEEE JSSC, vol. 45, no. 4, Apr. 2010 (the base paper's DFE). [PDF](http://cc.ee.ntu.edu.tw/~jrilee/publications/21GTRx_EQU_J.pdf)

## Sizing research

- **Works in ASAP7 at 0.7 V**, if the feedback loop uses `slvt` devices: every corner at 28 GBd, and 35 GBd at tt
- With `rvt` the loop doesn't close at 28 GBd
- **Setup:** ASAP7 r1p7 BSIM-CMG from OSNAP7 v0.2.1 (the version `.flows/env/osnap7.nix` pins), ngspice 45, l = 20 nm, sized in fins. Corners tt / ss / ff at −40, 27, 125 °C. Random bit pattern in, every output bit checked
- Power = average supply current × supply, start-up included → upper bound

### Target specs

- Every symbol resolved to the right level, other phase's level picks the hypothesis (`dfe1_unrolled_hr.va`)
- 28 GBd, half rate, 14 GHz clock
- Loop: other phase's clock-to-q + select + setup ≤ 0.8 UI = **28.57 ps** (timing derivations)
- 0.7 V (`rx_decision.va` sets `vdd`)

### Sizing method

- Built the loop at transistor level: per phase 3 TSPC flops (phase 0 falling edge, phase 1 rising edge), per bit the 2-level mux tree from Topology research
- 24 candidates driven as ideal rail-to-rail inputs (what a StrongARM + SR latch slicer gives), change 5 ps after their sampling edge, hold 2 UI
- Used α = 0.5, not 0.085 → a wrong selection actually changes the decision. At 0.085 the thresholds are too close for the test to see a slow loop
- Controls to tell logic from timing:
  - same circuit passes at 7 GBd → logic right
  - passes at 28 GBd with α = 0 (no feedback) → fast enough without the loop
  - so failures at 28 GBd with α = 0.5 = loop not closing
- Loop versions tried:

| Loop | Devices | 21 GBd | 28 GBd | 35 GBd |
|---|---|---|---|---|
| TG mux + 2 inverters per level | `rvt`, 2 fins | pass | fails (8/51) | |
| TG mux + 1 inverter per level (inverting, 2 levels cancel) | `rvt`, 2 fins | | fails (2/31) | |
| same, wider | `rvt`, 4 fins | | fails (2/31) | |
| **same, low threshold** | **`slvt`, 2 fins** | | **pass** | **pass** |

- Wider didn't help (devices load each other as much as they speed up); lower threshold did

### Device table (chosen loop)

| Part | Count | Devices each | Devices |
|---|---|---|---|
| TSPC flop (3 per phase) | 6 | 11 | 66 |
| Inverting 2:1 mux (select inverter, 2 TGs, output inverter) | 18 (3 per bit × 3 bits × 2 phases) | 8 | 144 |
| **Total** | | | **210 devices, 420 fins** |

- All `slvt`, l = 20 nm, 2 fins

### Results against the targets

| Rate | Corner | Symbol errors | Power (loop only) |
|---|---|---|---|
| 28 GBd | tt 27 °C | 0 / 31 | 97 µW |
| 28 GBd | ss 125 °C | 0 / 31 | 95 µW |
| 28 GBd | ss −40 °C | 0 / 31 | 83 µW |
| 28 GBd | ff 125 °C | 0 / 31 | 125 µW |
| 28 GBd | ff −40 °C | 0 / 31 | 107 µW |
| 35 GBd | tt 27 °C | 0 / 31 | 120 µW |

- Passing at 35 GBd → loop fits in 28.57 ps at tt = the 0.8 UI budget at 28 GBd
- First `rvt` version passes 21 GBd, fails 28 GBd → its loop is 35.7–47.6 ps
- ~0.1 mW for the loop; slicers and DACs not included

### Corners checked

- 28 GBd: tt 27; ss and ff at −40 and 125 °C
- 35 GBd: tt 27 only
- Not checked: 35 GBd at ss 125, supply ±10%, mismatch, parasitics

### Open issues

- Slicers are ideal here. Their regen time decides if the direct DFE could close instead (Topology research, Choice) → size [slicer](slicer.md) next
- `slvt` leakage at ff 125 °C not split out from switching power
- 35 GBd only at tt; run ss 125 to confirm the 0.8 UI budget there
- Each candidate drives one transmission gate; the slicer output has to drive it
- Netlists and benches aren't in the repo yet
