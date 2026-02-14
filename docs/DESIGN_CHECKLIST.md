# Design Checklist for 3D Printed Parts

## Pre-Design Phase

- [ ] Take accurate measurements of camera and mounting surface
- [ ] Photograph mounting area and camera from multiple angles
- [ ] Identify all connection points and cable routing needs
- [ ] Consider environmental factors (outdoor, indoor, weather exposure)
- [ ] Determine load requirements and safety factors
- [ ] Check existing designs for inspiration (Thingiverse, Printables)

## Fusion 360 Design Phase

### Modeling Best Practices

- [ ] Set units to millimeters (mm)
- [ ] Create components for separate pieces
- [ ] Use parameters for adjustable dimensions
- [ ] Name all components, bodies, and features clearly
- [ ] Add construction planes for key reference points
- [ ] Use timeline to enable easy modifications

### Design for 3D Printing

- [ ] **Wall thickness**: Minimum 1.6mm (4x nozzle width)
- [ ] **Clearances**: Add 0.2-0.3mm for press fits, 0.5mm for loose fits
- [ ] **Overhangs**: Keep under 45° or design with supports in mind
- [ ] **Bridging**: Keep bridges under 10mm or add support
- [ ] **Layer orientation**: Design for optimal strength direction
- [ ] **Thin features**: Avoid features thinner than 0.8mm
- [ ] **Screw holes**: Design 0.2mm smaller than screw diameter for self-tapping

### Structural Considerations

- [ ] Add fillets to internal corners for stress distribution
- [ ] Thicken walls in high-stress areas
- [ ] Consider infill pattern direction for load paths
- [ ] Add ribs or gussets for reinforcement
- [ ] Avoid thin vertical walls that may wobble during printing
- [ ] Design split lines along natural stress lines

### Assembly Design

- [ ] Use snap fits or mechanical fasteners (not glue if possible)
- [ ] Add alignment pins or keys for multi-part assembly
- [ ] Design for tool-free or minimal-tool assembly
- [ ] Include chamfers on insertion features
- [ ] Add version numbers or labels to parts

## Pre-Export Checks

- [ ] Verify all dimensions with measurement reference
- [ ] Check for manifold geometry (watertight mesh)
- [ ] Inspect > Mesh > Preview mesh quality
- [ ] Run Inspect > Interference to check overlapping parts
- [ ] Verify scale is correct (1:1 in Fusion = 1:1 in slicer)

## Exporting STL

- [ ] Right-click body > Save as STL or use Mesh workspace
- [ ] Set refinement to "High" or "Medium"
- [ ] Verify correct unit (mm)
- [ ] Export each component separately if multi-part
- [ ] Name files descriptively with version number

## Slicer Setup (Cura/PrusaSlicer)

- [ ] Import STL and verify dimensions
- [ ] Check and adjust orientation for optimal printing
- [ ] Select appropriate material profile (PLA/PETG/etc.)
- [ ] Adjust layer height (0.12mm fine, 0.2mm standard, 0.28mm fast)
- [ ] Set infill percentage based on strength needs
- [ ] Configure supports if needed
- [ ] Add brim/raft if adhesion is critical
- [ ] Preview all layers for issues
- [ ] Check estimated time and material usage

## Pre-Print

- [ ] Level bed and clean print surface
- [ ] Load correct filament type
- [ ] Verify nozzle temperature is appropriate
- [ ] Check for any clogs or nozzle issues
- [ ] Ensure adequate filament on spool

## Post-Print

- [ ] Let print cool before removing from bed
- [ ] Remove supports carefully
- [ ] Clean up any stringing or blobs
- [ ] Test fit (before installing permanently)
- [ ] Deburr holes and edges if needed
- [ ] Verify measurements against design

## Testing

- [ ] Dry fit all components
- [ ] Check all screw holes with actual hardware
- [ ] Test mounting mechanism
- [ ] Verify cable routing
- [ ] Assess structural integrity
- [ ] Document any issues for v2

## Documentation

- [ ] Take photos of finished print
- [ ] Document actual print time
- [ ] Record filament usage
- [ ] Note any issues or improvements
- [ ] Update project README with results
- [ ] Commit to Git with meaningful message

## Iteration

- [ ] List improvements for next version
- [ ] Save current version before making changes
- [ ] Increment version number
- [ ] Update version history in project README
