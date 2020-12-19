Adjust platform elevation minimally to enable access from at least one surrounding road

The elevation difference between the access point and the platform is based on the input values for the internal ramp.



***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Platform to adjust | INPUT  | [vector:polygon]  | The inaccessible platforms
INPUT2: Platformx | INPUT  | [vector:polygon]  | Platform polygons extended to road center line  
INPUT3: Segmentz  | INPUT2  | [vector:line] | Road segments (center lines) with z values
INPUT4: Nodez  | INPUT3  | [vector:point] | Road nodes with z values
Ratio of perimeter to access ramp length  | RATIO  | [number] | A number for calculating the access ramp length relative to the perimeter length of the platform polygon
Gradient of internal access ramp 1 in  | GRAD  | [number] | Gradient of the internal access ramp
Output auto naming | AUTONAME | [boolean] | When ticked, output files will be named with a suffix from the input files
Turn off other layers | VISOFF | [boolean] | Tick to turn off display of other layers

Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Platform_adjusted | OUTPUT | [vector:polygon] | Platforms with elevations adjusted
Access_adjusted | OUTPUT | [vector:point] | Access points for the adjusted platforms
