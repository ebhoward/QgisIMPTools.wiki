Create platform access points

The access point elevation is firstly based on the platform elevation.  

If the platform elevation is higher or lower than the access road segment, the algorithm creates an access point at the elevation where the platform can be accessed via an internal ramp with gradient and length calculated based on the input values.

If the elevation differences are too large, an Inaccessible map layer is created showing platforms that cannot be accessed from adjoining roads.



***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Platformx | INPUT  | [vector:polygon]  | Platform polygons extended to road center line  
INPUT2: Segmentz  | INPUT2  | [vector:line] | Road segments (center lines) with z values
INPUT3: Nodez  | INPUT3  | [vector:point] | Road nodes with z values
Ratio of perimeter to access ramp length  | RATIO  | [number] | A number for calculating the access ramp length relative to the perimeter length of the platform polygon
Gradient of internal access ramp 1 in  | GRAD  | [number] | Gradient of the internal access ramp
Turn off other layers | VISOFF | [boolean] | Tick to turn off display of other layers

Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Access | OUTPUT | [vector:point] | Access points for platforms
