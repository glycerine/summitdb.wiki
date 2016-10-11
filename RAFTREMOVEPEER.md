RAFTREMOVEPEER
===========

Removes a peer to the server cluster. 

## Return value
Simple string reply: OK if RAFTREMOVEPEER execute successfully.

## Examples
*It's recommended to use the [redis-cli](http://redis.io/topics/rediscli) to test these examples.*

```
> RAFTREMOVEPEER 127.0.0.1:7482
OK
```
## Related Commands
[RAFTADDPEER](RAFTADDPEER),
[RAFTREMOVEPEER](RAFTREMOVEPEER),
[RAFTLEADER](RAFTLEADER),
[RAFTSNAPSHOT](RAFTSNAPSHOT),
[RAFTSTATE](RAFTSTATE),
[RAFTSTATS](RAFTSTATS)