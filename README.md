# 12 V Automotive Supply Front-End: LT8609 Buck + Reverse-Polarity Protection (LTspice)

A 12 V → 5 V automotive supply stage simulated in **LTspice 24** with the Analog Devices **LT8609** synchronous buck model. Two reverse-polarity protection options, a **series Schottky diode** and a **P-MOSFET**, are compared on power loss and efficiency across the load range, and both are checked against a **−12 V** reversed battery.

**Headline result:** the P-MOSFET costs about **0.1 percentage points** of efficiency at 1 A, while the Schottky costs about **2.7 points**, and both block a reversed battery completely (V<sub>out</sub> = 0 V, leakage below 25 µA).

---

## Contents

- [Circuit design](#circuit-design)
- [Schematics](#schematics)
- [How to run](#how-to-run)
- [Results](#results)
- [Key takeaways](#key-takeaways)
- [Limitations](#limitations)
- [Future work](#future-work)
- [Interview Q&A](#interview-qa)

---

## Circuit design

| Parameter | Value | Notes |
|---|---|---|
| Controller | LT8609 (ADI LTspice model) | 42 V synchronous buck, internal switches |
| Input | 12 V nominal | Car battery |
| Output | 4.95 V | FB divider 1 MΩ / 187 kΩ, V<sub>ref</sub> = 0.782 V |
| Switching frequency | ≈ 2 MHz | R<sub>T</sub> = 18.2 kΩ (above the AM radio band) |
| Inductor | 2.2 µH, R<sub>ser</sub> = 30 mΩ | |
| Output capacitor | 22 µF, ESR = 5 mΩ | |
| Soft-start | C<sub>SS</sub> = 1 nF | |
| Load | 0.1 to 2 A | Resistor stepped with `.step` |
| Protection A | MBRS340 Schottky in series | 40 V, 3 A |
| Protection B | Si7469DP P-MOSFET (−80 V, 25 mΩ) | Drain to battery, source to converter, gate 100 kΩ to GND, BZX84C12L zener gate–source (cathode at source) |

**How the P-MOSFET protection works.** With the battery connected correctly, the body diode conducts first and lifts the source to about 11.6 V. The gate is held at 0 V through 100 kΩ, so V<sub>GS</sub> ≈ −12 V and the FET turns fully on, shorting out its own body diode. The 12 V zener clamps V<sub>GS</sub> during input spikes so the gate oxide (±20 V rating) is safe. With the battery reversed, the gate and source both sit near 0 V, so the FET stays off and its body diode is reverse-biased.

---

## Schematics

**Base converter (no protection)**
![Base schematic](images/01_schematic_base.png)

**With series Schottky (MBRS340)**
![Schottky schematic](images/02_schematic_schottky.png)

**With P-MOSFET (Si7469DP)**
![P-MOSFET schematic](images/03_schematic_pmos.png)

---

## How to run

1. Install [LTspice 24](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html). The LT8609, MBRS340, Si7469DP and BZX84C12L models ship with it, so nothing extra is needed.
2. Clone the repo and open one of the `.asc` files.
3. Click **Simulation → Run**.
4. Read the `.meas` results with **View → SPICE Error Log**. For swept files, right-click inside the log and choose **Plot .step'ed .meas data** to plot efficiency against load.

| File | What it simulates |
|---|---|
| `buck_base.asc` | Converter alone at one load: start-up and steady state |
| `buck_noprot_sweep.asc` | Efficiency sweep, no protection (reference) |
| `buck_schottky_sweep.asc` | Efficiency sweep with Schottky |
| `buck_pmos.asc` | Efficiency sweep with P-MOSFET |
| `buck_pmos_wave.asc` | P-MOSFET start-up and ripple waveforms |
| `buck_schottky_rev.asc` | Schottky with a −12 V battery |
| `buck_pmos_rev.asc` | P-MOSFET with a −12 V battery |

**Simulation directives used**

```spice
.tran 1.5m startup                           ; start-up plus steady state
.step param R list 50 10 5 3.33 2.5          ; 0.1 / 0.5 / 1 / 1.5 / 2 A at 5 V
.meas Vout_avg AVG V(out) FROM 1m TO 1.5m
.meas Ripple PP V(out) FROM 1m TO 1.5m
.meas Pin AVG -V(bat)*I(V1) FROM 1m TO 1.5m
.meas Pout AVG V(out)*I(Rload) FROM 1m TO 1.5m
.meas Eff PARAM Pout/Pin
; reverse-polarity files also use:
.meas Vin_rev AVG V(in) FROM 1m TO 1.5m
.meas Irev AVG I(V1) FROM 1m TO 1.5m
```

Measurements start at 1 ms so the soft-start transient (which ends around 0.4 ms) is excluded.

### .gitignore

LTspice writes large generated files next to each schematic. Keep them out of the repo:

```gitignore
# LTspice generated files
*.raw
*.log
*.net
*.op.raw
*.fft
```

---

## Results

### Efficiency vs. load

![Efficiency vs load](images/06_efficiency.png)

| Load | No protection | P-MOSFET | Schottky |
|---|---|---|---|
| 0.1 A | 90.3 % | 90.3 % | 88.7 % |
| 0.5 A | 96.0 % | 95.9 % | 93.7 % |
| 1.0 A | 95.5 % | 95.4 % | 92.8 % |
| 1.5 A | 94.2 % | 94.0 % | 91.3 % |
| 2.0 A | 92.9 % | 92.6 % | 89.8 % |

### Power lost in the protection device

Extra input power compared with the unprotected converter at the same load.

| Load | Schottky | P-MOSFET | Ratio |
|---|---|---|---|
| 0.1 A | 9.5 mW | 0.1 mW | ≈ 95× |
| 0.5 A | 63 mW | 2 mW | ≈ 30× |
| 1.0 A | 147 mW | 7 mW | ≈ 21× |
| 1.5 A | 245 mW | 14 mW | ≈ 18× |
| 2.0 A | 361 mW | 28 mW | ≈ 13× |

Forward drop: Schottky ≈ **0.31 V** at 2 A load. P-MOSFET battery-to-input drop **6.6 mV** at 1 A load.

### Output regulation and ripple

![Output ripple](images/05_ripple.png)

- V<sub>out</sub> stays between **4.951 and 4.956 V** from 0.1 to 2 A (load regulation about 0.1 %).
- Output ripple is about **2 mV peak-to-peak** (1.4 to 2.6 mV across the load range).

### Start-up

![Start-up](images/04_startup.png)

- Soft-start ramps the output from about 0.05 ms to 0.4 ms, with a slight overshoot.
- With the P-MOSFET, V(in) sits at about **11.6 V** (body diode conducting) until about **0.2 ms**, while the gate charges through 100 kΩ and the channel turns on. The converter starts normally on the body diode, so this delay is harmless.

### Reverse polarity (−12 V battery)

| | Schottky | P-MOSFET |
|---|---|---|
| V(in) at converter | −0.26 mV | 33 mV |
| Reverse leakage | 22.6 µA | 0.24 µA |
| V<sub>out</sub> | 0 V | 0 V |

**Schottky**
![Reverse polarity, Schottky](images/07_reverse_schottky.png)

**P-MOSFET**
![Reverse polarity, P-MOSFET](images/08_reverse_pmos.png)

Both protections keep the converter input within a few tens of millivolts of 0 V. The P-MOSFET leaks about 100 times less than the Schottky.

---

## Key takeaways

1. **The loss scales differently.** A Schottky loses roughly V<sub>F</sub> × I, which grows about **linearly** with current. A MOSFET loses I² × R<sub>DS(on)</sub>, which grows **quadratically** but from a much smaller starting point. Over 0.1 to 2 A the Schottky loss grows about 38 times, the MOSFET loss about 280 times, yet the MOSFET is still 13 times better at 2 A. The MOSFET only loses its advantage at currents far above this design's range.
2. **At 1 A the Schottky wastes about 150 mW.** That is about 2.7 efficiency points, and heat in a small SMA package inside a sealed automotive enclosure.
3. **Cold-crank headroom matters more than the efficiency figure.** During engine cranking the battery can sag to around 6 V or lower. A buck making 5 V needs some input headroom above its output. The Schottky takes **0.3 V** of that headroom away, while the P-MOSFET takes **under 10 mV**. That can decide whether the 5 V rail survives a crank.
4. **The P-MOSFET also leaks less under reverse polarity** (0.24 µA against 22.6 µA), which helps with quiescent-current budgets in a parked car.
5. **The trade-off is part count.** The P-MOSFET needs a FET, a zener and a resistor and costs more than one diode. For low-current, cost-driven rails the Schottky remains a reasonable choice.

---

## Limitations

These results come from a simulation and should be read with these limits in mind:

- **The efficiency is optimistic.** The LT8609 macromodel gives 95.5 % at 1 A, while the datasheet curve for similar conditions shows roughly 92 to 93 %. The absolute numbers are high, but the **differences between the protection options** are the useful result.
- **Ideal-ish passives.** The output capacitor is a single 22 µF with 5 mΩ ESR and no DC-bias derating. A real ceramic loses a large part of its capacitance at 5 V, so real ripple will be higher than 2 mV.
- **No automotive transient testing.** Load dump, ISO 7637-2 pulses and ISO 16750-2 profiles were not simulated. A real design needs a **TVS diode** at the input. The −80 V FET rating and the 12 V gate zener help, but they are not a substitute for a TVS.
- **The P-MOSFET does not block reverse current once it is on.** If the battery line drops out briefly, the input capacitors can discharge back through the conducting channel toward the battery side. This circuit protects against a **reversed battery**, not against brief dropouts or backfeed.
- **Better alternative not modelled.** An **ideal-diode controller driving an N-MOSFET** (for example the LTC4359 or LM74700-Q1) gives lower R<sub>DS(on)</sub> for the cost, fast reverse-current blocking and no body-diode start-up phase. It is the usual choice in production automotive designs.
- **Light-load behaviour not verified.** The LT8609's Burst Mode at light load was not checked, so the 0.1 A results may not match the real part's light-load efficiency.
- **Thermal effects ignored.** All devices are at the default 27 °C. R<sub>DS(on)</sub> rises and Schottky V<sub>F</sub> falls and leakage rises sharply at high temperature.

---

## Future work

- **Cold-crank test:** a PWL source following an ISO 16750-2 starting profile to find the minimum battery voltage that keeps V<sub>out</sub> in regulation, for each protection option.
- **Load-step test:** step the load from 0.1 A to 2 A and measure undershoot and recovery time.
- Add an input TVS and simulate a load-dump pulse.
- Replace the P-MOSFET with an ideal-diode controller and N-MOSFET and compare.
- Add capacitor DC-bias derating and temperature sweeps.

---

## Interview Q&A

**Why is the P-MOSFET drain connected to the battery, not the source?**
So that the body diode points from the battery to the load. At power-up the body diode conducts first, which lets the source rise and gives the FET the V<sub>GS</sub> it needs to turn on. If the FET were flipped, the body diode would conduct in reverse and there would be no protection.

**What is the zener for?**
It clamps V<sub>GS</sub> to about 12 V. Without it, a battery spike to 30 V or more would put the full voltage across the gate and exceed the ±20 V gate rating.

**Why is the Schottky so much worse if both are "just a drop"?**
The Schottky drop stays around 0.3 V whatever the current, so its loss is roughly 0.3 V × I. The MOSFET's drop is I × 25 mΩ, which at 1 A is a few millivolts. The MOSFET loss grows with I², but it starts so low that it stays far below the Schottky across this load range.

**Why switch at 2 MHz?**
It keeps the switching frequency above the AM broadcast band (about 0.5 to 1.7 MHz), which matters for automotive EMC, and allows a small inductor and capacitor. The cost is higher switching loss.

**Why does efficiency drop at light load and again at heavy load?**
At light load, fixed losses (controller supply current, gate drive, switching) are large compared with the output power. At heavy load, conduction losses (I²R in the switches and inductor) dominate.

**How would you make this design production-ready?**
Add an input TVS and EMI filter, use an ideal-diode controller with an N-MOSFET, derate the ceramic capacitors, run cold-crank and load-dump tests, and check the thermal design and Burst Mode behaviour on real hardware.

---

*Simulated with LTspice 24.1. Device models from the Analog Devices LTspice library.*
