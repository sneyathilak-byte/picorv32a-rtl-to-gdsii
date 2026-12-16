# Placement

## 1. Introduction

After completing the floorplanning stage, the next step in the physical design flow is placement.

During synthesis, the RTL design is converted into a gate-level netlist. Floorplanning prepares the core area and other initial physical requirements. However, the standard cells still need to be arranged within the core.

Placement is the process of assigning physical locations to the standard cells inside the core area. The placement process considers factors such as cell density, wirelength and timing.

In this stage, I explored the placement process of the PicoRV32A design using OpenLane and the SKY130A PDK.

## 2. Types of Placement

Placement in OpenLane mainly involves the following stages:

### 2.1 Global Placement

Global placement determines approximate locations for the standard cells inside the core.

During this stage, the placement is optimized to reduce wirelength and improve the overall arrangement of cells. However, cells may still overlap or may not be aligned with the placement rows.

### 2.2 Detailed Placement

Detailed placement refines the positions assigned during global placement.

It ensures that the standard cells are legally placed within the available placement rows without overlapping.

### 2.3 Placement Optimization

OpenLane also performs placement-related optimizations, such as inserting buffers and resizing cells to address electrical and timing constraints.

## 3. Loading the Existing OpenLane Run

Since the floorplanning stage was already performed, I continued with the same PicoRV32A run instead of starting a new one.

The run used for this stage was:

`12-12_05-37`

I loaded the existing design using:

```tcl
package require openlane 0.9
prep -design picorv32a -tag 12-12_05-37
```

This allowed me to continue the physical design process using the previously generated floorplanning results.

## 4. Placement Execution

To start the placement stage, I used the following command in the OpenLane interactive terminal:

```tcl
run_placement
```

<img width="1279" height="766" alt="image" src="https://github.com/user-attachments/assets/f9598e39-e512-44bc-b9b5-83a4b3703761" />


OpenLane performed the placement operations, including global placement, placement optimization and detailed placement.

The process generated the placement-related results, reports and log files.

## 5. Placement Results

After running placement, I observed the design statistics in the terminal.

<img width="1272" height="763" alt="image" src="https://github.com/user-attachments/assets/cb1a1263-34cd-4fed-8f6f-000070cc5be7" />
<img width="1273" height="751" alt="image" src="https://github.com/user-attachments/assets/901b4ad5-2650-45c6-88c5-a89cfb506926" />



Some of the reported values were:

| Parameter | Value |
|---|---:|
| Total Instances | 21,699 |
| Nets | 15,449 |
| Design Area | 420,473.3 µm² |
| Fixed Area | 9,141.3 µm² |
| Movable Area | 147,800.5 µm² |
| Utilization | 36% |
| Number of Rows | 238 |
| Row Height | 2.7 µm |

These values provide information about the standard cells and their arrangement after placement.

## 6. Placement Visualization Using Magic

After placement, I used Magic to visualize the physical layout of the PicoRV32A design.

For viewing the placement layout, I used:

- SKY130A technology file (`sky130A.tech`)
- Merged LEF file (`merged.lef`)
- Placement DEF file (`picorv32a.placement.def`)

The LEF file provides the technology and standard-cell layout information, while the DEF file contains the physical design information, including the placement of cells.

The following image shows the PicoRV32A layout after placement.

<img width="1239" height="745" alt="image" src="https://github.com/user-attachments/assets/f41b32e1-eb41-4fd3-a4ac-d9f71222d464" />

<img width="1279" height="765" alt="image" src="https://github.com/user-attachments/assets/c275bd8a-bb87-4f54-8ee2-384c939329aa" />



## 7. Results and Observations

Through this stage, I explored how the standard cells generated during synthesis are physically arranged within the core.

I learned about global placement, detailed placement and placement optimization.

Viewing the placement layout in Magic helped me understand how the standard cells are distributed across the core after placement.

This stage gave me a better understanding of how the synthesized design is converted into a physical arrangement before moving to the next stage of the RTL-to-GDSII flow.
