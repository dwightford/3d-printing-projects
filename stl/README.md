# Example STL Files

This directory will contain your print-ready STL files organized by project and version.

## Directory Structure

```
stl/
├── project-name/
│   ├── v1/
│   │   ├── part-name-v1-2026-02-13.stl
│   │   └── assembly-v1-2026-02-13.stl
│   └── v2/
│       ├── part-name-v2-2026-02-20.stl
│       └── assembly-v2-2026-02-20.stl
```

## File Naming Convention

Format: `[part-name]-v[version]-[YYYY-MM-DD].stl`

Examples:
- `wall-mount-base-v1-2026-02-13.stl`
- `wall-mount-arm-v2-2026-02-15.stl`
- `cable-cover-v1-2026-02-13.stl`

## Best Practices

1. **One Part = One File**: Export each component separately
2. **Descriptive Names**: Make it clear what the part is
3. **Include Version**: Always add version number
4. **Date Suffix**: Use ISO date format (YYYY-MM-DD)
5. **Check Orientation**: Export in optimal print orientation when possible

## Before Exporting from Fusion 360

- [ ] Verify all dimensions are correct
- [ ] Check that mesh is manifold (watertight)
- [ ] Set refinement to "High" or "Medium"
- [ ] Confirm units are in millimeters
- [ ] Preview mesh quality

## After Export

- [ ] Import into slicer to verify scale
- [ ] Check for any mesh errors
- [ ] Verify file size is reasonable (<50MB typically)
- [ ] Document in project README

## Git Management

STL files are tracked with Git LFS (Large File Storage) to keep repository size manageable.

To verify Git LFS is working:
```bash
git lfs ls-files
```

You should see your `.stl` files listed.
