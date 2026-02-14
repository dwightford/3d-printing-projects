# Ender 3 V2 Printer Profile

## Machine Settings

```
Printer Name: Creality Ender 3 V2
Build Volume: 220 x 220 x 250 mm
Origin: Front-Left Corner
Heated Bed: Yes
Nozzle Size: 0.4mm (stock)
Filament Diameter: 1.75mm
```

## G-code Flavor
Marlin

## Start G-code

```gcode
; Ender 3 V2 Start G-code
G28 ; Home all axes
G92 E0 ; Reset extruder
G1 Z2.0 F3000 ; Move Z axis up
G1 X10.1 Y20 Z0.3 F5000.0 ; Move to start position
G1 X10.1 Y200.0 Z0.3 F1500.0 E15 ; Draw first line
G1 X10.4 Y200.0 Z0.3 F5000.0 ; Move to side
G1 X10.4 Y20 Z0.3 F1500.0 E30 ; Draw second line
G92 E0 ; Reset extruder
G1 Z2.0 F3000 ; Move Z up to prevent scratching
```

## End G-code

```gcode
; Ender 3 V2 End G-code
G91 ; Relative positioning
G1 E-2 F2700 ; Retract filament
G1 E-2 Z0.2 F2400 ; Retract more and raise Z
G1 X5 Y5 F3000 ; Wipe out
G1 Z10 ; Raise Z more
G90 ; Absolute positioning
G1 X0 Y220 ; Present print
M106 S0 ; Turn off fan
M104 S0 ; Turn off hotend
M140 S0 ; Turn off bed
M84 X Y E ; Disable all steppers but Z
```

## Firmware Details

- **Default Firmware**: Marlin 2.0.x
- **Bootloader**: Some V2s come with bootloader, some don't
- **Screen**: 4.3" Color UI
- **Upgradable**: Yes (via microSD card)

## Hardware Notes

### Stock Configuration
- **Extruder**: Plastic Bowden (prone to cracking)
- **Bed Surface**: Carborundum glass
- **Power Supply**: Meanwell 350W
- **Stepper Drivers**: TMC2208 (silent)
- **Bed Springs**: Stock (yellow recommended upgrade)

### Recommended First Upgrades
1. Metal extruder assembly ($15-20)
2. Yellow bed springs ($10)
3. Capricorn PTFE tube ($15)

## Calibration Values

### Default Steps/mm
```
X: 80
Y: 80
Z: 400
E: 93 (approximate, calibrate yours)
```

### Acceleration Limits
```
Max X/Y: 500 mm/s²
Max Z: 100 mm/s²
Max E: 5000 mm/s²
```

### Jerk Settings
```
X: 10 mm/s
Y: 10 mm/s
Z: 0.3 mm/s
E: 5 mm/s
```

## PID Values (Reference)

These will vary per machine - tune yours!

### Hotend (Ender 3 V2 typical)
```
M301 P22.20 I1.08 D114.00
```

### Bed (Ender 3 V2 typical)
```
M304 P462.10 I85.47 D624.59
```

## Probe Offset (if BLTouch installed)

```
X Offset: -44mm
Y Offset: -6mm
Z Offset: -2.5mm (calibrate after installation)
```

## Bed Mesh (Manual Bed Leveling)

Use 3x3 or 5x5 mesh:
```
M420 S1 ; Enable bed leveling
G29 ; Auto bed level (if BLTouch)
```

## Material-Specific Tweaks

### PLA
- First layer speed: 20 mm/s
- First layer temp: +5°C from normal
- Fan: Off for first 2 layers, then 100%

### PETG
- First layer speed: 15 mm/s
- Z-offset: -0.02mm to -0.05mm (squish first layer)
- Fan: 30-50% max
- Watch for stringing - tune retraction

### TPU (Flexible)
- Print speed: Max 25 mm/s
- Retraction: Minimal (2mm max)
- Direct drive upgrade highly recommended

## Slicer Profiles Location

Store slicer-specific profiles here:
- `Cura/`: Cura profiles (.curaprofile)
- `PrusaSlicer/`: PrusaSlicer profiles (.ini)
- `Simplify3D/`: S3D profiles (.fff)

## Maintenance Log Template

```
Date: YYYY-MM-DD
Hours Printed: XXX
---
[ ] Bed leveled
[ ] Nozzle cleaned
[ ] Belts checked
[ ] Z-axis lubricated
[ ] Issues found: [description]
[ ] Parts replaced: [list]
```

## Print Time Estimates

Based on 0.2mm layer height, 20% infill:

| Part Size | Estimated Time |
|-----------|----------------|
| Small (50x50x50mm) | 2-3 hours |
| Medium (100x100x50mm) | 6-8 hours |
| Large (200x200x50mm) | 20-24 hours |
| Camera Mount (typical) | 4-6 hours |

## Filament Consumption

| Brand | Type | Color | Purchased | Used (g) | Remaining | Notes |
|-------|------|-------|-----------|----------|-----------|-------|
| | PLA | Black | YYYY-MM-DD | 0g | 1000g | |
| | PETG | Gray | YYYY-MM-DD | 0g | 1000g | |

## Common Commands

```gcode
M503 ; Display current settings
M500 ; Save settings to EEPROM
M502 ; Reset to factory defaults
M501 ; Load settings from EEPROM

M104 S200 ; Set hotend temp (no wait)
M109 S200 ; Set hotend temp (wait)
M140 S60 ; Set bed temp (no wait)
M190 S60 ; Set bed temp (wait)

G28 ; Auto home all
G28 X Y ; Home X and Y only
G29 ; Auto bed level (if enabled)

M92 E93 ; Set E-steps
M500 ; Save

M301 P22.20 I1.08 D114.00 ; Set hotend PID
M500 ; Save
```

## Troubleshooting Quick Reference

| Issue | Quick Fix |
|-------|-----------|
| Not sticking | Re-level bed, clean with IPA |
| Stringing | Lower temp 5-10°C, increase retraction |
| Under-extrusion | Check nozzle clog, increase temp |
| Layer shifting | Check belt tension, reduce speed |
| Warping | Increase bed temp, add brim |
| Grinding filament | Reduce extruder tension |

## Resources

- [Ender 3 V2 Official Page](https://www.creality.com/products/ender-3-v2-3d-printer)
- [r/ender3 Subreddit](https://reddit.com/r/ender3)
- [Teaching Tech Calibration Site](https://teachingtechyt.github.io/calibration.html)
- [Thingiverse Ender 3 Upgrades](https://www.thingiverse.com/search?q=ender+3+upgrade)
