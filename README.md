# 3D Printing Projects

Fusion 360 designs and 3D printing projects organized for version control, iteration, and easy retrieval.

## Repository Structure

```
.
├── projects/           # Fusion 360 project files (.f3d, .f3z)
│   ├── [project-1]/
│   │   ├── v1/        # Version-controlled iterations
│   │   ├── v2/
│   │   └── README.md  # Project-specific notes
│   └── [project-2]/
│       └── v1/
├── exports/           # Exported formats (STEP, IGES, etc.)
├── stl/              # Print-ready STL files
│   ├── [project-1]/
│   │   ├── v1/
│   │   └── v2/
│   └── [project-2]/
│       └── v1/
├── gcode/            # Sliced G-code files (Ender 3 V2)
├── docs/             # Documentation and guides
├── references/       # Measurements, photos, inspiration
│   ├── [project-1]/  # Project-specific references
│   └── [project-2]/
└── printer-profiles/ # Printer and slicer settings
```

## Workflow

### 1. Starting a New Design

1. Create a new folder in `projects/[descriptive-name]/`
2. Copy the project template from `docs/PROJECT_TEMPLATE.md`
3. Work on your design in Fusion 360
4. Save as `.f3d` or export as `.f3z` for archiving

### 2. Versioning

- Use semantic versioning: `v1`, `v2`, `v3`, etc.
- Major changes = new version folder
- Minor iterations = save with date suffix: `mount-v2-2026-02-13.f3d`
- Document changes in the project README

### 3. Exporting for Print

1. Export STL from Fusion 360
2. Save to `stl/[project-name]/v[X]/`
3. Name format: `[part-name]-v[X]-[date].stl`
4. Slice in Cura/PrusaSlicer using Ender 3 V2 profile
5. Save G-code to `gcode/` with same naming convention

### 4. Documentation

- Take photos of measurements (save to `references/`)
- Document print settings in project README
- Note issues and improvements for next version

## Naming Conventions

- **Projects**: `kebab-case` (e.g., `wall-mount`, `pole-adapter`)
- **Files**: `[part-name]-v[version]-[YYYY-MM-DD].[ext]`
- **Branches**: `feature/[description]`, `version/v[X]`

## Ender 3 V2 Specifications

- Build Volume: 220 x 220 x 250 mm
- Nozzle: 0.4mm (stock)
- Materials: PLA, PETG, TPU
- See `printer-profiles/ender3v2.md` for detailed settings

## Git Best Practices

- **Commit** after each design session with meaningful messages
- **Tag** working versions: `git tag v1.0-wall-mount`
- **.f3d files**: Save frequently, commit major milestones
- **.f3z files**: Use for archiving complete versions
- **STL files**: Commit print-ready files only
- **G-code**: Optional, can be regenerated (large files)

## File Size Management

- Fusion 360 files can be large (10-100MB+)
- Consider Git LFS for large binary files
- Archive old versions periodically

## Future MCP Server Ideas

- Auto-generate project structure
- Version tracking and comparison
- Print history logging
- Parameter extraction from designs
- BOM generation
- Integration with slicer settings

## Getting Started

1. Clone this repository
2. Open Fusion 360
3. Set default save location to `projects/`
4. Review [START_HERE.md](START_HERE.md) for complete setup guide
5. Start your first project!

## Example Projects

This repository can contain any 3D printing project:
- **Mounts & Brackets**: Camera mounts, wall brackets, phone holders
- **Organizers**: Drawer organizers, tool holders, cable management
- **Enclosures**: Electronics cases, project boxes
- **Replacements**: Custom replacement parts, adapter pieces
- **Creative Projects**: Art, sculptures, toys, gifts
- **Functional Parts**: Anything you need to make or fix

## Resources

- [Fusion 360 Documentation](https://help.autodesk.com/view/fusion360/)
- [Ender 3 V2 Setup](https://www.creality.com/products/ender-3-v2-3d-printer)
- [3D Printing Best Practices](./docs/PRINTING_GUIDE.md)
