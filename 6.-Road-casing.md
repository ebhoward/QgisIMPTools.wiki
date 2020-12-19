Create road casings from road segment center lines

There should not be any vertex within 50 meters of road nodes, otherwise the casings may not be created correctly. 

Incorrect casing lines can be further edited by the user with QGIS tools.




***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Road segment | INPUT  | [vector:line]  | Road segments  
INPUT2: Road node  | INPUT2  | [vector:point] | Road nodes
Chamfer distance  | DISTANCE  | [number] | Distance from casing line intersections for creating chamfers



Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Casing | OUTPUT | [vector:line] | Road casings
