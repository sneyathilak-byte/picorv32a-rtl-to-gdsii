## Running OpenLANE Flow for PicoRV32A

### Starting OpenLANE

Navigated to the OpenLANE working directory and launched the OpenLANE Docker environment.

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
docker
```

Started OpenLANE in interactive mode:

```bash
./flow.tcl -interactive
```

Loaded the OpenLANE package:

```tcl
package require openlane 0.9
```

### Preparing the Design

Selected the PicoRV32A design and prepared it for the physical design flow.

```tcl
prep -design picorv32a -tag 15-12_no_extra_lef
```

During preparation, OpenLANE loads the design configuration, SKY130A PDK files, standard-cell libraries and LEF files required for the flow.

### Running Synthesis

Performed RTL synthesis using Yosys.

```tcl
run_synthesis
```

Synthesis converts the RTL Verilog description into a gate-level netlist by mapping the logic to available standard cells.

**Result:** Synthesis completed successfully.

The generated synthesis netlist, logs and reports are available inside:

```text
designs/picorv32a/runs/15-12_no_extra_lef/
```

### Running Floorplanning

After successful synthesis, proceeded with floorplanning.

```tcl
run_floorplan
```

Floorplanning is used to define the physical dimensions of the design and prepare the layout for the subsequent implementation stages.

The main operations performed during this stage include:

- Die and core area definition.
- Standard-cell row creation.
- I/O pin placement.
- Tapcell and decap cell insertion.
- Power Distribution Network (PDN) generation.

**Result:** Floorplanning and PDN generation completed successfully.

The PDN generation establishes the power and ground distribution network throughout the design.

### Running Standard Cell Placement

After floorplanning, performed standard-cell placement using OpenROAD.

```tcl
run_placement
```

During placement, the synthesized standard cells are positioned within the available core area. Placement optimization and legalization are performed to obtain a legal arrangement of cells.

KLayout was used to generate a screenshot of the placed design.

**Placement Results:**

| Parameter | Value |
|---|---:|
| Design Area | 405208.6 µm² |
| Fixed Area | 8841.0 µm² |
| Movable Area | 141512.0 µm² |
| Utilization | 36% |
| Padded Utilization | 53% |
| Number of Rows | 234 |
| Original HPWL | 698284.0 µm |
| Legalized HPWL | 711228.1 µm |

**Understanding HPWL:**

HPWL stands for Half-Perimeter Wire Length. It estimates the wire length required to connect cells based on the bounding boxes of their connected pins.

The detailed placement stage reported an HPWL reduction of approximately 1.8% after optimization.

**Placement result:** Standard-cell placement completed successfully.

### Placement Output Files

The generated placement results are available in:

```text
designs/picorv32a/runs/15-12_no_extra_lef/results/placement/
```

Important files:

```text
picorv32a.placement.def
picorv32a.placement.def.png
```

- `.def` file contains the physical placement information.
- `.png` file provides a visual representation of the placed design.

### Placement Screenshot
![Uploading image.png…]()



<img width="1279" height="765" alt="image" src="https://github.com/user-attachments/assets/96b7bfcd-9078-40ab-9204-b391cf9812b5" />


### Commands Used

The following are the main OpenLANE commands used to execute the flow:

```tcl
prep -design picorv32a -tag 15-12_no_extra_lef

run_synthesis

run_floorplan

run_placement
```
