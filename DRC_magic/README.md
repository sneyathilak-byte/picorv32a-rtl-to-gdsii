# Day 3 — Design Rule Checking (DRC) Using Magic

## 1. Objective

The objective of this exercise was to understand Design Rule Checking (DRC) in the SKY130 PDK and investigate incorrectly implemented or missing design rules in the older Magic technology file.

Design Rule Checking verifies whether a layout follows the manufacturing constraints specified by the foundry.

These constraints include:
- Minimum spacing between different layers.
- Minimum width of layout geometries.
- Spacing between resistors and diffusion regions.
- Well-related design constraints.
- Proper tap placement.

For this exercise, Magic was used to inspect layout geometries, identify DRC violations and modify the SKY130 technology file to investigate the behaviour of selected rules.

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

The test directory contains the Magic layout files and configuration required for investigating the DRC rules.

## 3. Understanding the Magic Technology File

The SKY130 Magic technology file contains the definitions of the process layers, design rules and other technology-specific information.

The DRC section defines the geometric constraints that Magic checks when analysing a layout.

The technology file was inspected to locate the relevant rule definitions.

The following files were used during the exercise:

- `sky130A.tech` — Technology file containing the DRC definitions.
- `sky130A.tech.backup` — Original backup used for comparison.
- `.magicrc` — Magic configuration file.
- `poly.mag` — Layout used to investigate Poly.9.
- `nwell.mag` — Layout used to investigate Nwell.4.

## 4. Poly.9 — Poly Resistor Spacing Rule

### Objective

The Poly.9 rule concerns the required spacing between polysilicon resistor geometries and nearby layers.

The minimum spacing considered in this exercise was:

**0.48 µm**

The existing technology-file definition was inspected to understand how the rule was implemented.

### Investigation

The `poly.mag` layout was loaded in Magic to inspect the relevant resistor geometry.

The existing Poly.9 definition was examined in `sky130A.tech`.

The rule definitions were modified to investigate the spacing checks involving:

- Polysilicon resistor geometries.
- Different diffusion geometries.
- Non-resistor polysilicon geometries.

### Technology File Modifications

The following rule definitions were added or modified:

```tcl
spacing npres alldiff 480 touching_illegal \
"poly.resistor spacing to N-tap < %d (poly.9)"

spacing npres allpolynonres 480 touching_illegal \
"poly.resistor spacing to N-tap < %d (poly.9)"
```

Additional rule modification:

```tcl
spacing xhrpoly,uhrpoly,xpc allpolynonres 480 touching_illegal \
"xhrpoly/uhrpoly resistor spacing to diffusion < %d (poly.9)"
```

The existing `alldiff` spacing definition for `xhrpoly,uhrpoly,xpc` was also retained.

### Reloading the Technology File

After editing the technology file, the updated definitions were loaded into Magic:

```tcl
tech load sky130A.tech
```

The DRC check was then run:

```tcl
drc check
```

To inspect the reason for a selected DRC violation:

```tcl
drc why
```

This exercise helped demonstrate how modifications to the technology file affect the DRC rules applied by Magic.

## 5. Nwell.4 — N-Well Tap Rule

### Objective

The Nwell.4 rule concerns the presence of an appropriate tap for an N-well region.

The exercise investigated how Magic handles the detection of an N-well region without the required tap.

### Investigation

The `nwell.mag` layout was loaded:

```tcl
load nwell.mag
```

The Nwell.4 rule was investigated in the DRC section of `sky130A.tech`.

A rule definition was added for the full DRC variant:

```tcl
variants (full)
    cifmaxwidth nwell_untapped 0 bend_illegal \
    "Nwell missing tap (nwell.4)"
variants *
```

The technology file was reloaded:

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

The reported DRC count was inspected:

```tcl
drc count
```

### Observation

The Nwell.4 investigation demonstrated the importance of selecting the appropriate DRC style when checking rules that are implemented only in the full DRC variant.

The rule modification was attempted and loaded, but complete verification of the Nwell.4 violation was not achieved because the `drc find` command caused Magic to crash.

Therefore, this rule is documented as an ongoing verification task.

## 6. DRC Commands Used

The following Magic commands were used during the exercise:

| Command | Purpose |
|---|---|
| `load poly.mag` | Load the Poly layout |
| `load nwell.mag` | Load the N-well layout |
| `tech load sky130A.tech` | Load the modified technology file |
| `drc check` | Run the DRC check |
| `drc why` | Inspect the reason for a selected violation |
| `drc count` | Display the DRC error count |
| `drc style drc(full)` | Select the full DRC style |

## 7. Key Learnings

Through this exercise, I explored:

1. The structure and purpose of the DRC section in a Magic technology file.
2. How minimum spacing constraints are defined.
3. How Poly.9 resistor-spacing rules are represented in the SKY130A technology file.
4. How different layer combinations affect DRC rule checking.
5. How N-well tap-related rules are implemented.
6. The difference between standard and full DRC styles.
7. How to reload modified technology files and rerun DRC checks.
8. Why verifying the actual layout behaviour is important after modifying a rule.

## 8. Current Status

- Poly.9: Technology-file modifications made and loaded for testing.
- Nwell.4: Rule modification made and loaded; complete violation verification remains pending.
- DRC testing: Performed using Magic on the supplied test layouts.
- Technology-file comparison: Original backup retained for reference.

This exercise provided practical experience with the relationship between the SKY130 process design rules, Magic technology-file definitions and layout-level DRC checking.