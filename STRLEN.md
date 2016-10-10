STRLEN key
==========
Returns the length of the string value stored at key.

## Return value
Integer reply: the length of the string at key, or 0 when key does not exist.

## Examples
```
redis> SET mykey "Hello world"
OK
redis> STRLEN mykey
(integer) 11
redis> STRLEN nonexisting
(integer) 0
```