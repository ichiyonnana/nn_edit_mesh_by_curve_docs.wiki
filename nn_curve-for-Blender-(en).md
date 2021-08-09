[日本語](https://github.com/ichiyonnana/nn_curve_b/wiki/nn_curve-for-Blender-(ja))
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
Install the add-on zip from Blender as usual.
After installation, each function is executed from the menu displayed by `object.nntools_curve_menu()` .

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
![nn_curve_b](https://user-images.githubusercontent.com/159296/128659611-6a4253c2-d143-40a8-95bb-3f0900e635b9.png)

The menu display is `object.nntools_curve_menu ()`. Please register the hotkey and use it.

### Make curve
![fig_make](https://user-images.githubusercontent.com/159296/128698398-ba112edb-5658-48b0-8d9d-c699cccc4d56.png)

Select the edge for which you want to create a curve and execute it.

A curve is created from the selected edge column.

If there are multiple consecutive edge columns, create multiple curves with one connection.

### Rebuild curve
![fig_rebuild](https://user-images.githubusercontent.com/159296/128698409-0a8b3f69-cd8a-456a-af8e-bf56f1cb072b.png)

Rebuilds the selected curve with the specified number of control points.

After deciding the number of control points, adjust the length of the handle with the parameter so that it is close to the original shape.

### Fit to curve (keep ratio)
![fig_fit](https://user-images.githubusercontent.com/159296/128698419-326e138e-ac79-486b-b3bf-dac56731643a.png)

Match the shape of the edge with the shape of the curve.
Maintains the ratio of lengths between the original edges.

### Fit to curve (even space)
Match the shape of the edge with the shape of the curve.
Equalize all edge lengths.

### Delete curves
![fig_delete](https://user-images.githubusercontent.com/159296/128698423-da3f42a2-92fd-4a47-b3d9-0af4c9d92cca.png)

Select the object from which the curve is generated, and execute.
Only the curves created from that object will be deleted.

### Add bevel
![fig_bevel](https://user-images.githubusercontent.com/159296/128698426-047d51ab-ab3d-41c6-98bd-2beb8fddd002.png)

Execute with the curve selected.
Adds a bevel to the selected curve. it doesn't have to be a curve created with this tool.
The bevel uses standard Blender functionality in the geometry group within the object data properties of the curve object.

### Share bevel
![fig_share](https://user-images.githubusercontent.com/159296/128698433-20c83157-d61f-421c-8e78-8f24e9ecd664.png)

Share the bevel of the selected object with the bevel of the active object.
The same data is shared by the link.

## Limitations
- If the selected edge is looped, the curve will not be created even if you press [Make curve].
- Repeatedly executing [Fit to curve (keep ratio)] will gradually change the ratio. This is because curves usually do not match the ratio of strings to the ratio of arcs.

## Others
- If you have any questions or bug reports, please report them from the purchase site such as Blender Market.
