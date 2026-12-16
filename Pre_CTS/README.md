# Pre-CTS Static Timing Analysis (STA)

## 1. Objective

Pre-CTS Static Timing Analysis was performed to evaluate the timing performance of the PicoRV32A design after placement and before Clock Tree Synthesis (CTS).

The objective was to identify setup and hold timing violations, examine critical timing paths, and establish a baseline for subsequent timing optimization.

## 2. Tools and Configuration

**Tool:** OpenSTA v2.4.0

**Technology:** SKY130A

**Design:** PicoRV32A

**OpenLane Version:** v0.21

The timing analysis used the following files:

- `sky130_fd_sc_hd__slow.lib` – Slow-corner timing library.
- `sky130_fd_sc_hd__fast.lib` – Fast-corner timing library.
- `picorv32a.synthesis.v` – Synthesized PicoRV32A netlist.
- `my_base.sdc` – Design timing constraints.
- `pre_sta.conf` – OpenSTA configuration script.

The analysis was performed using the synthesized netlist and the specified timing constraints.

## 3. Timing Analysis Setup

The following commands were used in OpenSTA:

```tcl
read_liberty -max ./designs/picorv32a/src/sky130_fd_sc_hd__slow.lib
read_liberty -min ./designs/picorv32a/src/sky130_fd_sc_hd__fast.lib

read_verilog ./designs/picorv32a/runs/15-12_no_extra_lef/results/synthesis/picorv32a.synthesis.v

link_design picorv32a

read_sdc ./designs/picorv32a/src/my_base.sdc

report_checks -path_delay max
report_checks -path_delay min
report_tns
report_wns
```

The slow-corner library was used for maximum-delay analysis, while the fast-corner library was used for minimum-delay analysis.

## 4. Pre-CTS Timing Results

The following results were obtained from OpenSTA:

| Parameter | Result |
|---|---:|
| Worst Negative Slack (WNS) | -36.62 ns |
| Total Negative Slack (TNS) | -3854.15 ns |
| Worst Reported Setup Slack | -36.62 ns (VIOLATED) |
| Worst Reported Hold Slack | +0.24 ns (MET) |
| Critical Path Data Arrival Time | 48.32 ns |
| Data Required Time | 11.71 ns |

## 5. Setup Timing Analysis

The reported worst setup slack was:

**WNS = -36.62 ns**

The negative slack indicates that the worst reported setup path does not meet its required timing.

The critical path report showed a relatively long logic chain containing multiple logic gates, including OR gates.

This suggests that logic depth contributes to the observed delay. However, the exact RTL function responsible for the critical path has not yet been conclusively identified.

## 6. Hold Timing Analysis

The worst reported hold slack was:

**+0.24 ns (MET)**

The reported worst hold path has positive slack.

This indicates that the particular reported hold path meets its hold requirement. It does not establish that all hold paths in the design meet timing.

## 7. Critical Path Investigation

The critical setup path was examined using OpenSTA's timing reports.

The investigation included:

- Examining the startpoint and endpoint.
- Inspecting the sequence of combinational logic cells.
- Observing the accumulated cell and net delays.
- Identifying the presence of multiple OR gates.
- Inspecting a selected net using `report_net -connections`.

One inspected net, `_10910_`, had five load pins.

However, no conclusion was established that this net represents a high-fanout timing problem.

## 8. Pre-CTS Timing Observations

The following observations were made:

1. The design exhibits setup timing violations before CTS.
2. The worst reported hold path has positive slack.
3. The clock network delay is ideal because CTS has not yet been performed.
4. The inspected critical path contains a relatively long combinational logic chain.
5. Further investigation is needed to determine suitable timing optimization strategies.

## 9. Timing Reports and Screenshots

The following screenshots document the pre-CTS timing analysis.

### 9.1 Setup Timing Report

<img width="1276" height="763" alt="image" src="https://github.com/user-attachments/assets/a9de17ca-6d07-4a21-afcf-fe6fddfd6209" />


### 9.2 Hold Timing Report

<img width="1285" height="766" alt="image" src="https://github.com/user-attachments/assets/825a1c24-74d5-4c9c-80a2-0b2e4c3b98a9" />


### 9.3 WNS and TNS Results

<img width="1285" height="766" alt="image" src="https://github.com/user-attachments/assets/5cbf8356-44c7-489d-a005-0804880eb89d" />


### 9.4 Critical Path Investigation

<img width="1275" height="772" alt="image" src="https://github.com/user-attachments/assets/5ee92d4a-e618-498d-b4b6-c6ce4ae291c0" />


## 10. Conclusion

Pre-CTS Static Timing Analysis successfully established the baseline timing performance of the placed PicoRV32A design.

The analysis identified a worst setup slack of -36.62 ns and a total negative slack of -3854.15 ns.

The reported worst hold path showed positive slack of +0.24 ns.

The results indicate that setup timing optimization requires further investigation before completing the remaining physical design stages.

**Next Stage:** Timing ECO investigation, followed by Clock Tree Synthesis (CTS) and post-CTS timing analysis.
