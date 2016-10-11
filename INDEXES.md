INDEXES pattern [DETAILS]
=========================
Returns all indexes matching pattern. Unless the DETAILS options is specified only the index names are returned.

## Return value
Array reply: list of indexes matching pattern. 

## Examples
*It's recommended to use the [redis-cli](http://redis.io/topics/rediscli) to test these examples.*

```
> SETINDEX name user:*:name TEXT
OK
> SETINDEX age user:*:age INT
OK
> INDEXES *
1) "age"
2) "name"
> INDEXES * DETAILS
1) "age"
2) "user:*:age"
3) 1) 1) "int"
4) "name"
5) "user:*:name"
6) 1) 1) "text"
```

## Related commands
[DELINDEX](DELINDEX),
[INDEXES](INDEXES),
[ITER](ITER),
[RECT](RECT),
[SETINDEX](SETINDEX)
