# Design and Simulation of a 12 V to 5 V Buck Converter in LTspice

**Author:** Finlay  
**Date:** December 2026  
**Tool:** LTspice 26.1.1

## 1. Aim

To design and simulate a DC-DC buck converter that steps 12 V down to about 5 V, then test how the capacitor value, inductor value and switch on-time affect the output. My results are checked against hand calculations. This was my first power electronics project.

## 2. Background

A buck converter lowers a DC voltage efficiently. A switch turns on and off 100,000 times a second. When it is on, current flows from the supply through the inductor to the load and the inductor stores energy. When it is off, the inductor keeps the current flowing through the diode. The capacitor smooths the pulses into a steady output.

The output is set by the duty cycle D (the fraction of each cycle the switch is on): **Vout ≈ D × Vin**. A linear regulator would waste the difference as heat. A buck converter only loses energy in the switch, diode and inductor.

## 3. Design calculations

| Parameter | Value | Working |
| --- | --- | --- |
| Input voltage, Vin | 12 V | Specification |
| Target output, Vout | 5 V | Specification |
| Switching frequency, f | 100 kHz | Chosen (period 10 µs) |
| Load resistor, R | 5 Ω | Gives about 1 A at 5 V |
| Duty cycle, D | 0.42 | 5 / 12 |
| Switch on-time, Ton | 4.2 µs | D × 10 µs |
| Inductor, L | 100 µH | Gives about 30% current ripple |
| Capacitor, C | 22 µF | Gives tens of mV of voltage ripple |
| Predicted inductor ripple | 0.294 A | ΔI = (Vin − Vout) × D / (L × f) |
| Predicted voltage ripple | 16.7 mV | ΔV = ΔI / (8 × f × C) |

## 4. Simulation setup

**Figure 1: Original LTspice schematic (22 µF capacitor)**

![Original 22 µF buck converter schematic](images/figure1-schematic-22u.png)

The diode was placed using LTspice's default diode component (pressing **D**); its displayed component value is **D**. It is therefore described here as the default LTspice diode, rather than being identified as a Schottky diode.

| Component | Setting |
| --- | --- |
| V1 | 12 V DC supply |
| V2 | Pulse source: 0 V to 1 V, 1 ns edges, Ton 4.2 µs, period 10 µs (drives the switch) |
| S1 | Voltage-controlled switch: Ron 0.01 Ω, Roff 1 MΩ, Vt 0.5 V, Vh −0.4 V |
| D1 | Default LTspice diode component (value D), cathode on the switch node |
| L1, C1, R1 | 100 µH, 22 µF, 5 Ω |
| Analysis | Transient, 5 ms, maximum timestep 100 ns |

I changed one thing at a time and kept everything else the same. Readings were taken at steady state with the LTspice cursors.

The capacitor comparison used the following circuit configurations:

| Capacitor | Circuit |
| --- | --- |
| 10 µF | ![10 µF circuit](images/figure2-schematic-10u.png) |
| 47 µF | ![47 µF circuit](images/figure3-schematic-47u.png) |

## 5. Results

### Table 1: Effect of the output capacitor (L = 100 µH, D = 0.42)

| C | Vmin (V) | Vmax (V) | Average (V) | Ripple measured | Ripple predicted | Settling time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 10 µF | 4.534 | 4.572 | 4.553 | 38 mV | 39.1 mV | 0.622 ms |
| 22 µF | 4.545 | 4.563 | 4.554 | 18 mV | 17.8 mV | 1.927 ms |
| 47 µF | 4.545 | 4.558 | 4.552 | 13 mV | 8.3 mV | 2.836 ms |

Predicted ripple uses the measured output (4.554 V), which gives ΔI = 0.313 A.

**Figure 2: Output voltage over the 5 ms simulation**

![Output voltage full simulation](images/figure4-output-voltage-startup-22u.webp)

**Figure 3: Zoomed output voltage ripple for the 22 µF baseline**

![Zoomed output voltage ripple](images/figure5-output-ripple-22u-zoom.png)

### Table 2: Effect of the switch on-time (C = 22 µF, L = 100 µH)

| Ton | Duty cycle | Ideal D × Vin | Average Vout | Shortfall | Ripple |
| --- | ---: | ---: | ---: | ---: | ---: |
| 3 µs | 0.30 | 3.60 V | 3.023 V | 0.577 V | 16 mV |
| 4.2 µs | 0.42 | 5.04 V | 4.554 V | 0.486 V | 18 mV |
| 5 µs | 0.50 | 6.00 V | 5.576 V | 0.424 V | 18 mV |

### Table 3: Effect of the inductor (C = 22 µF, D = 0.42)

| L | IL min | IL max | Ripple measured | Ripple predicted | Average IL | Vout / R |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 47 µH | 0.583 A | 1.244 A | 0.661 A | 0.665 A | 0.914 A | 0.911 A |
| 100 µH | 0.755 A | 1.068 A | 0.313 A | 0.313 A | 0.912 A | 0.911 A |
| 220 µH | 0.840 A | 0.981 A | 0.141 A | 0.142 A | 0.911 A | 0.911 A |

**Figure 6: Inductor current during startup with L = 100 µH**

![Inductor current startup at 100 µH](images/figure6-inductor-current-startup-100u.png)

**Figure 7: Output voltage startup comparison for 10, 22 and 47 µF capacitors**

![Output voltage startup capacitor comparison](images/figure7-output-voltage-startup-capacitor-comparison.png)

**Figure 8: Steady-state output ripple comparison for 10, 22 and 47 µF capacitors**

![Output ripple capacitor comparison](images/figure8-output-ripple-capacitor-comparison.png)

**Figure 9: Inductor current startup comparison for 47, 100 and 220 µH**

![Inductor current startup comparison](images/figure9-inductor-current-startup-comparison.png)

**Figure 10: Zoomed steady-state inductor current for L = 100 µH**

![Zoomed inductor current at 100 µH](images/figure10-inductor-current-zoom-100u.png)

### Table 4: Efficiency (calculated, see method below)

| Case | D | Vout | Iout | Pout | Avg input current | Pin | Efficiency | Loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ton = 3 µs | 0.30 | 3.023 V | 0.605 A | 1.83 W | 0.181 A | 2.18 W | 84.0% | 0.35 W |
| Ton = 4.2 µs (baseline) | 0.42 | 4.554 V | 0.911 A | 4.15 W | 0.383 A | 4.59 W | 90.4% | 0.44 W |
| Ton = 5 µs | 0.50 | 5.576 V | 1.115 A | 6.22 W | 0.558 A | 6.69 W | 92.9% | 0.47 W |

**Efficiency method:** Pout = Vout² / R. The supply only delivers current while the switch is on, and then the current equals the inductor current, so the average input current is D × Iout and Pin = Vin × D × Iout. This simplifies to **η = Vout / (D × Vin)**. The 10 µF and 47 µF cases both gave 90.3%, unchanged from the baseline.

## 6. Discussion

**Capacitor.** The capacitor smooths the output, and its value sets the ripple size. Going from 10 µF to 22 µF cut the ripple from 38 mV to 18 mV, matching the predictions of 39.1 mV and 17.8 mV, so ripple varies roughly as 1/C. The average output stayed at about 4.55 V in all three runs, which shows the capacitor changes the ripple but not the DC level. Larger capacitors took longer to settle (0.622 ms, 1.927 ms, 2.836 ms) because more charge has to build up. The 47 µF ripple (13 mV) is higher than predicted (8.3 mV). The 47 µF run was still settling for 2.8 ms of the 5 ms simulation, so the reading may include some leftover drift. I would re-run it for 10 ms to check.

**Inductor.** Ripple current fell from 0.661 A to 0.313 A to 0.141 A as L went from 47 µH to 220 µH, within 1% of ΔI = (Vin − Vout) × Ton / L. This shows the inductor limits how fast the current changes. The average inductor current was about 0.91 A in all three runs, equal to Vout / R. So the load sets the average current and the inductor only sets the size of the ripple around it.

**Duty cycle.** The output followed the on-time: 3.02 V, 4.55 V and 5.58 V for D = 0.30, 0.42 and 0.50, roughly proportional to D. Each result was below the ideal D × Vin by 0.42 to 0.58 V. Modelling the loss as a constant drop that applies while the diode conducts, Vout ≈ D × Vin − (1 − D) × Vloss, gives Vloss = 0.82 to 0.85 V in all three cases. That is consistent with the forward voltage of the default diode model at about 1 A, so the diode is the main source of error.

**Efficiency.** Efficiency was between 84% and 93% and rose with duty cycle. The diode conducts for (1 − D) of each cycle, so at low D it wastes a bigger share of the output power. The loss estimate (1 − D) × Vd × Iout, using Vd ≈ 0.83 V, gives 0.44 W for the baseline, matching the 0.44 W calculated from the efficiency. The switch's 0.01 Ω contributes only a few milliwatts, so almost all the loss is in the diode.

## 7. Problems and fixes

- **Output only 44 mV:** the diode was the wrong way round, shorting the switch node to ground. Reversing it gave the expected output.
- **Model error:** the `.model` line was pasted into the switch's value box. Placing it as a separate SPICE directive fixed it.
- **Wrong trace:** clicking a component plots current, and clicking a wire plots voltage.

## 8. Limitations

The components are ideal (no capacitor ESR, no inductor resistance, instant switching). Each setting was run once, with values read by cursor. The efficiency is calculated from measured voltages, not taken from a measured input current, and the converter is open loop, so the output is not regulated against load or supply changes.

## 9. Conclusion

The simulated converter turned 12 V into 4.55 V at 90% efficiency with 18 mV of ripple. Ripple varied with C and L as predicted, the output followed the duty cycle, and the diode accounted for nearly all the loss. The project taught me how a buck converter works, how to size L and C from equations, and how to check a simulation against theory.
