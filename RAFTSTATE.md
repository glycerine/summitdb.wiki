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