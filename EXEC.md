### [SummitDB README](https://github.com/tidwall/summitdb)

EXEC
====
Executes all previously queued commands in a transaction and restores the connection state to normal.

## Return value
Array reply: each element being the reply to each of the commands in the atomic transaction.

## Related Commands
[MULTI](MULTI),
[EXEC](EXEC),
[DISCARD](DISCARD)
