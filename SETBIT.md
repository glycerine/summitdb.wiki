SETBIT key offset value
=======================
Sets or clears the bit at offset in the string value stored at key.

The bit is either set or cleared depending on value, which can be either 0 or 1. When key does not exist, a new string value is created. The string is grown to make sure it can hold a bit at offset. When the string at key is grown, added bits are set to 0.

## Return value
Integer reply: the original bit value stored at offset.

## Examples
*It's recommended to use the [redis-cli](http://redis.io/topics/rediscli) to test these examples.*

```
> SETBIT mykey 7 1
(integer) 0
> SETBIT mykey 7 0
(integer) 1
> GET mykey
"\u0000"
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