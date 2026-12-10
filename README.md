# Imagery Studio

A browser-based creative workspace built from the requirements in `Draft`. The original draft is intentionally preserved and is not modified by this implementation.

## Run
Open `index.html` from a static web server or publish this branch with GitHub Pages. The 3D workspace loads Three.js and OrbitControls from jsDelivr, so an internet connection is needed for that mode.

## Included in this build
- Infinite 2D workspace with zoom, Space-drag camera panning and a right-click object context menu, numeric canvas rotation, grid toggle, and high-resolution PNG export.
- Keyboard shortcuts for every creation tool, undo/redo, save/export, grid, and view centering. Press `?` or use the `?` button to view the shortcut guide.
- Brush, eraser, selection/move, line, rectangle, ellipse, text, image, table, and chart objects.
- Image import, sampled-color background removal, polygon image cutout, and object rotation/cropping workflow.
- Inspector with object dimensions, position, rotation, fill/stroke, and layer selection.
- 3D Studio with orbit camera, grid, extruded rectangle/ellipse geometry, tube strokes, textured image/text planes, and TransformControls.
- Local autosave, undo/redo, editable project JSON backup, project import, and SVG export.

## Notes
This is the first implementation pass, not a claim of feature parity with Blender or Unity. Background removal is color/tolerance based rather than AI segmentation. 3D conversion currently generates geometry for the supported 2D object types; advanced mesh sculpting, material nodes, rigging, animation, and full document interoperability are future development areas.

## Deployment
Enable GitHub Pages for the `imagery-studio` branch and set the source to the repository root.
