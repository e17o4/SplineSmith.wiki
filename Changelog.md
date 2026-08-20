Here in lies my change logs:

## Hotfix 1
fixed the release twice. forgot the zip file oops.

## SplineSmith v0.1.0

Initial working release of **SplineSmith**, a lightweight textured spline/path editor for Foundry VTT V14.

### Added

* Textured spline paths rendered directly on Foundry scenes
* Repeating PNG/WebP textures along paths
* Catmull-Rom smoothing for curved paths
* Optional unsmoothed segmented paths
* Click-to-place path control nodes
* Editable control points after path creation
* Dragging existing nodes to reshape paths
* Insert Node and Remove Node controls
* Delete Path and Draw New controls
* Adjustable path width
* Adjustable texture scale/repeat
* Adjustable opacity
* Foundry File Picker integration for choosing textures
* Scene-specific path saving and automatic reloading
* Path data stored using Foundry Scene flags
* GM-only path editing controls
* SplineSmith tools integrated into Foundry's Tiles toolbar
* Editor panel showing current path/node selection state
* Enter to finish drawing a path
* Escape to cancel the current path

### Packaging / Installation

* Created Foundry-compatible `module.json`
* Added GitHub repository, manifest, and download URLs
* Added installable ZIP package
* Set up GitHub release installation support
* Corrected manifest installation to use the raw `module.json` URL rather than the GitHub webpage or ZIP URL

### Tested

* Module installs successfully in Foundry VTT V14
* Textured curved paths render successfully
* Repeating textures follow spline geometry
* Path nodes display and can be selected/edited
* Editor controls load and function in Foundry
