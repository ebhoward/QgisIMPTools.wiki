Adjust road segment gradients and junction node elevations

Adjust all road segment gradients to be not steeper than the input value.  Z values of segment endpoints and intermediate vertices are adjusted in the output layer. Z values of nodes around adjusted segments are also adjusted in the output layer.  

The input Segmentz map layer must have a grad field.

The algorithm works by adjusting the steepest segment down to the input steepness value.  Connected segments are then adjusted.  Following that, the algorithm adjusts the next steepest unconnected segment.  

If there are still steep segments after the algorithm have passed through all segments, the process is repeated. A maximum of three iterations has been coded in the algorithm.


***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Segmentz | INPUT  | [vector:line]  | Road segments with z values
INPUT2: Nodez  | INPUT2  | [vector:point] | Road nodes with z values
Not steeper than 1: | GRADLIM | [number] | Segments steeper than the input value will adjusted
Output auto naming  | AUTONAME  | [boolean] | When ticked, output files will be named with a suffix indicating the input maximum steepness value
Turn off other layers | VISOFF | [boolean] | Tick to turn off display of other layers



Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Segment_adjusted | OUTPUT | [vector:line] | Road segments with gradients and z values adjusted
Node_adjusted| OUTPUT2 | [vector:point] | Road nodes with z values adjusted
