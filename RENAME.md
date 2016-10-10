RENAME key newkey
=================

Renames key to newkey. It returns an error when key does not exist. If newkey already exists it is overwritten, when this happens [RENAME](RENAME) executes an implicit [DEL](DEL) operation.

## Return value
Simple string reply

## Examples
```
redis> SET mykey "Hello"
OK
redis> RENAME mykey myotherkey
OK
redis> GET myotherkey
"Hello"
```
