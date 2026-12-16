# Clock Tree, Timing Analysis and Routing

This section covers the timing analysis and physical implementation of the clock network in a digital circuit.

The main topics covered are:

1. Timing Analysis with Ideal Clocks
2. Clock Tree Synthesis (CTS)
3. Power-Aware CTS
4. Crosstalk and Clock Net Shielding
5. Timing Analysis with Real Clocks

---

## 1. Timing Analysis with Ideal Clocks

Static Timing Analysis (STA) is used to check whether signals in a digital circuit reach their destination within the required time.

For understanding timing analysis, consider two flip-flops:

- Launch Flip-Flop: Sends the data.
- Capture Flip-Flop: Receives the data.
- Combinational Logic: Logic present between the two flip-flops.

An ideal clock assumes that the clock reaches both flip-flops at exactly the same time.
<img width="1794" height="1030" alt="image" src="https://github.com/user-attachments/assets/2911bb36-7b95-410d-a18a-6d4e1ef2d0f0" />


### Setup Time

Setup time is the minimum time for which the input data must remain stable before the active clock edge.

For a single-clock setup analysis:

\[
\theta < T-S
\]

Where:

- θ = Combinational logic delay
- T = Clock period
- S = Setup time

**Example:**

Given:

- Clock frequency = 1 GHz
- Setup time = 10 ps

\[
T=\frac{1}{F}=1ns
\]

\[
S=10ps=0.01ns
\]

Therefore,

\[
\theta < 1-0.01
\]

\[
\boxed{\theta < 0.99ns}
\]

The combinational logic delay must be less than 0.99 ns to satisfy the setup requirement.

---

## 2. Clock Tree Synthesis (CTS)

Clock Tree Synthesis is the process of creating a clock distribution network to deliver the clock signal to all sequential elements in a design.

Before CTS, the clock is generally treated as an ideal signal. In an actual physical design, the clock must travel through wires and buffers to reach different flip-flops.

### Clock Skew

Clock skew is the difference between the clock arrival times at two flip-flops.

\[
Skew=t_2-t_1
\]

Where:

- \(t_1\) = Clock arrival time at flip-flop 1.
- \(t_2\) = Clock arrival time at flip-flop 2.

The main objective of CTS is to reduce clock skew and maintain balanced clock arrival times.
<img width="1564" height="958" alt="image" src="https://github.com/user-attachments/assets/5e517461-4b25-4a30-bbba-f418eb678888" />


### Clock Tree with Buffering

Clock buffers are inserted into the clock network to distribute the clock signal to different groups of flip-flops.

The buffers help:
- Improve clock signal strength.
- Reduce differences in clock arrival times.
- Distribute the clock to multiple sequential elements.
- Control clock transition time.

The clock network is designed so that the clock reaches different flip-flops with minimal skew.
<img width="1918" height="1005" alt="image" src="https://github.com/user-attachments/assets/e5476b41-bcb6-4292-b0c1-2450938b6a53" />


AFTER
<img width="1901" height="965" alt="image" src="https://github.com/user-attachments/assets/a745f9c3-7d12-4476-ac8a-0ff25eb18fd0" />


---

## 3. Power-Aware Clock Tree Synthesis

Clock signals continuously switch during circuit operation. This switching activity contributes to dynamic power consumption.
<img width="1040" height="745" alt="image" src="https://github.com/user-attachments/assets/596d9e75-4605-4e44-98ac-c8f9eb5434b2" />

Clock gating is used to reduce unnecessary clock switching in parts of a circuit that are not currently required.

### Clock Gating

A clock gating cell controls whether the clock signal is allowed to reach a particular section of the circuit.

An AND gate can be used for active-high enable clock gating:

\[
Y=EN \cdot CLK
\]

Where:
- EN = Enable signal
- CLK = Clock signal
- Y = Gated clock output

When EN is 1, the clock passes through. When EN is 0, the output remains low.

This helps reduce unnecessary switching activity and power consumption.

### Delay Tables and Buffer Tree

The delay of a clock buffer depends on:

- Input slew.
- Output load capacitance.

Delay tables contain values for different combinations of input slew and output load.

These values help determine the delay introduced by each buffer.

A balanced buffer tree is designed by distributing similar loads across buffers at the same level.

---

## 4. Crosstalk and Clock Net Shielding

Crosstalk occurs when signals on nearby wires interfere with each other due to coupling capacitance.

<img width="994" height="704" alt="image" src="https://github.com/user-attachments/assets/7e152d8f-1792-4dd9-970b-c9dc67d9945d" />


A switching signal on one wire can affect the voltage of a neighbouring wire and introduce unwanted noise or glitches.

### Impact of Crosstalk on Clock Skew

Crosstalk can also affect the delay of clock signals.

If one clock path experiences additional delay due to interference, the clock arrival times at different flip-flops may become unequal.

<img width="1798" height="1061" alt="image" src="https://github.com/user-attachments/assets/980b7d96-a895-4a5e-8d5c-610a8dd5a2a4" />


This can increase clock skew and affect timing performance.

### Clock Net Shielding

Clock net shielding is used to reduce coupling between clock wires and neighbouring switching signals.

Additional wires connected to power or ground are placed alongside clock wires.

<img width="1883" height="967" alt="image" src="https://github.com/user-attachments/assets/680a9c0c-f33f-4445-8637-9ecf691dde3a" />


These shield wires help reduce unwanted coupling and improve signal integrity.

---

## 5. Timing Analysis with Real Clocks

After CTS, the clock network contains actual buffers and physical interconnections.




Therefore, the clock no longer reaches all flip-flops at exactly the same time.

Timing analysis must now consider:
- Clock insertion delay.
- Clock skew.
- Setup uncertainty.
- Hold uncertainty.
- Data arrival time.
- Data required time.

### Setup Analysis with Real Clocks

The setup condition is:

\[
\theta+\Delta_1<T+\Delta_2-S-SU
\]

Where:

- θ = Data path delay.
- Δ1 = Clock delay to the launch flip-flop.
- Δ2 = Clock delay to the capture flip-flop.
- T = Clock period.
- S = Setup time.
- SU = Setup uncertainty.

- <img width="1920" height="1034" alt="image" src="https://github.com/user-attachments/assets/70592bf9-4f69-4e20-bdf2-12a7020df782" />


Slack is calculated as:

\[
Slack=Data\ Required\ Time-Data\ Arrival\ Time
\]

Positive slack indicates that the setup requirement is satisfied, while negative slack indicates a setup violation.

### Hold Analysis with Real Clocks

Hold analysis checks whether the new data arrives too early at the capture flip-flop.

<img width="1677" height="1015" alt="image" src="https://github.com/user-attachments/assets/a0ff6555-97c9-4711-9713-4676b08e368b" />

The hold condition is:

\[
\theta+\Delta_1>H+\Delta_2+HU
\]

Where:

- H = Hold time.
- HU = Hold uncertainty.
- Δ1 = Launch clock delay.
- Δ2 = Capture clock delay.
- θ = Minimum data path delay.

A hold violation occurs when the new data reaches the capture flip-flop too early.

---

## 6. Summary

Through this section, I studied:

- Static Timing Analysis with ideal clocks.
- Setup and hold timing requirements.
- Clock Tree Synthesis and clock skew.
- Clock buffer insertion and balanced clock distribution.
- Power-aware CTS and clock gating.
- Crosstalk and clock net shielding.
- Timing analysis with real clocks.
- The effect of clock insertion delay and skew on timing.
