# Clock Tree Synthesis (CTS) and Post-CTS Static Timing Analysis

## 1. Objective

Clock Tree Synthesis (CTS) was performed to build the clock distribution network for the PicoRV32A design.

The objective was to distribute the clock signal to the sequential elements while analyzing clock latency, skew, and timing performance after CTS.

## 2. Tools and Technology

- **Physical Design Tool:** OpenLane v0.21
- **Technology:** SKY130A
- **Standard Cell Library:** sky130_fd_sc_hd
- **Design:** PicoRV32A

## 3. Clock Tree Synthesis

During CTS, the clock distribution network was constructed using clock buffers and related standard cells.

The clock network was then analyzed to determine its impact on setup and hold timing.

## 4. Clock Latency and Skew

The following values were observed in the CTS timing analysis:

| Parameter | Result |
|---|---:|
| Launch Clock Latency | 5.00 ns |
| Capture Clock Latency | 1.34 ns |
| Clock Skew | 3.66 ns |
| CRPR | 0 ns |

The difference between launch and capture clock latency resulted in a clock skew of 3.66 ns.

## 5. Post-CTS Timing Results

The post-CTS timing analysis produced the following results:

| Parameter | Result |
|---|---:|
| Worst Negative Slack (WNS) | -15.69 ns |
| Total Negative Slack (TNS) | -329.10 ns |

The timing results showed an improvement compared with the initial pre-CTS baseline.

### Timing Comparison

| Timing Stage | WNS | TNS |
|---|---:|---:|
| Pre-CTS Baseline | -36.62 ns | -3854.15 ns |
| Post-CTS | -15.69 ns | -329.10 ns |

## 6. Timing Optimization After CTS

Further timing optimization was performed using the OpenLane timing optimization stage.

The reported optimized timing results were:

| Parameter | Result |
|---|---:|
| Optimized WNS | -14.37 ns |
| Optimized TNS | -311.03 ns |

These results indicate an improvement in both WNS and TNS compared with the post-CTS results.

However, the negative slack values indicate that setup timing violations remained.

## 7. Observations

1. CTS generated the clock distribution network.
2. The reported clock skew was 3.66 ns.
3. Post-CTS timing showed improved WNS and TNS compared with the pre-CTS baseline.
4. Further timing optimization improved the reported slack values.
5. Setup timing violations were still present after optimization.

## 8. Conclusion

Clock Tree Synthesis and post-CTS timing analysis were completed for the PicoRV32A design.

The WNS improved from -36.62 ns before CTS to -15.69 ns after CTS. Further timing optimization improved the WNS to -14.37 ns.

Although timing performance improved significantly, the design still exhibited negative setup slack.

**Next Stage:** Detailed Routing and Post-Routing Timing Analysis.
## 8. Screenshots and Timing Reports

The following screenshots document the Clock Tree Synthesis and post-CTS timing analysis.

### 8.1 Clock Tree Synthesis Results

![CTS Results](CTS/screenshots/cts/cts_results.png)

### 8.2 Post-CTS Setup Timing Report

![Post-CTS Setup Timing](CTS/screenshots/post_cts/post_cts_setup.png)

### 8.3 Post-CTS Hold Timing Report

![Post-CTS Hold Timing](CTS/screenshots/post_cts/post_cts_hold.png)

### 8.4 Post-CTS WNS and TNS

![Post-CTS WNS and TNS](CTS/screenshots/post_cts/post_cts_wns_tns.png)

### 8.5 Timing Optimization Results

![Timing Optimization Results](CTS/screenshots/post_cts/timing_optimization.png)

---

## 9. Conclusion

Clock Tree Synthesis and post-CTS timing analysis were completed for the PicoRV32A design.

The WNS improved from -36.62 ns before CTS to -15.69 ns after CTS. Further timing optimization improved the WNS to -14.37 ns.

Although timing performance improved significantly, the design still exhibited negative setup slack.

**Next Stage:** Detailed Routing and Post-Routing Timing Analysis.