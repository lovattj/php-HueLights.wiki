Switches a light off.<br>
Requires chaining to a previous call to [[Lights()]].

**Usage:**<br>
`LightOff()`

**Parameters:**<br>
None

**Returns:**<br>
Instance of object ready for method chaining.<br>
If this method is the last in the chain, a JSON-encoded array containing containing the light ID and new status
will be available to any calling function that forces PHP to call `__toString()`, e.g. `echo` or `json_decode`.

**Throws:**<br>
`HueException` if an error was received from the base station.

**Information:**<br>
This method switches the light off and then returns an instance of itself. To get the actual output of the function, assuming this method is the last in the chain, use PHP to `json_decode` the call to the object.

**Example usage:**<br>
Example chaining in order to turn light with ID number 1 off:<br>
`$response=$obj->Lights(1)->LightOff();`

If you need to access the response:
`print_r(json_decode($response), true);`

**Example response:**<br>
`{"light":"1","status":"off"}`