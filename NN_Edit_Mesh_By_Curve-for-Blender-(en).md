[日本語](https://github.com/ichiyonnana/NN_Edit_Mesh_By_Curve_Docs/wiki/NN_Edit_Mesh_By_Curve-for-Blender-(ja))
## What is NN Edit Mesh By Curve ?

This add-on is a tool for editing a part of the mesh neatly and accurately using curves.

You can align the vertices of polygons on the ideal shape created by the curve.

Also, the curve for that can be easily created as a Bezier curve from the edge to be edited.

Even if the selected edge is divided into multiple parts, it will automatically create multiple curves for each connection.

You can reconstruct a curve with a large number of points with a specified number of points.

You can set the bevel for multiple curves at once. In addition, you can easily share the bevel shape with multiple curves.


## Overview
It is an add-on that has the following functions:
- Create a curve from the selected edge.
- Match the edges to the deformed curve.
- Reconstruct the curve with the specified number of spans.
- Set bevels on multiple curves at once.


## Installation
1. Install the add-on zip from Blender as usual.
1. After installation, the functionality will be added to the NN Edit Mesh By Curve category in the NNTools tab of the sidebar.

![fig_sidebar_en](https://user-images.githubusercontent.com/159296/129099022-8ec10b38-9737-4d67-b179-9a1b17727006.png)

## Basic usage
### Polygon deformation by curve
1. Select multiple consecutive edges of a mesh object
1. Press [Make curve] to create a curve
1. Transform the curve
1. Press [Fit to curve (keep ratio)] or [Fit to curve (even space)]
1. The edges are deformed to fit the curve

### Add bevel to curves
1. Select a curve (it doesn't have to be a curve created with this tool)
1. Click [Add bevel].
1. A bevel object is set on the curve.
1. Change the width, height and the resolution in each direction from the operator properties.

## UI description
### Make curve
![fig_make](https://user-images.githubusercontent.com/159296/129099040-f8ea98e4-3037-483d-8798-f240d0c84bbe.png)

Select the edge for which you want to create a curve and execute it.

A curve is created from the selected edge column.

If there are multiple consecutive edge columns, create multiple curves with one connection.

### Rebuild curve
![fig_rebuild](https://user-images.githubusercontent.com/159296/129099057-ae62ed1e-6d0e-4179-9d27-7482f6f2d86c.png)

Rebuilds the selected curve with the specified number of control points.

After deciding the number of control points, adjust the length of the handle with the parameter so that it is close to the original shape.

### Fit to curve (keep ratio)
![fig_fit](https://user-images.githubusercontent.com/159296/129099063-40aaff75-747d-46be-89f0-0344fb18301b.png)

Match the shape of the edge with the shape of the curve.
Maintains the ratio of lengths between the original edges.

### Fit to curve (even space)
Match the shape of the edge with the shape of the curve.
Equalize all edge lengths.

### Delete curves
![fig_delete](https://user-images.githubusercontent.com/159296/129099070-89a66933-7cf6-4a5e-b914-a2522cb1fc6c.png)

Select the object from which the curve is generated, and execute.
Only the curves created from that object will be deleted.

### Add bevel
![fig_bevel](https://user-images.githubusercontent.com/159296/129099073-a7b52958-8263-4e20-b9f2-d5387431e634.png)

Execute with the curve selected.
Adds a bevel to the selected curve. it doesn't have to be a curve created with this tool.
The bevel uses standard Blender functionality in the geometry group within the object data properties of the curve object.

### Share bevel
![fig_share](https://user-images.githubusercontent.com/159296/129099086-03638c89-c69b-4bee-bc2e-8d2c20a82369.png)

Share the bevel of the selected object with the bevel of the active object.
The same data is shared by the link.

### Poupu Menu
![fig_pupupmenu](https://user-images.githubusercontent.com/159296/129099681-e96dd5a4-b7f1-4f48-9f62-9c1ac49df948.png)

Displays a pop-up menu with the same content as the sidebar.
If you want to use it from the pop-up menu instead of from the sidebar, right-click this button and register it as a hotkey.

## Limitations
- If the selected edge is looped, the curve will not be created even if you press [Make curve].
- Repeatedly executing [Fit to curve (keep ratio)] will gradually change the ratio. This is because curves usually do not match the ratio of strings to the ratio of arcs.

## Others
- If you have any questions or bug reports, please report them from the purchase site such as Blender Market.
