# CMOS Inverter Layout and Timing Characterization Using Magic and NGSPICE

## 1. Introduction

In this section, a CMOS inverter standard cell was explored and characterized using the Magic VLSI layout tool and NGSPICE simulator.

The main objective was to understand the physical layout of a CMOS inverter, identify its PMOS and NMOS transistors, examine their connections, extract the layout into a SPICE netlist, and perform transient simulation to study its timing characteristics.

The following activities were performed:

1. Exploring the CMOS inverter layout in Magic.
2. Identifying the PMOS and NMOS transistors.
3. Understanding the connections between the transistors and the input/output terminals.
4. Extracting the SPICE netlist from the layout.
5. Preparing the SPICE simulation file using transistor model libraries.
6. Running transient simulation using NGSPICE.
7. Measuring output rise time and fall time.
8. Understanding propagation delay using the 50% voltage crossing.

---

## 2. Exploring the CMOS Inverter Layout Using Magic

### 2.1 Opening the Inverter Layout

The custom standard-cell design repository was used to access the CMOS inverter layout.

The inverter layout was opened in Magic using the Sky130 technology file.

<img width="1588" height="741" alt="image" src="https://github.com/user-attachments/assets/3e71b3f1-78e8-43cf-a0a9-50d3254c7075" />


Command used:

```bash
magic -T sky130A.tech sky130_inv.mag &
```

This opened the CMOS inverter layout in the Magic layout editor.

The `.mag` file contains the physical layout information of the inverter, including its different semiconductor and interconnect layers.





### 2.2 Understanding the Different Layout Layers

The CMOS inverter layout consists of different layers representing the physical structure of the transistors and their interconnections.

While exploring the layout in Magic, the different layers were identified based on their appearance.

Some important layers include:

- **N-well:** The region in which the PMOS transistor is fabricated.
- **N-diffusion:** Used to form the source and drain regions of the NMOS transistor.
- **P-diffusion:** Used to form the source and drain regions of the PMOS transistor.
- **Polysilicon:** Forms the transistor gate.
- **Local interconnect and metal layers:** Used to connect different transistor terminals and carry signals.
- **Contacts and vias:** Provide electrical connections between different layers.

The different layer colors help distinguish the physical regions of the layout.

**Screenshot 2: Different layers in the CMOS inverter layout**

<img width="1288" height="760" alt="image" src="https://github.com/user-attachments/assets/b4753609-4188-4392-b59d-f88c96a02978" />


---

## 3. Identification of PMOS and NMOS Transistors

A CMOS inverter consists of two MOS transistors:

1. PMOS transistor at the upper part of the layout.
2. NMOS transistor at the lower part of the layout.

Both transistors share a common gate connection, which acts as the input terminal.

Their drain terminals are connected together to form the output terminal.

### 3.1 PMOS Transistor Identification

The PMOS transistor is located in the N-well region.

Its source terminal is connected to the positive supply voltage (VPWR), while its drain terminal is connected to the inverter output.
<img width="957" height="598" alt="image" src="https://github.com/user-attachments/assets/c5afc7a1-797f-4b67-8cfb-e11bc2d96728" />


The gate terminal is connected to the input signal.



### 3.2 NMOS Transistor Identification

The NMOS transistor is located in the lower part of the layout.

Its source terminal is connected to ground (VGND), while its drain terminal is connected to the common output node.

Its gate terminal is connected to the same input as the PMOS transistor.

**Screenshot 4: Identification of the NMOS transistor**
<img width="967" height="610" alt="image" src="https://github.com/user-attachments/assets/8b5dcd21-3506-4b82-ba5e-d7af73f29b72" />



### 3.3 Understanding the Transistor Connections

The CMOS inverter has the following connections:




| Terminal | Connection |
|---|---|
| PMOS Source | VPWR |
| PMOS Gate | Input A |
| PMOS Drain | Output Y |
| NMOS Source | VGND |
| NMOS Gate | Input A |
| NMOS Drain | Output Y |

<img width="969" height="660" alt="image" src="https://github.com/user-attachments/assets/dab19704-2f01-4d82-b5b0-f5fdf6345c41" />



<img width="922" height="640" alt="image" src="https://github.com/user-attachments/assets/254d0b1d-ea2a-4904-a6dd-d743c513ddaf" />


The PMOS and NMOS gates are connected together to form the input terminal A.

Similarly, their drains are connected together to form the output terminal Y.
<img width="961" height="615" alt="image" src="https://github.com/user-attachments/assets/d34ae60d-5893-47e1-9f84-800e9e944df7" />


This arrangement allows the inverter to produce the complement of its input.

| Input A | Output Y |
|---|---|
| LOW | HIGH |
| HIGH | LOW |



---

## 4. SPICE Netlist Extraction Using Magic

After exploring the inverter layout and understanding its transistor connections, the next step was to extract the electrical information from the physical layout.

This process converts the layout information into a SPICE-compatible representation.

### 4.1 Extracting Layout Information

The following command was entered in the Magic TKCon window:

```tcl
extract all
```

This command extracts the electrical information from the layout and generates an extraction file.
### SKY130 CMOS Inverter Layout and LEF Generation

The CMOS inverter layout was created and inspected using Magic VLSI with the SKY130A technology.

The inverter layout contains the NMOS and PMOS transistor structures, input and output connections, and power supply connections.

After creating the layout, the LEF (Library Exchange Format) file was generated using the Magic `lef write` command. The terminal output confirmed the generation of `sky130_inv.lef`.

The generated LEF file provides the physical information required to represent the standard cell in a physical design flow.

![Uploading image.png…]()


### 4.2 Generating the SPICE Netlist

The following commands were executed:

```tcl
ext2spice cthresh 0 rthresh 0
ext2spice
```

The first command configures the extraction thresholds for capacitance and resistance.

The second command generates the SPICE netlist from the extracted layout.

The generated netlist contains the transistor connections and extracted parasitic components.

**Screenshot 6: Executing extraction commands in Magic**

<img width="1276" height="769" alt="image" src="https://github.com/user-attachments/assets/39b999eb-d0b0-4e3c-8155-726d65d05ab9" />



---

## 5. Preparing the NGSPICE Simulation File

After extracting the netlist, a separate simulation file was prepared to characterize the inverter using the transistor model libraries.

The simulation file used was:

```text
sky130_inv_sim.spice
```

<img width="1276" height="769" alt="image" src="https://github.com/user-attachments/assets/e7ef00bf-fbb4-4eca-9050-61b139c7e993" />


Measuring unit distance in layout grid
<img width="1600" height="706" alt="image" src="https://github.com/user-attachments/assets/8167c9df-811d-40af-b5c0-016e8ffafb0c" />



The NMOS and PMOS model libraries were included in the simulation file.

The transistor model names used were:

- NMOS: `nshort_model.0`
- PMOS: `pshort_model.0`

### 5.1 Transistor Configuration

The transistor dimensions used in the simulation were:

| Parameter | Value |
|---|---:|
| NMOS Width | 1.26 µm |
| NMOS Length | 0.15 µm |
| PMOS Width | 1.26 µm |
| PMOS Length | 0.15 µm |

The transistor terminals were connected in the order:

**Drain – Gate – Source – Substrate**

### 5.2 Supply Voltage and Input Pulse

The supply voltage was defined as:

\[
V_{DD}=3.3\,V
\]

The input was configured as a pulse signal switching between 0 V and 3.3 V.

The pulse parameters were:

| Parameter | Value |
|---|---:|
| Initial Voltage | 0 V |
| Pulse Voltage | 3.3 V |
| Rise Time | 100 ps |
| Fall Time | 100 ps |
| Pulse Width | 2 ns |
| Period | 4 ns |

### 5.3 Extracted Parasitic Capacitances

The extracted parasitic capacitances were also included in the simulation.

| Capacitor | Connection | Capacitance |
|---|---|---:|
| C0 | Y – VPWR | 0.117 fF |
| C1 | Y – A | 0.0754 fF |
| C2 | VPWR – A | 0.0774 fF |
| C3 | Y – VGND | 2 fF |
| C4 | A – VGND | 0.45 fF |
| C5 | VPWR – VGND | 0.781 fF |

These capacitances represent parasitic effects associated with the layout.

### 5.4 Transient Analysis Configuration

The transient analysis command used was:

```spice
.tran 10p 20n
```

Here:

- `10p` represents the simulation time step of 10 picoseconds.
- `20n` represents the total simulation duration of 20 nanoseconds.

The simulation was configured to observe the input and output waveforms over multiple switching cycles.

**Screenshot 8: Final NGSPICE simulation file**


<img width="454" height="574" alt="image" src="https://github.com/user-attachments/assets/b177edf2-06b7-4fbf-bfdb-1a86b030142e" />

---

## 6. Running the Simulation Using NGSPICE

The simulation was started from the inverter working directory using:

```bash
ngspice sky130_inv_sim.spice
```

The transient simulation was executed, and the input and output voltage waveforms were observed.

The plotted signals were:

- V(A): Input voltage waveform.
- V(Y): Output voltage waveform.

The output waveform showed the inverted response of the input signal.

When the input was LOW, the output was HIGH. When the input was HIGH, the output was LOW.

**Screenshot 9: NGSPICE transient simulation waveform**




---<img width="1275" height="762" alt="image" src="https://github.com/user-attachments/assets/7e36b5ed-c388-44ce-baed-f71f5052a852" />


## 7. Timing Characterization

After obtaining the transient waveform, the output transition times were measured using the NGSPICE waveform cursor.

The timing measurements were performed using 20%, 50%, and 80% of the supply voltage.
### 7.1 Calculation of Reference Voltage Levels

**Given:**

Supply voltage, VDD = 3.3 V

**1. Calculation of 20% Voltage Level**

V20% = (20/100) × VDD

= (20/100) × 3.3

= 0.20 × 3.3

V20% = 0.66 V

**2. Calculation of 50% Voltage Level**

V50% = (50/100) × VDD

= (50/100) × 3.3

= 0.50 × 3.3

V50% = 1.65 V

**3. Calculation of 80% Voltage Level**

V80% = (80/100) × VDD

= (80/100) × 3.3

= 0.80 × 3.3

V80% = 2.64 V

**Result:**

20% voltage level = 0.66 V

50% voltage level = 1.65 V

80% voltage level = 2.64 V






These reference levels were used to identify the corresponding points on the output waveform.

### 7.2 Rise Transition Time Calculation

Rise transition time is the time required for the output voltage to increase from 20% to 80% of its final voltage.

RISING 20 percentage:
<img width="1201" height="757" alt="image" src="https://github.com/user-attachments/assets/c3deeb6a-0b0b-4daa-94ac-e63617acec49" />


RISING 50 percentage:
<img width="1222" height="757" alt="image" src="https://github.com/user-attachments/assets/b7adbd75-9b57-45ee-b5d5-a9b5be92f295" />

RISING 80 percentage:
<img width="1231" height="762" alt="image" src="https://github.com/user-attachments/assets/8730f953-6036-4396-aaba-aa1d5a9ec43c" />


From the NGSPICE waveform, the following cursor readings were obtained:

<img width="970" height="769" alt="image" src="https://github.com/user-attachments/assets/a395ff1f-de14-4b42-9881-322cadc269a6" />


| Percentage | Voltage | Time |
|---|---:|---:|
| 20% | 0.66000 V | 4.02000 ns |
| 50% | 1.65288 V | 4.05068 ns |
| 80% | 2.63979 V | 4.07978 ns |

The rise transition time is calculated using:
### 7.2 Calculation of Output Rise Transition Time

The output rise transition time is calculated using the 20% and 80% voltage crossing points.

**Formula:**

tr = t80% − t20%

**Measured values:**

t80% = 4.07978 ns

t20% = 4.02000 ns

**Substituting the values:**

tr = 4.07978 − 4.02000

tr = 0.05978 ns

**Unit conversion:**

1 ns = 1000 ps

tr = 0.05978 × 1000

tr = 59.78 ps

**Result:**

Output rise transition time, tr = 59.78 ps.

The 50% voltage crossing was also recorded at 4.05068 ns for propagation delay calculation.



### 7.3 Fall Transition Time Calculation

Fall transition time is the time required for the output voltage to decrease from 80% to 20% of its initial voltage.

The following cursor readings were obtained from the falling edge of the output waveform:
FALLING 20 percentage:

<img width="1215" height="768" alt="image" src="https://github.com/user-attachments/assets/c5193e68-285c-4648-9f27-89ad4e8a4344" />

FALLING 50%:


<img width="1249" height="771" alt="image" src="https://github.com/user-attachments/assets/52699377-b49c-44f0-a7f3-ef0e4faea99e" />

FALLING 80%:
<img width="1189" height="763" alt="image" src="https://github.com/user-attachments/assets/0bb85a5a-661d-4b40-8eac-32d9dc538a9c" />


<img width="970" height="769" alt="image" src="https://github.com/user-attachments/assets/d3e75c95-7f02-4a3a-8336-641898e0d368" />



| Percentage | Voltage | Time |
|---|---:|---:|
| 80% | 2.64021 V | 2.11975 ns |
| 50% | 1.65007 V | 2.15000 ns |
| 20% | 0.660208 V | 2.17952 ns |

### 7.3 Calculation of Output Fall Transition Time

The output fall transition time is calculated using the 80% and 20% voltage crossing points.

**Formula:**

tf = t20% − t80%

**Measured values:**

t20% = 2.17952 ns

t80% = 2.11975 ns

**Substituting the values:**

tf = 2.17952 − 2.11975

tf = 0.05977 ns

**Unit conversion:**

1 ns = 1000 ps

tf = 0.05977 × 1000

tf = 59.77 ps

**Result:**

Output fall transition time, tf = 59.77 ps.

Thus, the measured output fall transition time is **59.77 ps**.

The 50% crossing was recorded at 2.15000 ns for propagation delay calculation.



### 7.4 Understanding Propagation Delay

Propagation delay is the time difference between the 50% voltage crossing of the input signal and the corresponding 50% voltage crossing of the output signal.

For a CMOS inverter, two propagation delays are considered.



###  Calculation of High-to-Low Propagation Delay (tPHL)

The high-to-low propagation delay is the time taken by the output to change from HIGH to LOW when the input changes from LOW to HIGH.

**Formula:**

tPHL = t(output falling, 50%) − t(input rising, 50%)

**Where:**

- t(output falling, 50%) = Output falling edge 50% crossing time.
- t(input rising, 50%) = Input rising edge 50% crossing time.

**Result:**

The high-to-low propagation delay is calculated by subtracting the input rising 50% crossing time from the output falling 50% crossing time.

**2. Low-to-High Propagation Delay (tPLH)**

The low-to-high propagation delay is the time taken by the output to change from LOW to HIGH when the input changes from HIGH to LOW.

**Formula:**

tPLH = t(output rising, 50%) − t(input falling, 50%)

**Where:**

- t(output rising, 50%) = Output rising edge 50% crossing time.
- t(input falling, 50%) = Input falling edge 50% crossing time.

**Measured values:**

The output 50% crossing measurements obtained were used to calculate the low-to-high propagation delay.
| Output Transition | 50% Crossing Time |
|---|---:|
| Falling | 2.15000 ns |
| Rising | 4.05068 ns |

The corresponding input 50% crossing times are required to complete the propagation delay calculations.

*Propagation delay calculations will be added after verifying the input 50% crossing measurements.*

---

## 8. Summary of Results

The following results were obtained from the NGSPICE transient simulation:

| Parameter | Measured Value |
|---|---:|
| Supply Voltage | 3.3 V |
| 20% Reference Voltage | 0.66 V |
| 50% Reference Voltage | 1.65 V |
| 80% Reference Voltage | 2.64 V |
| Output Rise Transition Time | 59.78 ps |
| Output Fall Transition Time | 59.77 ps |
| Output Rising 50% Crossing | 4.05068 ns |
| Output Falling 50% Crossing | 2.15000 ns |

## 9. Conclusion

Through this experiment, the physical layout of a CMOS inverter was explored using Magic. The PMOS and NMOS transistors were identified, and their input, output, supply, and ground connections were examined.

The layout was then extracted into a SPICE netlist and used to perform transient simulation in NGSPICE.

The resulting waveforms were used to measure the output rise and fall transition times using the 20% and 80% voltage levels. The 50% voltage crossings were also recorded for propagation delay analysis.

The measured output rise transition time was 59.78 ps, while the fall transition time was 59.77 ps.

This exercise provided practical experience with CMOS inverter layout exploration, parasitic extraction, SPICE simulation, and timing characterization.
