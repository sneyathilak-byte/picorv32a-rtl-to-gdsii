# Final GDSII Generation

## 1. Objective

The objective of this stage was to generate the final GDSII layout of the PicoRV32A design after completing the physical design stages.

GDSII is a standard layout file format used to represent the physical geometry of an integrated circuit.

## 2. Tools and Technology

- **Physical Design Flow:** OpenLane v0.21
- **Technology:** SKY130A
- **Standard Cell Library:** sky130_fd_sc_hd
- **Design:** PicoRV32A
- **Output Format:** GDSII

## 3. GDSII Generation

The final GDSII layout was generated through the OpenLane physical design flow.

The generated layout contains the physical representation of the design, including standard cells, routing interconnections, and other layout structures.

## 4. Generated Output

The final GDSII file is:

`results/magic/picorv32a.gds`

| Parameter | Result |
|---|---|
| Design | PicoRV32A |
| Output file | picorv32a.gds |
| Format | GDSII |
| File size | Approximately 47 MB |
| Generation status | File generated successfully |


Figure X: Full-Chip GDSII Layout of PicoRV32A Opened in Magic VLSI.

<img width="1308" height="831" alt="image" src="https://github.com/user-attachments/assets/ad1473c0-fb1e-4988-8292-0e7ff154dc87" />

## 5. Layout Inspection

The generated GDSII file was opened using Magic with the SKY130A technology file.

The layout was inspected to verify that the generated physical design could be loaded and viewed.
<img width="1261" height="760" alt="image" src="https://github.com/user-attachments/assets/1ca3ae09-b71d-4e17-9f2e-3188e5ca8365" />

### LEF and MAGLEF View Generation

The LEF generation process was completed for the PicoRV32A design using the SKY130A technology.

Magic VLSI successfully read the generated LEF file and generated the corresponding MAGLEF view.

<img width="1282" height="781" alt="image" src="https://github.com/user-attachments/assets/96e2588c-ab55-4466-845f-8b2b49e0d2af" />



## 6. Observations

1. The final GDSII file was generated.
2. The generated file was approximately 47 MB in size.
3. The layout was successfully opened in Magic.
4. Full-chip and detailed layout views were inspected.
5. Physical verification results are documented separately.

## 7. Conclusion

The final GDSII layout of PicoRV32A was generated successfully and inspected using Magic.

This completed the layout-generation stage of the physical design flow.

**Next Stage:** Physical Verification, including DRC, LVS and Antenna Checks.
::
