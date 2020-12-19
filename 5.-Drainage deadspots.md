Identify drainage deadspot at road node

Connected road segments have other endpoints that are higher.  

Road segment endpoints must have z values. If not, output will be incorrect.



***


Parameters

Label | Name | Type | Description
--- | --- | --- | ---
INPUT: Road node | INPUT  | [vector:point]  | Road nodes  
INPUT2: Road segment  | INPUT2  | [vector:line] | Road segments



Outputs
Label | Name | Type| Description
--- | --- | --- | ---
Deadspot | OUTPUT | [vector:point] | Drainage deadspots
