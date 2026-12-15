# CMOS Fabrication – 16 Mask Process

## Introduction

Before moving into the actual chip design and physical design flow, I studied how a CMOS transistor is fabricated on a silicon wafer.

CMOS stands for Complementary Metal-Oxide-Semiconductor. It uses two types of transistors, NMOS and PMOS, which work together to implement digital circuits.

In a typical N-well CMOS process, the PMOS transistor is formed inside an N-well, while the NMOS transistor is formed in a P-type substrate or P-well.

The fabrication process involves several steps such as defining active regions, forming wells, creating the gate, implanting source and drain regions, and connecting the devices using metal layers.

Here, I went through the different stages of the 16-mask CMOS fabrication process to understand how the individual transistor structures are formed.

---

## 1. Selecting the Substrate

The first step in CMOS fabrication is selecting the silicon wafer on which the transistors will be fabricated.

A lightly doped P-type silicon substrate is generally used as the starting material.

Some important properties considered for the substrate are:

- Type: P-type silicon
- Resistivity: Approximately 5–50 ohm-cm
- Doping concentration: Around \(10^{15}\,cm^{-3}\)
- Crystal orientation: (100)

The substrate provides the base for forming the NMOS and PMOS transistor regions.

---

## 2. Creating Active Regions (Mask 1)

The next step is to define the regions where the transistors will be formed. These are called active regions.

First, a thin silicon dioxide (SiO₂) layer of approximately 40 nm is grown over the silicon substrate. A silicon nitride (Si₃N₄) layer of approximately 80 nm is then deposited above it.

A photoresist layer is applied on top, and photolithography is performed using Mask 1.

UV light is used to transfer the required pattern onto the photoresist. After developing, the exposed regions are removed, allowing the underlying layers to be etched selectively.

This process helps define the active areas for the NMOS and PMOS transistors.

**Why is this needed?**

Transistors should be formed only in selected regions. Defining active regions helps separate the areas where devices will be fabricated.

**Image 1 – Active region definition using Mask 1**

![Active region](images/01_active_region.png)

---

## 3. Field Oxide Formation – LOCOS

After defining the active regions, the exposed silicon regions are oxidized to form a thick field oxide.

This process is called LOCOS, which stands for Local Oxidation of Silicon.

The silicon nitride layer prevents oxidation in the protected active regions. Oxide grows in the exposed regions and provides isolation between neighbouring transistors.

One important effect observed during LOCOS is the bird's beak. It occurs because the oxide slightly extends underneath the edges of the silicon nitride mask.

After oxidation, the remaining nitride layer is removed.

**Why is this needed?**

Field oxide provides electrical isolation between devices and prevents unwanted interaction between neighbouring transistors.

**Image 2 – Field oxide formation using LOCOS**

![Field oxide](images/02_field_oxide.png)

---

## 4. N-well and P-well Formation

Both NMOS and PMOS transistors need different body regions.

- The PMOS transistor requires an N-type body region called the N-well.
- The NMOS transistor requires a P-type body region called the P-well.

The wells are formed using photolithography and ion implantation.

For P-well formation, boron is used as the P-type dopant. For N-well formation, phosphorus or another suitable N-type dopant is introduced.

The wafer is then subjected to thermal processing to activate and distribute the implanted dopants.

This creates the required regions for fabricating both transistor types on the same wafer.

**Why is this needed?**

The N-well and P-well provide the appropriate body regions for PMOS and NMOS transistors.

**Image 3 – N-well and P-well formation**

![Well formation](images/03_well_formation.png)

---

## 5. Threshold Voltage Adjustment

After well formation, the threshold voltage of the transistors needs to be controlled.

Threshold voltage (\(V_T\)) is the minimum gate-to-source voltage required to form a conducting channel in a MOS transistor.

Additional channel implantation is performed to adjust the doping concentration near the channel region. This helps obtain the required threshold voltage.

The threshold voltage is also affected by the body bias. This effect is known as the body effect.

The relationship can be expressed as:

\[
V_T=V_{T0}+\gamma
\left(\sqrt{2\phi_F+V_{SB}}-\sqrt{2\phi_F}\right)
\]

Where:

- \(V_T\): Threshold voltage with body bias.
- \(V_{T0}\): Threshold voltage at zero body bias.
- \(\gamma\): Body effect coefficient.
- \(\phi_F\): Fermi potential.
- \(V_{SB}\): Source-to-body voltage.

As the source-to-body voltage increases, the threshold voltage also increases for the usual NMOS body-bias condition.

**Why is this needed?**

Threshold voltage adjustment helps control when the transistor starts conducting.

**Image 4 – Threshold voltage adjustment**

![Threshold voltage](images/04_threshold_voltage.png)

---

## 6. Gate Formation

### 6.1 Gate Oxide Formation

The existing oxide over the active region is removed, and a fresh, high-quality thin gate oxide is grown.

This oxide layer separates the gate terminal from the silicon channel.

The thickness and quality of the gate oxide are important because the gate voltage controls the channel through this insulating layer.

Channel doping may also be adjusted during this stage to obtain the desired threshold voltage.

**Why is this needed?**

The gate oxide provides insulation between the gate and the channel while allowing the gate voltage to control transistor operation.

**Image 5 – Gate oxide formation**

![Gate oxide](images/05_gate_oxide.png)

### 6.2 Polysilicon Gate Formation (Mask 6)

After gate oxide formation, a polysilicon layer is deposited over the wafer.

Photoresist is applied, and photolithography is performed to define the gate regions using the appropriate mask.

The unwanted polysilicon is etched away, leaving the required gate structures.

The remaining polysilicon forms the gate terminals of the NMOS and PMOS transistors.

The gate also helps determine the channel length of the transistor.

**Why is this needed?**

The polysilicon gate acts as the control terminal of the MOS transistor. Applying a suitable voltage to the gate controls the formation of the channel.

**Image 6 – Polysilicon gate formation**

![Gate formation](images/06_gate_formation.png)

---

## 7. Lightly Doped Drain (LDD) Formation

After the gate is formed, lightly doped regions are introduced near the channel on both sides of the gate.

This step is called Lightly Doped Drain (LDD) formation.

The doping used is:

- P-type lightly doped regions for the PMOS transistor.
- N-type lightly doped regions for the NMOS transistor.

The gate acts as a mask during implantation, which helps align the doped regions with the gate edges.

LDD regions help reduce the electric field near the drain and reduce hot-carrier effects.

**Why is this needed?**

LDD formation improves transistor reliability, particularly in devices with shorter channel lengths.

**Image 7 – LDD formation**

![LDD formation](images/07_ldd_formation.png)

---

## 8. Source and Drain Formation

After LDD formation, sidewall spacers are created along the sides of the polysilicon gate.

These spacers help control the position of the heavily doped source and drain regions.

Heavier ion implantation is then performed to form:

- P+ source and drain regions for PMOS.
- N+ source and drain regions for NMOS.

The gate and sidewall spacers help define the implantation regions.

After implantation, thermal annealing is performed to activate the dopants.

**Why is this needed?**

The source and drain regions provide the terminals through which current enters and leaves the transistor.

The sidewall spacers also help maintain the lightly doped regions close to the channel.

**Image 8 – Sidewall spacer and source/drain formation**

![Source and drain](images/08_source_drain.png)

---

## 9. Contact Formation and Local Interconnect

Once the transistor structures are formed, electrical connections must be established between their terminals and the upper interconnect layers.

A titanium-based layer is formed over the required source, drain, and gate regions to obtain low-resistance contacts.

Titanium nitride (TiN) is also involved in the contact process. Unwanted material is removed using suitable processing and cleaning steps, including RCA cleaning in the illustrated flow.

The remaining contact regions provide electrical connections to the transistor terminals.

**Why is this needed?**

The transistor terminals must be electrically accessible so that they can be connected to other parts of the circuit.

**Image 9 – Contact formation and local interconnect**

![Contact formation](images/09_contact_formation.png)

---

## 10. Higher-Level Metal Formation

After the transistor contacts are formed, additional insulating and conducting layers are created to connect the devices.

### 10.1 Interlayer Dielectric Deposition

An insulating layer of silicon dioxide is deposited over the wafer.

In the illustrated process, doped oxide such as PSG (Phosphosilicate Glass) or BPSG (Borophosphosilicate Glass) is used.

This layer separates the transistor structures from the metal interconnections that will be formed above them.

**Image 10 – Dielectric deposition**

![Dielectric deposition](images/10_dielectric_deposition.png)

### 10.2 Chemical Mechanical Polishing (CMP)

The deposited dielectric layer may produce an uneven wafer surface.

CMP, which stands for Chemical Mechanical Polishing, is used to flatten the surface.

It combines chemical action and mechanical polishing to remove excess material.

A flatter surface makes it easier to form the next layers accurately.

**Image 11 – CMP process**

![CMP](images/11_cmp.png)

### 10.3 Contact Plug Formation

After planarization, contact holes are opened in the dielectric layer to reach the required transistor terminals.

A thin liner layer is deposited, and the openings are filled with conductive material to form contact plugs.

Excess material is removed using CMP to obtain a flat surface.

These plugs provide vertical electrical connections between the transistor terminals and the metal layer above.

**Image 12 – Contact plug formation**

![Contact plugs](images/12_contact_plugs.png)

### 10.4 Metal 1 Deposition

The first metal layer, called Metal 1, is deposited over the prepared surface.

Aluminium is used as the conductor in the illustrated fabrication process.

This metal layer will be patterned to create the required electrical connections.

**Image 13 – Metal 1 deposition**

![Metal 1 deposition](images/13_metal1_deposition.png)

### 10.5 Metal 1 Patterning

The deposited aluminium layer is patterned using photolithography.

Photoresist is applied, and the required metal pattern is transferred using a mask.

Plasma etching removes the unwanted aluminium, leaving the required metal connections.

These metal lines connect different transistor terminals through the contact plugs.

**Image 14 – Metal 1 patterning**

![Metal 1 patterning](images/14_metal1_patterning.png)

### 10.6 Inter-Metal Dielectric Formation

After Metal 1 formation, another insulating layer of silicon dioxide is deposited over the metal lines.

CMP is used again to obtain a planar surface.

This insulating layer separates Metal 1 from the next metal layer.

**Image 15 – Inter-metal oxide deposition and planarization**

![Intermetal oxide](images/15_intermetal_oxide.png)

### 10.7 Via Formation

To connect Metal 1 with the next metal layer, small openings called vias are created in the insulating layer.

These openings expose selected regions of Metal 1.

A conductive liner, such as titanium nitride, is deposited inside the vias before they are filled with conductive material.

The vias provide vertical electrical connections between different metal layers.

**Image 16 – Via formation**

![Via formation](images/16_via_formation.png)

### 10.8 Metal 2 Formation

After via formation, another metal layer is deposited and patterned.

This layer is called Metal 2.

It connects to Metal 1 through the previously formed vias and provides additional routing connections.

The metal pattern is defined using photolithography and etching.

**Image 17 – Metal 2 formation**

![Metal 2](images/17_metal2.png)

### 10.9 Final Passivation

The final step is to deposit a protective dielectric layer over the completed structure.

A silicon nitride (Si₃N₄) layer is used as passivation in the illustrated process.

It protects the integrated circuit from moisture, contamination, and other environmental effects.

Selected openings are provided wherever external electrical connections are required.

**Image 18 – Final passivation layer**

![Passivation](images/18_passivation.png)

---

## 11. Final CMOS Structure

After completing the fabrication stages, both NMOS and PMOS transistors are formed on the same silicon wafer.

The PMOS transistor is present in the N-well region, while the NMOS transistor is formed in the P-type region.

Their source, gate, and drain terminals are accessible through the contact and metal interconnection layers.

The final structure shows how the individual transistor regions are connected to form a CMOS device.

**Image 19 – Final fabricated CMOS structure**

![Final CMOS structure](images/19_final_structure.png)

---

## What I Learned

Through this study of the CMOS fabrication process, I understood how individual NMOS and PMOS transistors are formed on a silicon wafer.

I also learned the purpose of different fabrication steps, including photolithography, oxidation, ion implantation, etching, deposition, and chemical mechanical polishing.

The process helped me understand how transistor structures are formed and how contacts and metal layers are added to establish electrical connections.

This gives a better understanding of the physical structure behind the standard cells used in digital VLSI design.

## Conclusion

The study of the 16-mask CMOS fabrication process helped me understand the different stages involved in manufacturing CMOS devices.

Starting from substrate selection and active region definition, the process gradually forms the wells, gate, source and drain regions, contacts, and metal interconnections.

Understanding these steps provides a useful foundation for studying transistor layouts, standard-cell design, and the overall VLSI physical design flow.