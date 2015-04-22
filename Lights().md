Helper method that allows access to Light-related functions.

**Usage:**<br>
`Lights($light)`

**Parameters:**<br>
int `$light`: ID number of light you wish to control.

**Returns:**<br>
Instance of object ready for method chaining.

**Throws:**<br>
`HueException` upon a non-numeric ID being passed.

**Information:**<br>
This method needs to be chained and called before any other light-related methods. It sets the light ID so you don't have to set it on every other method that you might be subsequently chaining. An exception will be thrown if you don't pass a valid looking ID number to the function but whether your ID number actually refers to an valid light on your system won't be tested until an actual method that does something to your lights is called.

**Example usage:**<br>
Example chaining in order to turn light with ID number 1 on:<br>
`$response=$obj->Lights(1)->LightOn();`