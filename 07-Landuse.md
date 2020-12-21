Create landuse polygons

Road polygons are automatically identified and a road landuse code is inserted into the field luc.

The Landuse line and Site boundary line input map layers can be AutoCAD DXF files. 

After running this algorithm, the user can edit and insert other landuse codes with QGIS tools.

If the landuse polygons do not form correctly, snap and trim the intersecting lines from the Road casing, Landuse line and Site boundary line map layers.



***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Road casing | INPUT  | [vector:line]  | Road casings  
INPUT2: Landuse line  | INPUT2  | [vector:line] | Landuse lines
INPUT3: Site boundary line | INPUT3  | [vector:line]  | Site boundary lines
INPUT4: Road node  | INPUT4  | [vector:point] | Road nodes
INPUT5: Road segment  | INPUT5  | [vector:line] | Road segments



Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Landuse | OUTPUT | [vector:polygon] | Landuse polygons
