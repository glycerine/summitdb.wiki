RAFTSTATE
=========

Returns the state of the server.

## Return value
Bulk string reply: 
- "Leader"
- "Candidate"
- "Follower"

## Examples
```
redis> RAFTSTATE
"Leader"
```
## Related Commands
[RAFTADDPEER](RAFTADDPEER),
[RAFTREMOVEPEER](RAFTREMOVEPEER),
[RAFTLEADER](RAFTLEADER),
[RAFTSNAPSHOT](RAFTSNAPSHOT),
[RAFTSTATE](RAFTSTATE),
[RAFTSTATS](RAFTSTATS)