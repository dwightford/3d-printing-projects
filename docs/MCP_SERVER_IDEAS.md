# MCP Server Ideas for Design Management

Future automation and tooling concepts for the Model Context Protocol server.

## Core Functionality Ideas

### 1. Project Scaffolding
```
Command: create-fusion-project
Input: Project name, type (wall-mount, pole-mount, etc.)
Output: Full directory structure with templates
```
- Auto-create project folders (v1/, v2/, etc.)
- Copy and customize PROJECT_TEMPLATE.md
- Initialize git branch
- Create corresponding STL/gcode directories

### 2. Version Management
```
Command: new-version
Input: Project name, version notes
Output: New version folder with updated docs
```
- Detect current version
- Create next version folder
- Copy latest files as starting point
- Update changelog
- Create git tag

### 3. Export Automation
```
Command: export-for-print
Input: Fusion 360 file path
Output: STL files in correct location
```
- Extract design from Fusion 360 (via API)
- Export to STL with settings
- Place in correct directory structure
- Update documentation with export details

### 4. Design Parameter Extraction
```
Command: extract-parameters
Input: .f3d file
Output: JSON with all parameters
```
- Parse Fusion 360 file
- Extract user parameters (dimensions, etc.)
- Generate BOM if applicable
- Create parameter documentation

### 5. Print History Tracking
```
Command: log-print
Input: Project, version, material, settings
Output: Updated print history database
```
- Track all print attempts
- Record settings used (layer height, infill, etc.)
- Document success/failure
- Calculate total filament used
- Track print time statistics

### 6. Design Search
```
Command: find-design
Input: Search criteria (keywords, dimensions, date)
Output: Matching projects with previews
```
- Search across all projects
- Filter by tags, status, materials
- Full-text search in documentation
- Search by approximate dimensions

### 7. Version Comparison
```
Command: compare-versions
Input: Project name, v1, v2
Output: Diff report
```
- Visual diff of 3D models
- Parameter changes
- Documentation changes
- File size differences
- Print time/material differences

### 8. Slicer Integration
```
Command: slice-design
Input: STL file, printer profile, material
Output: G-code ready to print
```
- Auto-load printer settings
- Apply material profile
- Generate G-code
- Provide time/material estimates
- Save to gcode/ directory

### 9. Documentation Generation
```
Command: generate-docs
Input: Project name
Output: Complete documentation package
```
- Assembly instructions from design
- BOM from parameters
- Print settings recommendations
- Photo placeholders
- Installation guide template

### 10. Measurement Helper
```
Command: measure-from-image
Input: Photo with reference object
Output: Estimated dimensions
```
- Computer vision to detect objects
- Use reference object for scale
- Estimate dimensions
- Generate measurement notes

## Database Schema Ideas

### Projects Table
```json
{
  "id": "wall-mount-001",
  "name": "Wall Mount",
  "description": "Basic wall mount for camera",
  "status": "production",
  "created": "2026-02-13",
  "updated": "2026-02-20",
  "latest_version": "v2",
  "tags": ["wall", "outdoor", "adjustable"]
}
```

### Versions Table
```json
{
  "id": "wall-mount-001-v2",
  "project_id": "wall-mount-001",
  "version": "v2",
  "date": "2026-02-20",
  "status": "tested",
  "files": {
    "fusion": "projects/wall-mount/v2/wall-mount-v2.f3d",
    "stl": ["stl/wall-mount/v2/base.stl", "stl/wall-mount/v2/arm.stl"]
  },
  "parameters": {
    "width": 80,
    "height": 120,
    "thickness": 3
  }
}
```

### Print History Table
```json
{
  "id": "print-001",
  "version_id": "wall-mount-001-v2",
  "date": "2026-02-20",
  "printer": "ender3v2",
  "material": "PLA-black",
  "settings": {
    "layer_height": 0.2,
    "infill": 20,
    "temperature": 200
  },
  "result": "success",
  "time_hours": 4.5,
  "filament_grams": 85,
  "notes": "Perfect print, no issues"
}
```

## API Endpoints (Future)

### RESTful API
```
GET    /api/projects              # List all projects
GET    /api/projects/:id          # Get project details
POST   /api/projects              # Create new project
PUT    /api/projects/:id          # Update project
DELETE /api/projects/:id          # Delete project

GET    /api/versions/:project     # List versions
POST   /api/versions/:project     # Create new version

GET    /api/prints/:version       # Get print history
POST   /api/prints                # Log new print

GET    /api/search?q=keyword      # Search projects
```

## MCP Tools Specification

### Tool: create_fusion_project
```json
{
  "name": "create_fusion_project",
  "description": "Create a new Fusion 360 project structure",
  "inputSchema": {
    "type": "object",
    "properties": {
      "name": {
        "type": "string",
        "description": "Project name in kebab-case"
      },
      "type": {
        "type": "string",
        "enum": ["wall-mount", "pole-mount", "ceiling-mount", "custom"],
        "description": "Type of mount"
      },
      "material": {
        "type": "string",
        "enum": ["PLA", "PETG", "ABS", "TPU"],
        "description": "Intended print material"
      }
    },
    "required": ["name", "type"]
  }
}
```

### Tool: version_design
```json
{
  "name": "version_design",
  "description": "Create a new version of existing design",
  "inputSchema": {
    "type": "object",
    "properties": {
      "project": {
        "type": "string",
        "description": "Project name"
      },
      "changes": {
        "type": "string",
        "description": "Description of changes in new version"
      },
      "copy_from": {
        "type": "string",
        "description": "Previous version to copy from",
        "default": "latest"
      }
    },
    "required": ["project", "changes"]
  }
}
```

### Tool: log_print
```json
{
  "name": "log_print",
  "description": "Log a print attempt with results",
  "inputSchema": {
    "type": "object",
    "properties": {
      "project": {"type": "string"},
      "version": {"type": "string"},
      "material": {"type": "string"},
      "success": {"type": "boolean"},
      "time_hours": {"type": "number"},
      "filament_grams": {"type": "number"},
      "settings": {"type": "object"},
      "notes": {"type": "string"}
    },
    "required": ["project", "version", "success"]
  }
}
```

## Integration Ideas

### Fusion 360 API
- Read design parameters
- Export to various formats
- Batch processing
- Thumbnail generation

### Slicer CLIs
- PrusaSlicer CLI
- Cura CLI (CuraEngine)
- Slic3r CLI
- Automated slicing pipeline

### Git Integration
- Auto-commit on version creation
- Tag releases
- Generate release notes
- PR creation for collaborators

### Cloud Storage
- Backup to S3/B2/etc.
- Share designs
- Collaborative editing tracking

## UI/UX Ideas

### Web Dashboard
- View all projects with thumbnails
- Filter by status, material, date
- Print history charts
- Filament usage tracking
- Search functionality

### CLI Tool
```bash
fusion-mgr create wall-mount-v2
fusion-mgr export wall-mount v2 --format stl
fusion-mgr print-log wall-mount v2 --success --time 4.5h
fusion-mgr search "adjustable angle"
```

### VS Code Extension
- Browse projects in sidebar
- Quick actions (new version, export, etc.)
- Inline documentation
- Parameter editing
- Print log entry

## Implementation Priority

1. ✅ Manual structure (current)
2. Basic CLI for project creation
3. Print logging system
4. Search functionality
5. Version management automation
6. Fusion 360 integration
7. Slicer integration
8. Web dashboard
9. Advanced analytics

## Next Steps

- Prototype basic CLI tool in Python
- Define MCP server protocol
- Create SQLite database schema
- Build core functionality
- Test with real projects
- Iterate and improve
