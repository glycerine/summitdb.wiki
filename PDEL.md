PDEL pattern
============

Removes all keys that match the specified pattern. 

## Return value
Integer reply: The number of keys that were removed.

## Examples
```
redis> SET key1 "Hello"
OK
redis> SET key2 "World"
OK
redis> PDEL key*
(integer) 2
```