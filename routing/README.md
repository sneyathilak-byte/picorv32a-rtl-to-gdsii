# Detailed Routing and Post-Routing Analysis

## 1. Objective

Detailed routing was performed to establish the physical connections between the standard cells in the PicoRV32A design.

The objective was to complete signal routing, check routing-related violations, and evaluate the timing performance of the routed design.

## 2. Tools and Technology

- **Physical Design Tool:** OpenLane v0.21
- **Routing Engine:** TritonRoute
- **Technology:** SKY130A
- **Standard Cell Library:** sky130_fd_sc_hd
- **Design:** PicoRV32A

## 3. Detailed Routing

The detailed routing stage was executed as part of the OpenLane physical design flow.

The routing process connected the placed standard cells using the available metal layers and routing resources.

The generated layout and routing information were used for subsequent parasitic extraction and timing analysis.

## 4. Routing Results

The final summary report contained the following routing results:

| Parameter | Result |
|---|---:|
| TritonRoute Violations | 0 |
| Short Violations | 0 |
| Metal Spacing Violations | 0 |
| Off-Grid Violations | 0 |
| Minimum Hole Violations | 0 |
| Wire Length | 973,675 |
| Number of Vias | 136,956 |

The final summary reported zero violations for the listed routing checks.

## 5. Post-Routing Static Timing Analysis

After routing, parasitic extraction was performed to account for interconnect effects in timing analysis.

The final post-routing timing results were:

| Parameter | Result |
|---|---:|
| Worst Negative Slack (WNS) | -15.87 ns |
| Total Negative Slack (TNS) | -350.59 ns |
| Suggested Clock Frequency | 24.63 MHz |
| Suggested Clock Period | 40.6 ns |

The negative WNS and TNS indicate that setup timing violations remained after routing.

## 6. Observations

1. Detailed routing was completed.
2. The final summary reported zero TritonRoute violations.
3. No short violations were reported in the final summary.
4. Parasitic extraction was performed after routing.
5. Post-routing timing analysis still showed negative setup slack.
6. The routed design required further timing and physical verification.

## 7. Screenshots and Reports

The following screenshots should be included as evidence of the routing and post-routing analysis.

### 7.1 Detailed Routing Progress

<img width="1252" height="763" alt="image" src="https://github.com/user-attachments/assets/8a7e73a5-2b09-4d37-b7fc-b3352d8e783b" />


<img width="1234" height="742" alt="image" src="https://github.com/user-attachments/assets/ddf0fb46-046f-4da4-ab54-b9a3552ed9dc" />


### 7.2 Routing Violation Summary



<img width="1273" height="790" alt="image" src="https://github.com/user-attachments/assets/77bf520a-9438-4e47-aecf-ac3916a249cb" />


### 7.3 Post-Routing WNS and TNS

<img width="1270" height="762" alt="image" src="https://github.com/user-attachments/assets/d091ae12-c439-4337-8c8d-64b547669277" />


### 7.4 SPEF Extraction

<img width="1321" height="787" alt="image" src="https://github.com/user-attachments/assets/a549db3a-00e8-4b67-abba-8fb6e0f601df" />


## 8. Conclusion

Detailed routing and post-routing timing analysis were completed for the PicoRV32A design.

The final summary reported zero TritonRoute violations. However, the post-routing timing results showed a WNS of -15.87 ns and a TNS of -350.59 ns, indicating that setup timing violations remained.

**Next Stage:** Final Layout Generation and Physical Verification.
