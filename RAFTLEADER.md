RAFTLEADER
===========

Returns the leader of the cluster. 

## Return value
Bulk string reply: the leader, or nil when a leader is not known.

## Examples
```
redis> RAFTLEADER
127.0.0.1:7481
```
## Raft
[RAFTADDPEER](RAFTADDPEER),
[RAFTREMOVEPEER](RAFTREMOVEPEER),
[RAFTLEADER](RAFTLEADER),
[RAFTSNAPSHOT](RAFTSNAPSHOT),
[RAFTSTATE](RAFTSTATE),
[RAFTSTATS](RAFTSTATS)