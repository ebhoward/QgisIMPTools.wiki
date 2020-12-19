Calculate road segment gradients.

Z values from the Digital Elevation Model are inserted into the output road segment endpoints and nodes.  

Z values for intermediate vertices in each segments are interpolated from the endpoints by distance along the segment. 

The input Segment map layer must have lid and wid fields.

The output are styled using qml (QGIS layer style files) from the qsettings folder.


***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Segment | INPUT  | [vector:line]  | Road segments  
INPUT2: Node  | INPUT2  | [vector:point] | Road nodes
INPUT3: Digital Elevation Model  | INPUT3  | [raster] | Digital Elevation Model
Highlight segments steeper than 1: | GRADLIM | [number] | Segments steeper than the input value will be highlighted in the output
Turn off other layers | VISOFF | [boolean] | Tick to turn off display of other layers



Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Segmentz | OUTPUT | [vector:line] | Road segments with z values in the vertices.
Nodez| OUTPUT2 | [vector:point] | Road nodes with z values.