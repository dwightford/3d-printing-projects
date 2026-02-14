# 3D Printing Guide for Ender 3 V2

## Printer Specifications

- **Build Volume**: 220mm (W) x 220mm (D) x 250mm (H)
- **Nozzle Diameter**: 0.4mm (stock)
- **Max Nozzle Temp**: 260°C
- **Max Bed Temp**: 100°C
- **Filament Diameter**: 1.75mm
- **Print Surface**: Carborundum glass / magnetic PEI / others

## Material Profiles

### PLA (Polylactic Acid)
**Best for**: Indoor use, prototypes, low-stress parts

- **Nozzle Temp**: 190-220°C (start at 200°C)
- **Bed Temp**: 50-60°C (start at 60°C)
- **Print Speed**: 40-60 mm/s
- **Retraction**: 5-6mm @ 45 mm/s
- **Cooling**: 100% after first layer
- **Pros**: Easy to print, good detail, biodegradable
- **Cons**: Brittle, low heat resistance, not UV resistant

### PETG (Polyethylene Terephthalate Glycol)
**Best for**: Outdoor use, weatherproof parts, durable components

- **Nozzle Temp**: 230-250°C (start at 240°C)
- **Bed Temp**: 75-85°C (start at 80°C)
- **Print Speed**: 30-50 mm/s
- **Retraction**: 3-5mm @ 40 mm/s
- **Cooling**: 30-50% (reduce stringing)
- **Pros**: Strong, flexible, weather-resistant, food-safe
- **Cons**: Stringy, requires tuning, can stick to nozzle

### TPU (Thermoplastic Polyurethane)
**Best for**: Flexible parts, gaskets, shock absorption

- **Nozzle Temp**: 220-240°C
- **Bed Temp**: 40-60°C
- **Print Speed**: 15-30 mm/s (SLOW)
- **Retraction**: 1-2mm @ 25 mm/s (minimal)
- **Cooling**: 0-30%
- **Pros**: Flexible, durable, impact resistant
- **Cons**: Difficult to print, requires slow speeds

### ABS (Acrylonitrile Butadiene Styrene)
**Best for**: High-temp applications, strong functional parts

- **Nozzle Temp**: 220-250°C
- **Bed Temp**: 95-110°C
- **Print Speed**: 40-60 mm/s
- **Cooling**: Minimal (0-20%)
- **Enclosure**: Highly recommended
- **Pros**: Strong, heat resistant, post-processable with acetone
- **Cons**: Warping issues, requires enclosure, fumes

## Recommended Slicer Settings

### Standard Quality Profile (PLA)

```
Layer Height: 0.2mm
Initial Layer Height: 0.2mm
Line Width: 0.4mm

Wall Count: 4
Top Layers: 5
Bottom Layers: 5

Infill Density: 20%
Infill Pattern: Gyroid / Cubic

Print Speed: 50 mm/s
Outer Wall Speed: 25 mm/s
First Layer Speed: 20 mm/s

Retraction Distance: 6mm
Retraction Speed: 45 mm/s
Combing: Within Infill

Support: Generate when needed
Support Pattern: Zig-zag
Support Density: 15%
Support Overhang Angle: 50°

Adhesion: Skirt (or Brim if warping)
Build Plate Adhesion: None / Brim

Cooling: 100% after layer 2
```

### High Quality / Detail Profile

- Layer Height: 0.12mm
- Print Speed: 30-40 mm/s
- Wall Count: 4-6
- Top/Bottom Layers: 6-8

### Functional / Strong Parts Profile

- Layer Height: 0.2-0.24mm
- Infill: 30-50%
- Infill Pattern: Gyroid (strong) / Grid / Cubic
- Wall Count: 4-6
- Print axis oriented for strength

## Common Issues & Solutions

### First Layer Not Sticking

- **Re-level the bed** (most common cause)
- Clean bed with isopropyl alcohol
- Increase bed temperature by 5°C
- Add brim or raft
- Use glue stick or hairspray on bed
- Slow down first layer speed (10-15 mm/s)

### Warping / Lifting Corners

- Increase bed temperature
- Add brim (10-20mm)
- Disable cooling fan for first 5-10 layers
- Use enclosure (for ABS/PETG)
- Ensure bed is level
- Check for drafts

### Stringing / Oozing

- Enable retraction (6mm for Ender 3 V2)
- Lower nozzle temperature by 5-10°C
- Increase retraction speed (50-60 mm/s)
- Increase travel speed (150-200 mm/s)
- Enable "Combing" mode in slicer

### Layer Shifting

- Check belt tension (should be tight like guitar string)
- Reduce print speed
- Check for mechanical obstructions
- Verify stepper motor currents
- Check for loose pulleys

### Under-Extrusion

- Check for clogged nozzle
- Increase nozzle temperature
- Check filament diameter in slicer (should be 1.75mm)
- Calibrate E-steps
- Check extruder tension
- Verify flow rate (usually 100%)

### Over-Extrusion

- Calibrate E-steps
- Reduce flow rate (95-98%)
- Lower nozzle temperature
- Reduce print speed

## Maintenance Schedule

### Before Each Print
- [ ] Check bed level at all corners
- [ ] Clean print surface with IPA
- [ ] Verify filament is loaded and not tangled
- [ ] Check nozzle is clean (no residue)

### Weekly (if printing regularly)
- [ ] Re-level bed
- [ ] Clean nozzle thoroughly
- [ ] Check belt tension
- [ ] Lubricate Z-axis lead screw
- [ ] Clean print bed surface

### Monthly
- [ ] Check all mechanical connections
- [ ] Inspect belts for wear
- [ ] Clean extruder gears
- [ ] Verify stepper motor connections
- [ ] Update firmware if needed

### As Needed
- [ ] Replace nozzle (every 100-200 hours)
- [ ] Replace PTFE tube (if worn)
- [ ] Replace bed surface (if damaged)
- [ ] Upgrade cooling fans (if failing)

## Calibration Guide

### Bed Leveling
1. Home all axes
2. Disable steppers
3. Use paper method (slight friction)
4. Check all 4 corners + center
5. Repeat until consistent

### E-steps Calibration
1. Mark filament 120mm from extruder
2. Extrude 100mm via LCD or terminal
3. Measure remaining distance
4. Calculate: New E-steps = Current E-steps × (100 / Actual)
5. Update firmware settings

### Flow Rate Calibration
1. Print single-wall cube (0.4mm wall)
2. Measure actual wall thickness with calipers
3. Calculate: New Flow = Current Flow × (Expected / Actual)
4. Adjust flow rate in slicer

### Temperature Tower
1. Download temperature tower STL
2. Slice with temperature changes per height
3. Print and examine quality at each temp
4. Use temperature with best layer adhesion + detail

## Recommended Upgrades

1. **Metal Extruder** - Replace plastic extruder (common failure point)
2. **Yellow Springs** - Better, stiffer bed springs (less frequent leveling)
3. **Capricorn PTFE Tube** - Better heat resistance, less friction
4. **BLTouch** - Auto bed leveling probe (advanced)
5. **Glass Bed** - More consistent surface (many include this)
6. **All-Metal Hot End** - For high-temp filaments (not needed for PLA/PETG)

## Resources

- [Ender 3 V2 Manual](https://www.creality.com/products/ender-3-v2-3d-printer)
- [Teaching Tech Calibration](https://teachingtechyt.github.io/calibration.html)
- [3D Printing Troubleshooting Guide](https://www.simplify3d.com/support/print-quality-troubleshooting/)
- r/ender3 Subreddit for community support
