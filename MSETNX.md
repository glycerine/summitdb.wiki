MSETNX key value [key value ...]
================================
Sets the given keys to their respective values. [MSETNX](MSETNX) will not perform any operation at all even if just a single key already exists.

Because of this semantic [MSETNX](MSETNX) can be used in order to set different keys representing different fields of an unique logic object in a way that ensures that either all the fields or none at all are set.

[MSETNX](MSETNX) is atomic, so all given keys are set at once. It is not possible for clients to see that some of the keys were updated while others are unchanged.

## Return value
Integer reply, specifically:
- 1 if the all the keys were set.
- 0 if no key was set (at least one key already existed).

## Examples
*It's recommended to use the [redis-cli](http://redis.io/topics/rediscli) to test these examples.*

```
> MSETNX key1 "Hello" key2 "there"
(integer) 1
> MSETNX key2 "there" key3 "world"
(integer) 0
> MGET key1 key2 key3
1) "Hello"
2) "there"
3) (nil)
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