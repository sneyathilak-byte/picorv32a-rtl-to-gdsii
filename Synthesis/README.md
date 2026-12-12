# **SYNTHESIS**
## **Openlane Setup**

The first step was to set up and access the OpenLane environment in Ubuntu.

OpenLane was launched using Docker, and the working directory was accessed to locate the PicoRV32A design files.

Once the design files were located, the environment was ready to start the RTL-to-GDSII flow.
## 1. Starting OpenLane Through Docker

The OpenLane environment was accessed through Docker in Ubuntu. The following steps were followed to start the OpenLane flow.

### Step 1: Open Ubuntu Terminal

Opened the terminal in the Ubuntu virtual machine.

### Step 2: Navigate to the OpenLane Directory

Moved to the OpenLane working directory using:

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
```
----
### Troubleshooting: Docker Alias Issue

While setting up OpenLane, the existing Docker alias interfered with the execution of Docker commands. To resolve this, the alias was removed using:

```bash
unalias docker
```

![Unaliasing docker](../images/dockeralias.jpeg)

After removing the alias, Docker commands could be executed normally.

### Step 3: Start the Docker Container

Started the OpenLane Docker container using:

```bash
docker run -it \
-v $(pwd):/openLANE_flow \
-v $PDK_ROOT:$PDK_ROOT \
-e PDK_ROOT=$PDK_ROOT \
-u $(id -u $USER):$(id -g $USER) \
efabless/openlane:v0.21
```

This command starts the OpenLane environment inside a Docker container and provides access to the required working directory and PDK files.

### Step 4: Start OpenLane in Interactive Mode

Once inside the Docker container, OpenLane was started using:

```bash
./flow.tcl -interactive
```

This opens the interactive OpenLane environment, where the design flow commands can be executed.

---

### Step 5: Load the OpenLane Package

At the OpenLane interactive prompt, the following command was executed:

```tcl
package require openlane 0.9
```

This loads the required OpenLane package.

![Started Openlane interactive mode and loaded the package required](../images/Openlane.jpeg)


## **Synthesis**

After setting up OpenLane, the next step was to run synthesis for the PicoRV32A design.

The Verilog files provided in the VSD environment were used for this process. Synthesis converts the RTL code into a gate-level netlist using standard cells from the SKY130 library.


## 2. Preparing the PicoRV32A Design

The PicoRV32A design was prepared using the following command:

```tcl
prep -design picorv32a
```

This prepares the design for the synthesis flow by loading its configuration and RTL files.

![PicoRV32A Design Preparation](../images/design_picor32a.jpeg)

## 3. Running Synthesis

Synthesis converts the Verilog RTL code of the PicoRV32A processor into a gate-level netlist using standard cells from the SKY130 library.

After preparing the design, synthesis was started using:

```tcl
run_synthesis
```

### Tools Used

- **Yosys** – Used to perform synthesis.
- **ABC** – Used for logic optimisation and mapping.

### Synthesis Completion

The synthesis process completed successfully, and the gate-level netlist was generated.

![Synthesis Completion](../images/synthesis_completion.jpeg)

### Synthesis Statistics

The synthesis output provided the following information about the design:

| Parameter | Value |
|---|---:|
| Number of wires | 14,596 |
| Number of wire bits | 14,978 |
| Number of public wires | 1,565 |
| Number of public wire bits | 1,947 |
| Number of memories | 0 |
| Number of memory bits | 0 |
| Number of processes | 0 |
| **Number of cells** | **14,876** |
| **Chip area** | **147712.918400** |

The synthesis statistics also show the individual SKY130 standard-cell types and their respective counts.

![Synthesis Statistics](../images/synthesis_statistics_1.jpeg)

![Synthesis Statistics](../images/synthesis_statistics_2.jpeg)


The synthesis results show the mapped gate-level netlist of the PicoRV32A processor using SKY130 standard cells. The statistics provide information about the total number of cells, wires, and the area occupied by the synthesized design.

---

### Flip-Flop Ratio

The flip-flop ratio represents the percentage of flip-flops among the total number of cells in the synthesized design.

**Calculation:**

### Flip-Flop Ratio

Flip-flop ratio = flip-flops / total cells
                = 1613 / 14876
                = 0.1084
                = 10.84% (about 1 flip-flop in every 10 cells)

----

### Tools Used

- **Yosys** – Used to perform synthesis.
- **ABC** – Used for logic optimisation and mapping.

### Result

The synthesis process was completed successfully, and the gate-level netlist was generated.

----
