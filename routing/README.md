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

![Detailed Routing Progress](Routing/screenshots/detailed_routing.png)

### 7.2 Routing Violation Summary

![Routing Violation Summary](Routing/screenshots/routing_violations.png)

### 7.3 Post-Routing Setup Timing

![Post-Routing Setup Timing](Routing/screenshots/post_routing_setup.png)

### 7.4 Post-Routing WNS and TNS

![Post-Routing WNS and TNS](Routing/screenshots/post_routing_wns_tns.png)

### 7.5 SPEF Extraction

![SPEF Extraction](Routing/screenshots/spef_extraction.png)

## 8. Conclusion

Detailed routing and post-routing timing analysis were completed for the PicoRV32A design.

The final summary reported zero TritonRoute violations. However, the post-routing timing results showed a WNS of -15.87 ns and a TNS of -350.59 ns, indicating that setup timing violations remained.

**Next Stage:** Final Layout Generation and Physical Verification.