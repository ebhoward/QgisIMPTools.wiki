Auto adjust road gradient to satisfy input gradient limit and auto adjust platform elevation to enable access


All road segment gradients are automatically adjusted to be not steeper than the input value.  Z values of segment endpoints and intermediate vertices are adjusted in the output layer. Z values of nodes around adjusted segments are also adjusted in the output layer. 


The input Segmentz and Nodez map layer must have z values and the Segmentz map layer must have a grad field.


The algorithm works by adjusting the steepest segment down to the input steepness value. Connected segments are then adjusted. Following that, the algorithm adjusts the next steepest unconnected segment. If there are still steep segments after the algorithm have passed through all segments, the process is repeated. A maximum of three iterations has been coded in the algorithm.


Platform elevations are automatically adjusted where necessary to enable access from at least one surrounding road. 


The maximum elevation difference between the access point and the platform is based on the input values for the internal ramp.



***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Segmentz  | INPUT  | [vector:line] | Road segments (center lines) with z values
INPUT2: Nodez  | INPUT2  | [vector:point] | Road nodes with z values
INPUT3: Platformx | INPUT3  | [vector:polygon]  | Platform polygons extended to road center line  
Road segments not steeper than 1: | GRADLIM | [number] | Segments steeper than the input value will be adjusted
Ratio of perimeter to access ramp length  | RATIO  | [number] | A number for calculating the access ramp length relative to the perimeter length of the platform polygon
Gradient of internal access ramp 1 in  | GRAD  | [number] | Gradient of the internal access ramp


Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Segment_adjusted | OUTPUT | [vector:line] | Road segments with gradients and z values adjusted
Node_adjusted| OUTPUT2 | [vector:point] | Road nodes with z values adjusted
Platform_adjusted | OUTPUT | [vector:polygon] | Platforms with elevations adjusted
Access | OUTPUT | [vector:point] | Access points for the platforms
