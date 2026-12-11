# **SYNTHESIS**
## **Openlane Setup**

The first step was to set up and access the OpenLane environment in Ubuntu.

OpenLane was launched using Docker, and the working directory was accessed to locate the PicoRV32A design files.

Once the design files were located, the environment was ready to start the RTL-to-GDSII flow.

----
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
