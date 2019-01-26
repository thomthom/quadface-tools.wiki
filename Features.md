# Features

## Access

* Tools > QuadFace Tools
* View > Toolbars > QuadFace Tools
* Context Menu > QuadFace Tools* (Version 0.2.0)

_* Enable Context Menu from Tools > QuadFace Tools > Preferences_

[[Images/Toolbar_v0_7_0.png]]

## Documentation

### Selection Tool

Because the native selection tool is not aware of non-planar quads, a custom selection tool is provided. It will let you select quad faces as you would with normal faces. It also let you select the edges of quads that are hidden without having to turn on Hidden Geometry.

[[Images/SelectionTool.png|Selection Tool]]

# Highlight Poles

_Added in Version 0.7.0_

You can toggle pole highlight overlay to see where your N and E poles are.

_Context Menu > Poles > Highlight Poles_

[[Images/Poles.png|Highlight Poles]]

### Grow / Shrink Selection

Extends of contracts the selection by the neighboring entities in the selection.

[[Images/GrowSelection.png|Grow Shrink Selection]]

### Select Rings

Select Rings. Use the Plus and Minus buttons to increment or decrement the selection in steps.

[[Images/RingSelection.png|Select Rings]]

### Select Loops

Select Loops. Use the Plus and Minus buttons to increment or decrement the selection in steps.

[[Images/LoopSelection.png|Select Loops]]

### Select Region to Loop

_Added in Version 0.2.0_

Selected a bordering ring around the selected entities.

[[Images/RegionToLoop.png|Region To Loop]]

### Select Loop to Region

_Added in Version 0.7.0_

Selects a region from a loop of edges. The region filled is the one where there is a marker edge.

[[Images/LoopToRegion.png|Loop To Region]]

### Select Quads from Edges

_Added in Version 0.4.0_

Selects quads where the current selection include at least two of the quad's edges.

### Select Bounding Edges

_Added in Version 0.4.0_

Selects the bounding edges of selected faces.

### Deselect Triangulation

_Added in Version 0.4.0_

Deselects all edges that acts is the divider of triangulated quads.

### Smooth / Unsmooth Quads

_Added in Version 0.2.0_

The native smoothing function in SketchUp will destroy triangulated quads. Use these functions to perform a smooth that preserves the integrity of the quads.

### Connect Edges

_Added in Version 0.3.0_

Creates new edges between pairs of selected edges.

**Ctrl+MouseMove** Adds edges to selection

**Shift+MouseMove** Toggles edges to selection

**Ctrl+Shift+MouseMove** Removes edges to selection

**Parameters**
* **Segments** controls the number of segments inserted between each pair.
* **Pinch** controls the spacing between the segments. ( -100 to 100 ) Negative values space the segments closer while positive values space them wider apart.

Click on an inputbox in the HUD (Heads Up Display) to control which parameter you can adjust by using the VCB.

Apply by using the HUD, context menu or press Return to commit the current preview.

[[Images/ConnectEdges.png]]

### Insert Loops

_Added in Version 0.3.0_

Insert loops based on the rings from the selected edges.

[[Images/InsertLoops.png]]

### Remove Loops

_Added in Version 0.3.0_

Removes the loops which each selected edge is part of.

[[Images/RemoveLoops.png]]

### Build Corners

_Added in Version 0.7.0_

Builds a corner out of quads based on the selected edges. The selected edges must separate a pentagon and triangle.

[[Images/BuildCorners.png]]

### Build Ends

_Added in Version 0.7.0_

Builds en ending out of quads based on selected edges. The selected edges must connect to the end of two parallel loops.

[[Images/BuildEnds.png]]

### Flip Edge

_Added in Version 0.3.0_

Activates a tool for flipping the internal triangulation in Quads. This differs from Sandbox Tools in that it keeps Quads intact and also preserve the UV mapping.

### Flip Diagonals

_Added in Version 0.5.0_

Flips the internal triangulation of the selected Quads.

### Triangulate Selected QuadFaces

Ensures that all the selected quads are triangulated. Any native quads with soft bordering edges will result in edges that are not soft and instead hidden.

[[Images/Triangulate.png|Triangulate]]

### Remove Triangulation

_Added in Version 0.2.0_

Converts the selected planar quads into native quads with no triangulation.

### Make Planar

_Added in Version 0.2.0_

Projects all the selected faces to a best fit plane based on the selected faces. Ensures connected quads are not broken.

### Convert Connected Mesh to QuadFaces

_Added in Version 0.2.0_

Attempts to automatically convert the mesh into a set of quads. Select a native quad or two triangles making up a quad as the origin. _This operation may be slow!_

[[Images/ConvertToQuads.png|Convert To Quads]]

### Convert Wireframe to Quads

_Added in Version 0.7.0_

From a wireframe network where the edges form quadratic nodes a mesh of quads are generated.

The edges between each junction can consist of multiple edges. After activating the tool one can specify the angle tolerance for when a set of edges are treated as one segment.

[[Images/WireframeToQuads.png|Wireframe to Quads]]

### Convert Blender Quads to QuadFace Quads

_Added in Version 0.2.0_

Blender quads imported into SketchUp needs to be converted in order to be workable with QuadFace Tools.

### Convert Sandbox Quads to QuadFace Quads

_Added in Version 0.4.0_

In version 0.4.0 the definition of a QuadFace changed. In order to use meshes from older QuadFace versions, as well as meshes generated by Sandbox Tools, you have to convert the mesh via this utility first.

### UV Mapping Tool

_Added in Version 0.4.0_

[[http:_www.youtube.com/watch?v=HdX517AryWs|YouTube Video]]

### UV Copy & Paste

_Added in Version 0.4.0_

[[http:_www.youtube.com/watch?v=qQHsabwvErg|YouTube Video]]

### UV Unwrap

_Added in Version 0.4.0_

[[http:_www.youtube.com/watch?v=hnW_yjkM_SY|YouTube Video]]
