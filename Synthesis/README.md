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

----
### Troubleshooting: Docker Alias Issue

While setting up OpenLane, the existing Docker alias interfered with the execution of Docker commands. To resolve this, the alias was removed using:

```bash
unalias docker
```

After removing the alias, Docker commands could be executed normally.
## **Synthesis**

 Synthesis converts the Verilog RTL code of the PicoRV32A processor into a gate-level netlist using standard cells from the SKY130 library.



After setting up OpenLane, the next step was to run synthesis for the PicoRV32A design.

The Verilog files provided in the VSD environment were used for this process. Synthesis converts the RTL code into a gate-level netlist using standard cells from the SKY130 library.

### Tools Used

- **Yosys** – Used to perform synthesis.
- **ABC** – Used for logic optimisation and mapping.

### Result

The synthesis process was completed successfully, and the gate-level netlist was generated.

----
