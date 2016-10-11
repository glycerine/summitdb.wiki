### [SummitDB README](https://github.com/tidwall/summitdb)

RAFTADDPEER
===========

Adds a peer to the server cluster. 

## Return value
Simple string reply: OK if RAFTADDPEER execute successfully.

## Examples


```
> RAFTADDPEER 127.0.0.1:7482
OK
```

## Related Commands
[RAFTADDPEER](RAFTADDPEER),
[RAFTREMOVEPEER](RAFTREMOVEPEER),
[RAFTLEADER](RAFTLEADER),
[RAFTSNAPSHOT](RAFTSNAPSHOT),
[RAFTSTATE](RAFTSTATE),
[RAFTSTATS](RAFTSTATS)