# SPEF Parasitic Extraction

## 1. Objective

After detailed routing, parasitic extraction was performed to estimate the resistance and capacitance of the interconnect wires in the PicoRV32A design.

The objective was to generate a Standard Parasitic Exchange Format (SPEF) file and use the extracted parasitics for more realistic post-routing static timing analysis.

## 2. Tools and Technology

- **Physical Design Flow:** OpenLane v0.21
- **Technology:** SKY130A
- **Design:** PicoRV32A
- **Parasitic Format:** SPEF

## 3. Extraction Process

Parasitic extraction was performed after detailed routing.

The extraction process estimated:
- Interconnect resistance.
- Interconnect capacitance.
- Parasitic effects associated with routed nets.

These values were stored in the SPEF file for use during timing analysis.
<img width="1321" height="787" alt="image" src="https://github.com/user-attachments/assets/2e136a55-822f-44d2-b1fd-e88b0efb92cf" />


<img width="1270" height="762" alt="image" src="https://github.com/user-attachments/assets/aa80e00f-0594-494c-b8cb-6f10319fc26a" />


## 4. Post-Extraction Timing Results

The final timing summary reported the following results:

| Parameter | Result |
|---|---:|
| WNS | -15.87 ns |
| TNS | -350.59 ns |

The extracted parasitic information was incorporated into the post-routing timing analysis.
<img width="1270" height="762" alt="image" src="https://github.com/user-attachments/assets/652ad762-1bf1-486d-a50c-96a6e8751e54" />


## 5. Observations

1. Parasitic extraction was completed after detailed routing.
2. The extracted interconnect information was used for post-routing timing analysis.
3. The final timing results continued to show negative setup slack.
4. Interconnect parasitics are important when evaluating the timing performance of a routed design.

## 6. Conclusion

SPEF parasitic extraction was completed as part of the PicoRV32A physical design flow.

The extracted parasitic information enabled post-routing timing analysis that accounted for interconnect resistance and capacitance.

**Next Stage:** Final GDSII Generation.
