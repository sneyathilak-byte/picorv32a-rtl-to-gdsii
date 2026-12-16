Design Rule Checking (DRC) Using Magic

## 1. Objective

The objective of this exercise was to understand Design Rule Checking (DRC) in the SKY130 PDK and investigate the implementation of selected design rules in the Magic technology file.

DRC verifies whether a layout follows the manufacturing constraints specified by the foundry.

These constraints include:
- Minimum spacing between different layers.
- Minimum width of layout geometries.
- Spacing between resistor and diffusion regions.
- Well-related design constraints.
- Proper tap placement.

Magic VLSI was used to inspect layouts, investigate DRC violations and modify selected rules in the SKY130A technology file.

## 2. Tools and Environment

- Operating System: Ubuntu
- Layout Editor: Magic VLSI
- Process Design Kit: SKY130A
- Technology File: `sky130A.tech`
- Test Directory: `drc_tests`

Working directory:

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane/vsdstdcelldesign/drc_tests
```

### Files Used

| File | Purpose |
|---|---|
| `sky130A.tech` | Technology file containing DRC definitions |
| `sky130A.tech.backup` | Original technology-file backup |
| `.magicrc` | Magic configuration |
| `poly.mag` | Poly layout investigation |
| `nwell.mag` | N-well layout investigation |

## 3. Poly Layout Investigation

### Objective

The first part involved examining the polysilicon layout in Magic and understanding how layout geometries interact with the defined design rules.

### Procedure

- Opened the `poly.mag` layout in Magic.
- Inspected the existing layout geometries.
- Worked with the layout using Magic's editing and geometry tools.
- Experimented with copying and arranging geometrical shapes.
- Reloaded the technology file to investigate the corresponding DRC behaviour.
- Ran DRC checks to identify reported violations.

- 

### Observation

During the investigation, Magic reported **53 DRC errors** for the layout.

This provided an opportunity to examine how layout geometry and technology-file rules influence DRC results.

The reported errors were investigated as part of the exercise rather than treated as successfully resolved violations.

## 4. Poly.9 — Poly Resistor Spacing Rule

### Objective

The Poly.9 rule concerns the required spacing between polysilicon resistor geometries and nearby layers.

The minimum spacing investigated in this exercise was:

**480 nm (0.48 µm)**

### Investigation

The Poly.9 definitions were located in the DRC section of `sky130A.tech`.
<img width="1600" height="799" alt="image" src="https://github.com/user-attachments/assets/62199c7c-188a-4a9e-b503-535c7882053d" />


The existing definitions were inspected using terminal commands and compared against the original backup.

The investigation focused on:
- NPRES resistor spacing.
- Spacing between resistor geometries and diffusion layers.
- Spacing between resistor geometries and non-resistor polysilicon layers.
- XHRPOLY and UHRPOLY resistor-spacing definitions.

### Technology File Modifications

The following definitions were added or modified:

```tcl
spacing npres alldiff 480 touching_illegal \
"poly.resistor spacing to N-tap < %d (poly.9)"

spacing npres allpolynonres 480 touching_illegal \
"poly.resistor spacing to N-tap < %d (poly.9)"
```

An additional definition was introduced for XHRPOLY/UHRPOLY:

```tcl
spacing xhrpoly,uhrpoly,xpc allpolynonres 480 touching_illegal \
"xhrpoly/uhrpoly resistor spacing to diffusion < %d (poly.9)"
```

The existing `alldiff` spacing definition for `xhrpoly,uhrpoly,xpc` was retained.

### Reloading the Technology File

After modifying the technology file, the updated definitions were loaded into Magic:

```tcl
tech load sky130A.tech
```

The DRC check was performed using:

```tcl
drc check
```

To investigate a selected violation:

```tcl
drc why
```
<img width="963" height="325" alt="image" src="https://github.com/user-attachments/assets/8cc48c35-a55e-40e7-884f-357eb8cf9a75" />





<img width="945" height="594" alt="image" src="https://github.com/user-attachments/assets/de1f0262-4299-4d4f-9134-4803e6ca2523" />


The changes were compared against the original backup to inspect the modifications.
<img width="945" height="594" alt="image" src="https://github.com/user-attachments/assets/65ba6719-f333-408c-a8dd-2b4544fa4aec" />


## 5. Nwell.4 — N-Well Tap Rule

### Objective

The Nwell.4 investigation focused on the detection of N-well regions without the required tap.

### Investigation

The `nwell.mag` layout was loaded:

```tcl
load nwell.mag
```
<img width="1005" height="628" alt="image" src="https://github.com/user-attachments/assets/81fe1199-2083-45db-aeeb-13f6a0be59ac" />

The Nwell.4 definition was investigated in the DRC section of `sky130A.tech`.

A rule definition was added under the full DRC variant:

```tcl
variants (full)
    cifmaxwidth nwell_untapped 0 bend_illegal \
    "Nwell missing tap (nwell.4)"
variants *
```

### Loading and Testing

The modified technology file was loaded:

```tcl
tech load sky130A.tech
```

The full DRC style was selected:

```tcl
drc style drc(full)
```

The DRC check was executed:

```tcl
drc check
```

The error count was inspected:

```tcl
drc count
```

### Observation

The Nwell.4 investigation demonstrated the importance of selecting the appropriate DRC style when checking rules implemented under the full DRC variant.

The modified rule was loaded and tested. However, complete verification of the expected violation remained pending because the `drc find` command caused Magic to crash.

## 6. Magic Commands Used

| Command | Purpose |
|---|---|
| `load poly.mag` | Load the Poly layout |
| `load nwell.mag` | Load the N-well layout |
| `tech load sky130A.tech` | Load the modified technology file |
| `drc check` | Execute DRC |
| `drc why` | Inspect the reason for a selected violation |
| `drc count` | Display the DRC error count |
| `drc style drc(full)` | Select the full DRC style |

## 7. Key Learnings

Through this exercise, I explored:

1. The purpose of Design Rule Checking in physical layout design.
2. How Magic interprets layout geometries and identifies violations.
3. The structure of the DRC section in a technology file.
4. How minimum spacing rules are defined.
5. How Poly.9 resistor-spacing definitions are implemented.
6. How different layer combinations influence spacing checks.
7. How N-well tap-related rules are represented.
8. The difference between standard and full DRC styles.
9. How to modify, reload and investigate technology-file rules.
10. Why DRC verification is necessary after modifying technology definitions.

## 8. Exercise Status

| Task | Status |
|---|---|
| Poly layout investigation | Performed |
| Poly layout geometry editing | Performed |
| Initial DRC investigation | Performed — 53 errors reported |
| Poly.9 technology-file investigation | Performed |
| Poly.9 rule modifications | Made and loaded for testing |
| Nwell.4 rule investigation | Performed |
| Nwell.4 rule modification | Made and loaded |

## 9. Conclusion

This exercise provided practical experience with Magic VLSI's DRC functionality and the SKY130A technology file.

By investigating Poly.9 and Nwell.4, I explored how design rules are defined, modified and tested. The exercise also demonstrated the importance of comparing technology-file changes against an original backup and verifying the resulting DRC behaviour.
