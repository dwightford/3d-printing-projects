# Fusion 360 Projects

This directory contains your Fusion 360 design files organized by project.

## Organization

```
projects/
├── project-name/
│   ├── v1/
│   │   ├── design-v1-2026-02-13.f3d
│   │   ├── design-v1-2026-02-14.f3d (iteration)
│   │   └── design-v1-FINAL.f3z (archive)
│   ├── v2/
│   │   └── design-v2-2026-02-20.f3d
│   └── README.md (project documentation)
```

## File Types

### .f3d (Fusion 360 Design)
- Editable native Fusion 360 format
- Preserves parametric history
- Smaller file size (~10-50MB typically)
- **Use for**: Active development

### .f3z (Fusion 360 Archive)
- Compressed archive with all dependencies
- Larger file size (~50-200MB)
- Includes linked components and references
- **Use for**: Final version archival

### When to use which:
- **Daily work**: Save as `.f3d`
- **Sharing**: Export as `.f3z`
- **Archiving**: Export `.f3z` for long-term storage
- **Git commits**: Commit `.f3d` at milestones, archive `.f3z` separately

## Naming Convention

Format: `[project-name]-[part-name]-v[version]-[YYYY-MM-DD].f3d`

Examples:
- `camera-mount-base-v1-2026-02-13.f3d`
- `camera-mount-arm-v1-2026-02-13.f3d`
- `camera-mount-assembly-v1-2026-02-13.f3d`

## Version Management

### Major Versions (v1, v2, v3)
Use when making significant changes:
- Complete redesign
- Different approach/concept
- Major structural changes
- Change in base requirements

### Iterations (date suffix)
Use for minor improvements within same version:
- `wall-mount-v1-2026-02-13.f3d` (initial)
- `wall-mount-v1-2026-02-14.f3d` (tweaked dimensions)
- `wall-mount-v1-2026-02-15.f3d` (added feature)

## Best Practices

### In Fusion 360
1. **Use Parameters**: Define key dimensions as parameters
2. **Name Everything**: Components, bodies, sketches, features
3. **Component Organization**: Create components for separate parts
4. **Timeline Management**: Keep timeline clean, delete failed experiments
5. **Save Often**: Fusion 360 auto-saves, but manual saves create restore points

### Design for 3D Printing
- Wall thickness: Minimum 1.6mm (4x nozzle diameter)
- Overhangs: Keep under 45° or plan for supports
- Clearances: Add 0.2-0.3mm for press fits
- Orientation: Consider print orientation during design
- Review: [docs/DESIGN_CHECKLIST.md](../docs/DESIGN_CHECKLIST.md)

### File Management
- Create new folder for each version
- Copy PROJECT_TEMPLATE.md for each project
- Document changes in project README
- Commit to Git after significant milestones
- Tag releases when design is tested and working

## Creating a New Project

```bash
# Create structure
mkdir -p projects/my-new-mount/v1

# Copy template
cp docs/PROJECT_TEMPLATE.md projects/my-new-mount/README.md

# Edit the README with your project details
code projects/my-new-mount/README.md
```

## Fusion 360 Settings

### Recommended Preferences
- Units: Millimeters (mm)
- Auto-save: Every 5 minutes
- Default save location: This projects/ directory

### Export Settings for STL
- Format: Binary (smaller file)
- Refinement: High
- Structure: One file per body
- Unit: Millimeter

## Collaboration

If working with others:
1. Use `.f3z` format for sharing complete projects
2. Export STEP files for CAD interchange
3. Document parameters and design intent
4. Include assembly instructions if multi-part

## Backup Strategy

Your designs are backed up in multiple places:
1. **Fusion 360 Cloud**: Auto-saved versions
2. **Local Repository**: This Git repo
3. **Remote Git**: GitHub/GitLab (if configured)
4. **Manual Backups**: Periodic `.f3z` exports

## Troubleshooting

### Can't Open File
- Check for `.lock` files and delete them
- Try "Open from Cloud" in Fusion 360
- Open `.f3z` archive if available
- Recover from Fusion 360 auto-save

### File Size Large
- Run "Remove Features" to clean history
- Delete unused components
- Export as `.f3z` and reimport (compresses)
- Check for hidden/large sketch patterns

### Lost Work
- Check Fusion 360 cloud version history
- Look for auto-save files in system temp directory
- Check Git history: `git log -- projects/[name]/`
- Restore from backup if available

## Resources

- [Fusion 360 File Management](https://help.autodesk.com/view/fusion360/ENU/?guid=GUID-73EE3C7D-7F38-4C4E-8A37-E4B5E3B1E0F0)
- [Design Best Practices](../docs/DESIGN_CHECKLIST.md)
- [Version Control Guide](../docs/VERSION_CONTROL.md)
