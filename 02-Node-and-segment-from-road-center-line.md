Create nodes (or junctions) and segments from road center lines.  

The input Road center line map layer can be an AutoCAD DXF with road lines of different road widths placed in different layers with names indicating the road widths, for example, 20, 30, 40 et cetera.  For a QGIS map layer, the input road width field should be a string type.

The input road center lines are broken up to create output road segments and road nodes. Nodes are created around the segment endpoints.

The output lines (Segment) and points (Node) do not have z values.    



***

Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Road center line | INPUT  | [vector:line]  | Road center lines.  This can be an AutoCAD dxf file or a QGIS map layer. 
INPUT2: Road width field  | INPUT2  | [string] | For an AutoCAD map layer, the input field is recommended to be Layer. 


Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Node | OUTPUT | [vector:point] | Road nodes or junctions from intersecting road center lines and endpoints.
Segment | OUTPUT2 | [vector:line] | Road segments between nodes.

