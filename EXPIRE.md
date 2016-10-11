EXPIRE key seconds
==================

Set a timeout on key. After the timeout has expired, the key will automatically be deleted. A key with an associated timeout is often said to be volatile in Redis terminology.

The timeout will only be cleared by commands that delete or overwrite the contents of the key, including [DEL](DEL), [SET](SET), [GETSET](GETSET) and all the *STORE commands. This means that all the operations that conceptually alter the value stored at the key without replacing it with a new one will leave the timeout untouched. For instance, incrementing the value of a key with [INCR](INCR) will leave the timeout untouched.

The timeout can also be cleared, turning the key back into a persistent key, using the [PERSIST](PERSISTS) command.

If a key is renamed with [RENAME](RENAME), the associated time to live is transferred to the new key name.

If a key is overwritten by [RENAME](RENAME), like in the case of an existing key Key_A that is overwritten by a call like `RENAME Key_B Key_A`, it does not matter if the original Key_A had a timeout associated or not, the new key Key_A will inherit all the characteristics of Key_B.

## Refreshing expires
It is possible to call [EXPIRE](EXPIRE) using as argument a key that already has an existing expire set. In this case the time to live of a key is updated to the new value. There are many useful applications for this, an example is documented in the Navigation session pattern section below.

## Return value
Integer reply, specifically:
- 1 if the timeout was set.
- 0 if key does not exist or the timeout could not be set.

## Examples
*It's recommended to use the [redis-cli](http://redis.io/topics/rediscli) to test these examples.*

```
> SET mykey "Hello"
OK
> EXPIRE mykey 10
(integer) 1
> TTL mykey
(integer) 10
> SET mykey "Hello World"
OK
> TTL mykey
(integer) -1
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