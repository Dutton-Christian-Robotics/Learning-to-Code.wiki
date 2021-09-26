Use an if block to respond to the gamepad and call the appropriate drive functions.

## Things to Note
* Using an if block this way means that only one motion can happen at once, at those at the top of the chain have precedence
* There needs to be a "if nothing is happening, stop" default action