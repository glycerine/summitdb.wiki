EXPIREAT key timestamp
======================

[EXPIREAT](EXPIREAT) has the same effect and semantic as [EXPIRE](EXPIRE), but instead of specifying the number of seconds representing the TTL (time to live), it takes an absolute [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time) (seconds since January 1, 1970).

Please for the specific semantics of the command refer to the documentation of [EXPIRE](EXPIRE).

## Return value
Integer reply, specifically:
- 1 if the timeout was set.
- 0 if key does not exist or the timeout could not be set (see: [EXPIRE](EXPIRE)).

## Examples
*It's recommended to use the [redis-cli](http://redis.io/topics/rediscli) to test these examples.*

```
> SET mykey "Hello"
OK
> EXISTS mykey
(integer) 1
> EXPIREAT mykey 1293840000
(integer) 1
> EXISTS mykey
(integer) 0
```

## Related Commands
[APPEND](APPEND), 
[BITCOUNT](BITCOUNT), 
[BITOP](BITOP), 
[BITPOS](BITPOS), 
[DBSIZE](DBSIZE),
[DECR](DECR), 
[DECRBY](DECRBY), 
[DEL](DEL),
[EXISTS](EXISTS),
[EXPIRE](EXPIRE),
[EXPIREAT](EXPIREAT),
[FLUSHDB](FLUSHDB),
[GET](GET), 
[GETBIT](GETBIT), 
[GETRANGE](GETRANGE), 
[GETSET](GETSET), 
[INCR](INCR), 
[INCRBY](INCRBY), 
[INCRBYFLOAT](INCRBYFLOAT), 
[KEYS](KEYS),
[MGET](MGET), 
[MSET](MSET), 
[MSETNX](MSETNX), 
[PDEL](PDEL),
[PERSIST](PERSIST),
[PEXPIRE](PEXPIRE),
[PEXPIREAT](PEXPIREAT),
[PTTL](PTTL),
[RENAME](RENAME),
[RENAMENX](RENAMENX),
[SET](SET), 
[SETBIT](SETBIT), 
[SETRANGE](SETRANGE), 
[STRLEN](STRLEN),
[TTL](TTL)