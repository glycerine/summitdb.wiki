EXPIREAT key timestamp
======================

[EXPIREAT](EXPIREAT) has the same effect and semantic as [EXPIRE](EXPIRE), but instead of specifying the number of seconds representing the TTL (time to live), it takes an absolute [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time) (seconds since January 1, 1970).

Please for the specific semantics of the command refer to the documentation of [EXPIRE](EXPIRE).

## Return value
Integer reply, specifically:
- 1 if the timeout was set.
- 0 if key does not exist or the timeout could not be set (see: [EXPIRE](EXPIRE)).

## Examples
```
redis> SET mykey "Hello"
OK
redis> EXISTS mykey
(integer) 1
redis> EXPIREAT mykey 1293840000
(integer) 1
redis> EXISTS mykey
(integer) 0
```