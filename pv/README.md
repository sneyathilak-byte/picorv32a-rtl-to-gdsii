# Physical Verification

## 1. Objective

Physical verification was performed to evaluate the generated PicoRV32A layout against physical design rules and connectivity requirements.

The verification included:
- Design Rule Checking (DRC)
- Layout Versus Schematic (LVS)
- Antenna Rule Checking

## 2. Tools and Technology

- **Physical Design Flow:** OpenLane v0.21
- **Layout Inspection:** Magic
- **Technology:** SKY130A
- **Design:** PicoRV32A

## 3. Design Rule Checking (DRC)

Magic DRC was performed on the generated GDSII layout.

The Magic DRC report showed:

| Parameter | Result |
|---|---:|
| DRC Violations | 0 |
| Verification Status | Zero violations reported |

The report indicated a violation count of zero.
<img width="1288" height="774" alt="image" src="https://github.com/user-attachments/assets/724d675a-494b-4173-8515-34bc85c99888" />


## 4. Layout Versus Schematic (LVS)

LVS was attempted to compare the extracted layout netlist with the reference netlist.

The following results were observed:

| Parameter | Result |
|---|---:|
| Device Count Difference | 0 |
| Net Count Difference | 6 |
| Unmatched Nets | 1 |
| Unmatched Devices | 0 |
| Unmatched Pins | 0 |
| Property Failures | 0 |
| Total Errors | 7 |

The LVS comparison reported seven total errors. Therefore, LVS was not considered a clean pass.

## 5. Antenna Rule Checking

Antenna checking was performed to identify nets that violated antenna rules.

The reported results were:
<img width="1270" height="766" alt="image" src="https://github.com/user-attachments/assets/5491a2d6-bfec-42b9-865c-3560dd3c530f" />


| Parameter | Result |
|---|---:|
| Total Nets | 17,161 |
| Violating Nets | 182 |
| Violating Pins | 221 |

The report identified antenna violations that would require further investigation.

## 6. KLayout DRC Status

KLayout DRC was also investigated. However, a completed report with a final verification summary was not available.

Therefore, KLayout DRC is classified as **not confirmed** rather than passed.

## 7. Verification Summary

| Verification | Result |
|---|---|
| Magic DRC | 0 violations reported |
| LVS | 7 total errors |
| Antenna Check | 182 violating nets |
| KLayout DRC | Not confirmed |

## 8. Conclusion

Physical verification was performed on the generated PicoRV32A layout.

Magic DRC reported zero violations. However, the LVS comparison reported seven errors, and antenna checking identified 182 violating nets.

KLayout DRC completion could not be confirmed from the available report.

These results document the verification status of the current layout and identify areas requiring further investigation.
