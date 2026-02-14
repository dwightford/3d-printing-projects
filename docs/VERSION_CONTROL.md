# Version Control Guidelines for Fusion 360 Projects

## File Format Strategy

### .f3d Files (Fusion 360 Native)
- **When to use**: Active development, frequent iterations
- **Pros**: Editable, parametric history, smaller file size
- **Cons**: Fusion 360 required to open
- **Git handling**: Commit major milestones only (not auto-saves)

### .f3z Files (Fusion 360 Archive)
- **When to use**: Version archival, project completion
- **Pros**: Includes dependencies, self-contained
- **Cons**: Larger file size (5-10x bigger)
- **Git handling**: Tag releases, don't commit every iteration

### Export Formats
- **STEP (.step, .stp)**: Best for CAD interchange, fully parametric
- **STL (.stl)**: For 3D printing only
- **OBJ (.obj)**: For rendering/visualization
- **IGES (.igs)**: Legacy CAD format

## Branching Strategy

### Main Branch
- Production-ready, tested designs
- Only merge after successful test prints
- Tag releases: `v1.0`, `v2.0`, etc.

### Development Branches
```
main
├── dev/wall-mount
├── dev/pole-adapter
└── feature/adjustable-angle
```

### Branch Naming
- `dev/[project-name]` - Active development
- `feature/[feature-name]` - Specific feature work
- `fix/[issue]` - Bug fixes or design corrections
- `experiment/[idea]` - Experimental concepts

## Commit Message Format

```
[Type] Brief description

Detailed description of changes made.

Changes:
- Added reinforcement ribs
- Increased wall thickness to 3mm
- Modified screw hole positioning

Version: v2.1
Status: Printed | Not tested | Failed
```

### Commit Types
- `[DESIGN]` - New design or major changes
- `[ITERATE]` - Minor design improvements
- `[FIX]` - Correction of design flaws
- `[EXPORT]` - Added STL/STEP exports
- `[DOCS]` - Documentation updates
- `[CONFIG]` - Printer settings changes

## Tagging Strategy

### Version Tags
```bash
git tag -a v1.0-wall-mount -m "First working version of wall mount"
git tag -a v2.0-wall-mount -m "Reinforced version with improved cable routing"
git push origin --tags
```

### Tag Naming Convention
- `v[major].[minor]-[project-name]`
- Example: `v1.0-wall-mount`, `v2.1-pole-adapter`

## File Versioning Within Fusion 360

### Naming Convention
```
[project-name]-[part-name]-v[version]-[YYYY-MM-DD].f3d
```

Examples:
- `camera-mount-base-v1-2026-02-13.f3d`
- `camera-mount-arm-v2-2026-02-15.f3d`
- `camera-mount-assembly-v1-2026-02-13.f3d`

### Version Numbering
- `v1`, `v2`, `v3` - Major design changes
- Within a version folder, use date suffixes for iterations
- Don't use `v1.1`, `v1.2` in filenames (use folders instead)

## Directory Structure for Versions

```
projects/
└── wall-mount/
    ├── v1/
    │   ├── wall-mount-v1-2026-02-13.f3d
    │   ├── wall-mount-v1-2026-02-14.f3d (iteration)
    │   └── README.md
    ├── v2/
    │   ├── wall-mount-v2-2026-02-20.f3d
    │   └── README.md
    └── README.md (project overview)
```

## Working with Large Files

### Git LFS (Large File Storage)

Install Git LFS:
```bash
brew install git-lfs
git lfs install
```

Track large file types:
```bash
git lfs track "*.f3d"
git lfs track "*.f3z"
git lfs track "*.stl"
git lfs track "*.3mf"
```

This creates a `.gitattributes` file:
```
*.f3d filter=lfs diff=lfs merge=lfs -text
*.f3z filter=lfs diff=lfs merge=lfs -text
*.stl filter=lfs diff=lfs merge=lfs -text
*.3mf filter=lfs diff=lfs merge=lfs -text
```

### When NOT to Commit
- Auto-save files (`.autosave`)
- Lock files (`.f3d.lock`)
- Temporary files (`*~`, `*.tmp`)
- Personal notes that aren't useful to others
- Failed experiments (unless documenting what NOT to do)

## Workflow Example

### Starting a New Design

```bash
# Create branch
git checkout -b dev/wall-mount

# Create project structure
mkdir -p projects/wall-mount/v1
cp docs/PROJECT_TEMPLATE.md projects/wall-mount/README.md

# Work in Fusion 360, save to projects/wall-mount/v1/

# Commit milestone
git add projects/wall-mount/
git commit -m "[DESIGN] Initial wall mount design

Created base structure with camera mounting points.
- 4x M3 screw holes for camera
- 2x wall anchor points
- Cable routing channel

Version: v1
Status: Not tested"

# Export STL
mkdir -p stl/wall-mount/v1/
# Save STL from Fusion 360

git add stl/wall-mount/v1/
git commit -m "[EXPORT] Added STL for wall mount v1"
```

### After Test Print

```bash
# Document results
# Update projects/wall-mount/README.md with print results

git add projects/wall-mount/README.md
git commit -m "[DOCS] Added v1 test print results

Successfully printed in PLA.
- Print time: 4.5 hours
- No issues with structure
- Screw holes perfect fit

Next: Add cable cover for v2"
```

### Creating New Version

```bash
# For major changes, create v2 folder
mkdir -p projects/wall-mount/v2

# Work on improvements in Fusion 360
# Save as wall-mount-v2-2026-02-20.f3d

git add projects/wall-mount/v2/
git commit -m "[DESIGN] Version 2 with cable cover

Improvements:
- Added snap-on cable cover
- Reinforced mounting points
- Increased wall thickness to 3mm

Version: v2
Status: Not tested"
```

### Merging to Main

```bash
# After successful test
git checkout main
git merge dev/wall-mount

# Tag the release
git tag -a v1.0-wall-mount -m "First production-ready wall mount"
git push origin main --tags
```

## Comparing Versions

### Visual Comparison in Fusion 360
1. Open both versions in separate tabs
2. Use "Compare" feature (if available in your version)
3. Document changes in README

### Git Diff (for documentation)
```bash
git diff v1.0-wall-mount v2.0-wall-mount -- projects/wall-mount/README.md
```

## Backup Strategy

### Cloud Backup
- Fusion 360 auto-saves to Autodesk cloud
- GitHub provides remote backup
- Consider additional backup to cloud storage

### Local Backup
```bash
# Periodic archive of entire repository
tar -czf camera-mount-backup-2026-02-13.tar.gz .
```

### External Drive
- Monthly backup to external drive
- Keep at least 2 previous versions

## Collaboration Guidelines

If working with others:

1. **Pull before starting**: `git pull origin main`
2. **Work in branches**: Never commit directly to main
3. **Clear commit messages**: Document what and why
4. **Test before merging**: Always test print before merging to main
5. **Review changes**: Use pull requests if on GitHub/GitLab

## Recovery Scenarios

### Accidentally deleted file
```bash
git checkout HEAD -- path/to/file.f3d
```

### Go back to previous version
```bash
git log -- projects/wall-mount/v1/wall-mount-v1.f3d
git checkout <commit-hash> -- projects/wall-mount/v1/wall-mount-v1.f3d
```

### Revert entire project to previous state
```bash
git checkout v1.0-wall-mount
# Create new branch from this point if needed
git checkout -b dev/revert-to-v1
```
