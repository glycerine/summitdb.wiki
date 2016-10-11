DELINDEX index
=============

Removes the specified index. 

## Return value
Integer reply:
- 0 index not found
- 1 index removed

## Examples
*It's recommended to use the [redis-cli](http://redis.io/topics/rediscli) to test these examples.*

```
> SETINDEX idx1 * TEXT
OK
> DELINDEX idx1
(integer) 1
```

## Related commands
[DELINDEX](DELINDEX),
[INDEXES](INDEXES),
[ITER](ITER),
[RECT](RECT),
[SETINDEX](SETINDEX)

