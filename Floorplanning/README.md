# Floorplanning

## 1. Introduction

After completing the synthesis stage, the next step in the RTL-to-GDSII flow is floorplanning.

In synthesis, the RTL design is converted into a gate-level netlist. However, the synthesized design does not yet have any physical arrangement on a chip.

Floorplanning is the process of deciding how the design will be arranged physically. It involves defining the core and die areas, setting the placement region for standard cells, and planning the locations of input/output (I/O) pins.

In this stage, I explored the floorplanning process using OpenLane and the SKY130A PDK for the PicoRV32A design.

## 2. Floorplanning Parameters

Before starting floorplanning, I looked at some of the important parameters used by OpenLane.

These parameters help define the size and shape of the core and also control the initial I/O pin placement.

| Parameter | Value | Description |
|---|---:|---|
| `FP_CORE_UTIL` | 50% | Target utilization of the core area. |
| `FP_ASPECT_RATIO` | 1 | Defines the ratio between the core height and width. |
| `FP_CORE_MARGIN` | 3.36 µm | Specifies the margin between the core and die boundary. |
| `FP_IO_HMETAL` | 3 | Specifies the horizontal metal layer used for I/O placement. |
| `FP_IO_VMETAL` | 2 | Specifies the vertical metal layer used for I/O placement. |

## 3. Loading the Existing OpenLane Run

Since synthesis was already completed, I continued using the same OpenLane run instead of repeating the synthesis process.

I loaded the existing run using:

```tcl
prep -design picorv32a -tag 12-12_05-37
```

This allowed me to continue the physical design process from the previously generated synthesis results.

## 4. Floorplanning Execution

To start the floorplanning stage, I used the following command in the OpenLane interactive terminal:

```tcl
run_floorplan
```

This command starts the floorplanning process in OpenLane.

During this stage, I observed the following operations:

- Initial floorplan generation
- I/O pin placement
- Tap-cell insertion
- Power Distribution Network (PDN) generation

Each operation contributes to preparing the design for the following physical design stages.

## 5. Core Area

During floorplanning, OpenLane generates reports containing information about the core and die areas.

I checked the core area report:

`3-verilog2def.core_area.rpt`

The reported coordinates were:

```text
5.52 10.88 655.04 658.24
```

These values represent the lower-left and upper-right coordinates of the core area.

The core area defines the region where the standard cells are placed during the physical design process.

## 6. I/O Pin Placement

Input and output pins are the connections through which the design communicates with external circuits.

During floorplanning, OpenLane performs I/O pin placement around the core boundary.

The horizontal and vertical metal layers used for this placement are controlled by the parameters `FP_IO_HMETAL` and `FP_IO_VMETAL`.

## 7. Tap Cells and Decap Cells

Tap cells are inserted during floorplanning as part of the physical design process.

They provide well and substrate connections and help prevent latch-up in CMOS circuits.

Decap cells are used to provide local capacitance in the power distribution network and help reduce power supply noise.

## 8. Power Distribution Network (PDN)

A Power Distribution Network (PDN) is required to distribute power and ground connections throughout the chip.

It provides the supply connections needed by the standard cells.

During floorplanning, OpenLane generates the initial power distribution network for the design.

## 9. Floorplan Visualization Using Magic

After generating the floorplan, I used Magic to visualize the design.

For this, I used:

- SKY130A technology file
- Merged LEF file
- Floorplan DEF file

The merged LEF provides the technology and standard-cell information, while the DEF file contains the physical design information.

Using Magic, I was able to view the generated floorplan and observe its physical layout.

## 10. Results and Observations

Through this stage, I explored how a synthesized netlist is prepared for physical implementation.

I also learned about core area, floorplanning parameters, I/O pin placement, tap cells and the power distribution network.

Visualizing the floorplan using Magic helped me connect the commands executed in OpenLane with the actual physical representation of the design.sss
