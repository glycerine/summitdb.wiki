APPEND key value
================

If key already exists and is a string, this command appends the value at the end of the string. If key does not exist it is created and set as an empty string, so [APPEND](APPEND) will be similar to [SET](SET) in this special case.

## Return value
Integer reply: the length of the string after the append operation.

## Examples
```
redis> EXISTS mykey
(integer) 0
redis> APPEND mykey "Hello"
(integer) 5
redis> APPEND mykey " World"
(integer) 11
redis> GET mykey
"Hello World"
```

## Related Commands
[APPEND](APPEND), 
[BITCOUNT](BITCOUNT), 
[BITOP](BITOP), 
[BITPOS](BITPOS), 
[DECR](DECR), 
[DECRBY](DECRBY), 
[GET](GET), 
[GETBIT](GETBIT), 
[GETRANGE](GETRANGE), 
[GETSET](GETSET), 
[INCR](INCR), 
[INCRBY](INCRBY), 
[INCRBYFLOAT](INCRBYFLOAT), 
[MGET](MGET), 
[MSET](MSET), 
[MSETNX](MSETNX), 
[PSETEX](PSETEX), 
[SET](SET), 
[SETBIT](SETBIT), 
[SETEX](SETEX), 
[SETNX](SETNX), 
[SETRANGE](SETRANGE), 
[STRLEN](STRLEN)