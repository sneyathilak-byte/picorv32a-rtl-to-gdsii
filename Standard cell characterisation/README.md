# Topic 2: CMOS Inverter Layout and Timing Characterization

## Contents

1. Design and Layout Exploration
2. SPICE Netlist Extraction
3. Preparing and Running NGSPICE Simulation
4. Reading Waveforms and Measuring Timing
5. Summary of Measured Values

---

# 1. Design and Layout Exploration

The objective of this stage was to understand the layout and electrical structure of a CMOS inverter using the SKY130 PDK.

The existing inverter layout was explored using Magic VLSI Layout Tool.

### 1.1 Initial Setup and Layout Inspection

The working directory was opened and the available design files were inspected.

The inverter layout file used for this activity was:

`sky130_inv.mag`

**Screenshot 1 – Initial setup and directory inspection**

![Screenshot 1](images/01_setup.png)

### 1.2 CMOS Inverter Layout in Magic

The CMOS inverter layout was opened in Magic to examine its physical structure and different layers.

The inverter consists of:
- PMOS transistor
- NMOS transistor
- Input terminal (A)
- Output terminal (Y)
- Positive supply (VPWR)
- Ground (VGND)

**Screenshot 2 – CMOS inverter layout**

![Screenshot 2](images/02_inverter_layout.png)

### 1.3 Identification of NMOS and PMOS

The NMOS and PMOS transistor regions were examined in the layout.

Their connections and positions were studied to understand how the CMOS inverter is physically implemented.

**Screenshot 3 – NMOS and PMOS identification**

![Screenshot 3](images/03_transistor_identification.png)

### 1.4 Connectivity Inspection

The connectivity of the inverter was examined.

The following connections were verified:

- PMOS drain and NMOS drain connected to output Y.
- PMOS source connected to VPWR.
- NMOS source connected to VGND.
- Both transistor gates connected to input A.

**Screenshot 4 – Inverter connectivity inspection**

![Screenshot 4](images/04_connectivity.png)

---

# 2. SPICE Netlist Extraction

The inverter layout was extracted into a SPICE netlist using Magic.

The extracted netlist contains transistor instances and parasitic capacitances associated with the layout.

The extracted file was inspected before preparing a separate simulation deck.

**Screenshot 5 – SPICE extraction**

![Screenshot 5](images/05_spice_extraction.png)

**Screenshot 6 – Extracted SPICE netlist**

![Screenshot 6](images/06_extracted_netlist.png)

---

# 3. Preparing and Running NGSPICE Simulation

NGSPICE was used to simulate the transient response of the CMOS inverter.

A separate simulation file named `sky130_inv_sim.spice` was prepared.

The simulation deck includes:
- NMOS and PMOS transistor model files.
- Transistor dimensions.
- Power supply definitions.
- Input pulse source.
- Extracted parasitic capacitances.
- Transient analysis command.

### 3.1 Simulation Parameters

| Parameter | Value |
|---|---|
| Supply voltage (VDD) | 3.3 V |
| Input voltage | 0–3.3 V |
| Pulse width | 2 ns |
| Pulse period | 4 ns |
| Input rise time | 100 ps |
| Input fall time | 100 ps |
| Transient duration | 20 ns |
| Transient step | 10 ps |

**Screenshot 7 – Simulation deck**

![Screenshot 7](images/07_simulation_deck.png)

### 3.2 Running the Simulation

The simulation was executed using NGSPICE.

Command:

`ngspice sky130_inv_sim.spice`

The input and output voltage waveforms were plotted to observe the inverter switching behaviour.

**Screenshot 8 – NGSPICE simulation**

![Screenshot 8](images/08_ngspice_simulation.png)

### 3.3 Input and Output Waveforms

The input and output waveforms were observed.

As expected for a CMOS inverter, the output voltage changes in the opposite direction to the input voltage.

When the input is HIGH, the output is LOW, and when the input is LOW, the output is HIGH.

**Screenshot 9 – Transient waveform**

![Screenshot 9](images/09_transient_waveform.png)

---

# 4. Reading Waveforms and Measuring Timing

The output transition times were measured using the waveform cursor in NGSPICE.

The supply voltage used in the simulation was 3.3 V.

Therefore, the measurement levels are:

- 20% of VDD = 0.66 V
- 50% of VDD = 1.65 V
- 80% of VDD = 2.64 V

## 4.1 Rise Transition Time

Rise transition time is the time taken by the output waveform to rise from 20% to 80% of its voltage swing.

The output rising edge was examined using the waveform cursor.

### Measured Coordinates

| Percentage | Voltage | Time |
|---|---:|---:|
| 20% | 0.66000 V | 4.02000 ns |
| 50% | 1.65288 V | 4.05068 ns |
| 80% | 2.63979 V | 4.07978 ns |

**Screenshot 10 – Output rising transition measurements**

![Screenshot 10](images/10_rising_transition.png)

### Calculation

Rise transition time:

`t_r = t_80% - t_20%`

`t_r = 4.07978 - 4.02000`

`t_r = 0.05978 ns`

Therefore,

**Rise Transition Time = 59.78 ps**

## 4.2 Fall Transition Time

Fall transition time is the time taken by the output waveform to fall from 80% to 20% of its voltage swing.

The output falling edge was examined using the waveform cursor.

### Measured Coordinates

| Percentage | Voltage | Time |
|---|---:|---:|
| 80% | 2.64021 V | 2.11975 ns |
| 50% | 1.65007 V | 2.15000 ns |
| 20% | 0.660208 V | 2.17952 ns |

**Screenshot 11 – Output falling transition measurements**

![Screenshot 11](images/11_falling_transition.png)

### Calculation

Fall transition time:

`t_f = t_20% - t_80%`

`t_f = 2.17952 - 2.11975`

`t_f = 0.05977 ns`

Therefore,

**Fall Transition Time = 59.77 ps**

---

# 5. Summary of Measured Values

| Measurement | Result |
|---|---:|
| Rise Transition Time (20–80%) | 59.78 ps |
| Fall Transition Time (80–20%) | 59.77 ps |

Both the rise and fall transition times are approximately 60 ps.

## 6. Next Steps

The next activity is the characterization and physical preparation of the inverter standard cell, including:

- Magic layout examination.
- Design Rule Checking (DRC).
- LEF generation.
- Further standard-cell integration activities.

Propagation delay measurements will be added after completing the input and output 50% crossing measurements.