MSET key value [key value ...]
==============================

Sets the given keys to their respective values. [MSET](MSET) replaces existing values with new values, just as regular [SET](SET). See [MSETNX](MSETNX) if you don't want to overwrite existing values.

[MSET](MSET) is atomic, so all given keys are set at once. It is not possible for clients to see that some of the keys were updated while others are unchanged.

## Return value
Simple string reply

## Examples
```
redis> MSET key1 "Hello" key2 "World"
OK
redis> GET key1
"Hello"
redis> GET key2
"World"
```