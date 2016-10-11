GETSET key value
================
Atomically sets key to value and returns the old value stored at key. 

## Design pattern
[GETSET](GETSET) can be used together with [INCR](INCR) for counting with atomic reset. For example: a process may call [INCR](INCR) against the key mycounter every time some event occurs, but from time to time we need to get the value of the counter and reset it to zero atomically. This can be done using `GETSET mycounter "0"`:

## Examples
*It's recommended to use the [redis-cli](http://redis.io/topics/rediscli) to test these examples.*

```
> INCR mycounter
(integer) 1
> GETSET mycounter "0"
"1"
> GET mycounter
"0"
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