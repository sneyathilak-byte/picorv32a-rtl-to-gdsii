# Final Results and Project Conclusion

## 1. Overall Project Summary

The RTL-to-GDSII implementation of the PicoRV32A design was carried out using OpenLane and the SKY130A technology.

The project covered the major stages of the digital ASIC physical design flow, starting with RTL synthesis and progressing through floorplanning, placement, CTS, routing, parasitic extraction and GDSII generation.

## 2. Final Physical Design Results

The following results were obtained from the final OpenLane summary report.

| Parameter | Result |
|---|---:|
| Design | PicoRV32A |
| Standard Cell Library | sky130_fd_sc_hd |
| Core Utilization | 35% |
| Cell Count | 16,215 |
| Die Area | 0.440202 mm² |
| Total Wire Length | 973,675 |
| Number of Vias | 136,956 |
| Peak Memory Usage | 831.17 MB |
| Total Runtime | 40 min 26 sec |
| Routed Runtime | 23 min 45 sec |

## 3. Final Timing Results

| Parameter | Result |
|---|---:|
| Final WNS | -15.87 ns |
| Final TNS | -350.59 ns |
| Suggested Clock Frequency | 24.63 MHz |
| Suggested Clock Period | 40.6 ns |

The final timing results indicate that setup timing violations remained after routing.

## 4. Physical Verification Summary

| Check | Result |
|---|---|
| Magic DRC | 0 violations reported |
| LVS | 7 total errors |
| Antenna Check | 182 violating nets |
| TritonRoute Violations | 0 |
| KLayout DRC | Not confirmed |

The physical verification results show that additional investigation is required before considering the design fully clean.
<img width="1240" height="771" alt="image" src="https://github.com/user-attachments/assets/ac9a1fee-2371-44d3-95af-ea82358853a1" />


## 5. Learning Outcomes

Through this project, the following concepts and practical skills were explored:

1. Understanding the RTL-to-GDSII implementation flow.
2. Working with OpenLane and the SKY130A PDK.
3. Understanding RTL synthesis and standard-cell mapping.
4. Performing floorplanning and power distribution network generation.
5. Understanding placement and Clock Tree Synthesis.
6. Performing Static Timing Analysis.
7. Understanding detailed routing and parasitic extraction.
8. Generating and inspecting GDSII layouts using Magic.
9. Interpreting DRC, LVS and antenna verification reports.
10. Analyzing timing and physical design results.

## 6. Overall Conclusion

The PicoRV32A RTL-to-GDSII implementation project provided practical experience with the digital ASIC physical design flow using OpenLane and the SKY130A technology.

The design progressed through synthesis, floorplanning, placement, CTS, routing, parasitic extraction and GDSII generation.

The final GDSII layout was generated successfully and inspected using Magic. Magic DRC reported zero violations.

However, timing violations remained, the LVS comparison reported seven errors, and antenna checking identified 182 violating nets.

Therefore, the project demonstrates substantial progress through the RTL-to-GDSII flow while also identifying areas for further timing optimization and physical verification.

**Project Status:** GDSII generated; physical verification and timing closure require further work.
