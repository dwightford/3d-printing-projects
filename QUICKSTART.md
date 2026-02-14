# Quick Start Guide

## Initial Setup (One Time)

### 1. Install Git LFS (for large files)
```bash
brew install git-lfs
git lfs install
```

### 2. Initialize Repository
```bash
cd /path/to/REOLINK-4K-PoE-Security-Camera-mount
git init
git add .
git commit -m "Initial repository setup"
```

### 3. Optional: Setup Remote Repository
```bash
# Create repo on GitHub/GitLab
git remote add origin https://github.com/yourusername/camera-mount.git
git branch -M main
git push -u origin main
```

## Starting Your First Design

### Step 1: Gather Requirements
1. Document physical measurements of parts to be designed
2. Take reference photos and save to `references/[project-name]/` directory
3. Note material requirements, environmental factors, and constraints
4. Create a reference document like `references/[project-name]/specs.md`

### Step 2: Create Project Structure
```bash
# Create new project folder (replace 'my-project' with your project name)
mkdir -p projects/my-project/v1
mkdir -p stl/my-project/v1
cp docs/PROJECT_TEMPLATE.md projects/my-project/README.md
```

### Step 3: Design in Fusion 360
1. Open Fusion 360
2. Create new design
3. Model your part based on measurements
4. Save to `projects/my-project/v1/my-project-v1-2026-02-13.f3d`

**Design Tips:**
- Use parameters for adjustable dimensions
- Keep wall thickness ≥ 1.6mm (4x nozzle width)
- Add 0.2-0.3mm clearance for press fits
- Review [docs/DESIGN_CHECKLIST.md](docs/DESIGN_CHECKLIST.md)

### Step 4: Export STL
1. In Fusion 360: Right-click body > Save as STL
2. Save to `stl/my-project/v1/my-project-v1-2026-02-13.stl`
3. Verify scale is correct (1:1)

### Step 5: Slice for Printing
1. Open Cura or PrusaSlicer
2. Import STL from `stl/my-project/v1/`
3. Load Ender 3 V2 profile (see [printer-profiles/ender3v2.md](printer-profiles/ender3v2.md))
4. Adjust settings:
   - Material: PLA/PETG
   - Layer height: 0.2mm
   - Infill: 20% (or higher for strength)
   - Supports: If needed
5. Slice and save G-code to `gcode/`

### Step 6: Print
1. Level bed
2. Clean print surface
3. Load filament
4. Start print
5. Monitor first layer

### Step 7: Document Results
1. Open `projects/my-project/README.md`
2. Fill in Version History section:
   - Print settings used
   - Print time and filament used
   - Success or issues encountered
   - Photos of result
3. Note improvements for next version

### Step 8: Commit to Git
```bash
git add projects/my-project/
git add stl/my-project/
git commit -m "[DESIGN] Initial my-project design v1

Created basic structure.
- List key features
- Note important details

Status: Printed successfully in PLA
Print time: X hours
Next: Future improvements"

# Tag if this is a working version
git tag v1.0-my-project
```

## Iterating on a Design

### Creating v2 from v1
```bash
# Create v2 structure
mkdir -p projects/my-project/v2
mkdir -p stl/my-project/v2

# Optional: Copy v1 file as starting point
cp projects/my-project/v1/my-project-v1.f3d \
   projects/my-project/v2/my-project-v2-2026-02-20.f3d
```

1. Open v2 file in Fusion 360
2. Make improvements
3. Save periodically
4. Export new STL when ready
5. Test print
6. Document changes in README.md
7. Commit to Git

## Daily Workflow

### Before Each Design Session
```bash
git pull  # If collaborating or working from multiple machines
```

### During Design
- Save frequently in Fusion 360
- Use meaningful filenames with dates
- Take notes of design decisions

### After Design Session
```bash
git status
git add projects/[your-project]/
git commit -m "[DESIGN] Brief description of changes"
```

### After Successful Print
```bash
git add projects/[your-project]/README.md stl/
git commit -m "[TESTED] v1 print successful - documented results"
git tag v1.0-[project-name]
git push origin main --tags
```

## Common Commands

### Create New Project
```bash
mkdir -p projects/[project-name]/v1
mkdir -p stl/[project-name]/v1
cp docs/PROJECT_TEMPLATE.md projects/[project-name]/README.md
```

### Check Status
```bash
git status
git log --oneline
git tag
```

### View History
```bash
git log --oneline --graph --all
git log -- projects/wall-mount/  # History of specific project
```

### Undo Changes
```bash
git checkout -- filename           # Undo unstaged changes
git reset HEAD filename            # Unstage file
git revert HEAD                    # Undo last commit
```

## Troubleshooting

### Fusion 360 file won't open
- Check for `.lock` files and delete them
- Try opening `.f3z` archive version if available
- Check Fusion 360 version compatibility

### Git Large File Issues
- Ensure Git LFS is installed: `git lfs install`
- Check `.gitattributes` is tracking file types
- Re-track if needed: `git lfs track "*.stl"`

### Print Failures
- Review [docs/PRINTING_GUIDE.md](docs/PRINTING_GUIDE.md)
- Check [printer-profiles/ender3v2.md](printer-profiles/ender3v2.md)
- Consult [docs/DESIGN_CHECKLIST.md](docs/DESIGN_CHECKLIST.md)

## Next Steps

1. ✅ Repository is set up
2. Measure your camera (use [references/camera-specs.md](references/camera-specs.md))
3. Create your first project following steps above
4. Iterate and improve
5. Document everything
6. Consider building MCP server later (see [docs/MCP_SERVER_IDEAS.md](docs/MCP_SERVER_IDEAS.md))

## Resources

- **Fusion 360 Tutorials**: [Autodesk Learn](https://help.autodesk.com/view/fusion360/ENU/courses/)
- **3D Printing Basics**: [All3DP](https://all3dp.com/1/3d-printing-beginner-guide/)
- **Ender 3 Community**: [r/ender3](https://reddit.com/r/ender3)
- **Git Basics**: [Git Handbook](https://guides.github.com/introduction/git-handbook/)

---

**Happy designing! 🎨🖨️**
