Describes light metadata and settings.<br>
Requires chaining to a previous call to [[Lights()]].

**Usage:**<br>
`Describe()`

**Parameters:**<br>
None

**Returns:**<br>
Instance of object ready for method chaining.<br>
If this method is the last in the chain, a JSON-encoded array containing the light ID and new status
will be available to any calling function that forces PHP to call `__toString()`, e.g. `echo` or `json_decode`.

**Throws:**<br>
`HueException` if an error was received from the base station.

**Information:**<br>
This method gets metadata on the light and then returns an instance of itself. To get the actual output of the function, assuming this method is the last in the chain, use PHP to `json_decode` the call to the object.

**Example usage:**<br>
Example chaining in order to describe light with ID number 1 on:<br>
`$response=$obj->Lights(1)->Describe();`

If you need to access the response:
`print_r(json_decode($response), true);`

**Example response:**<br>
`{"state":{"on":false,"bri":253,"hue":11917,"sat":51,"effect":"none","xy":[0.4592,0.4103],"alert":"none","colormode":"hs","reachable":true},"type":"Color light","name":"LivingColors 1","modelid":"LLC010","manufacturername":"Philips","uniqueid":"AA:17:88:01:00:c2:27:85-0b","swversion":"66009461","pointsymbol":{"1":"none","2":"none","3":"none","4":"none","5":"none","6":"none","7":"none","8":"none"}}`