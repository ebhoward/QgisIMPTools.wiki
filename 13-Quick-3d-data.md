Create road, platform and slope polygons with z data for quick 3D visualization 

The Digital elevation model will be clipped to the surrounding area.

The input road node and segment layers must have z values.

Special notes:
- For cul-de-sacs, nodes must be moved away from casing line, inside road polygon


***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Road casing  | INPUT  | [vector:line] | Road casings
INPUT2: Platform line  | INPUT2 | [vector:line] | Platform lines
INPUT3: Road node | INPUT3  | [vector:point] | Road nodes
INPUT4: Road segment | INPUT4  | [vector:line] | Road segments
INPUT5: Layer with platform elevation | INPUT5  | [vector:polygon] | Platformx
INPUT6: Digital elevation model | INPUT6  | [raster] | Digital elevation model
Slope factor 1: | SLOPEFACTOR | [number] | Gradient of the slope from road casing to platform boundary


Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Road | OUTPUT | [vector:polygon] | Road polygon with z values
Platform| OUTPUT2 | [vector:polygon] | Platform polygon with z values
Slope | OUTPUT3 | [vector:polygon] | Slope polygon with z values
