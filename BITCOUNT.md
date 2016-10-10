BITCOUNT key [start end]
========================

Count the number of set bits (population counting) in a string.
By default all the bytes contained in the string are examined. It is possible to specify the counting operation only in an interval passing the additional arguments start and end.
Like for the GETRANGE command start and end can contain negative values in order to index bytes starting from the end of the string, where -1 is the last byte, -2 is the penultimate, and so forth.
Non-existent keys are treated as empty strings, so the command will return zero.
## Return value
Integer reply
The number of bits set to 1.
## Examples
```
redis> SET mykey "foobar"
OK
redis> BITCOUNT mykey
(integer) 26
redis> BITCOUNT mykey 0 0
(integer) 4
redis> BITCOUNT mykey 1 1
(integer) 6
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
[STRLEN](STRLEN), 