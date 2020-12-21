Create platform polygons extended to road center lines (platformx) and calculate platform elevation based on a slightly lower value than the mean z value of the Digital elevation model cells

The Platform line input map layer can be an AutoCAD DXF file. 

The meanz field in the output map layer is the mean z value of DEM cells covered by the polygon.  



***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Road node | INPUT  | [vector:point]  | Road nodes  
INPUT2: Road segment  | INPUT2  | [vector:line] | Road segments
INPUT3: Platform line  | INPUT3  | [vector:line] | Platform lines
INPUT4: Digital elevation model  | INPUT4  | [raster] | Digital elevation model


Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Platformx | OUTPUT | [vector:polygon] | Platform polygon extended to road center line
