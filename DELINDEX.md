DELINDEX index
=============

Removes the specified index. 

## Return value
Integer reply:
- 0 index not found
- 1 index removed

## Examples
```
redis> SETINDEX idx1 * TEXT
OK
redis> DELINDEX idx1
(integer) 1
```

## Related commands
[DELINDEX](DELINDEX),
[INDEXES](INDEXES),
[ITER](ITER),
[RECT](RECT),
[SETINDEX](SETINDEX)

