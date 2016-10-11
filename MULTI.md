### [SummitDB README](https://github.com/tidwall/summitdb)

MULTI
=====
Marks the start of a transaction block. Subsequent commands will be queued for atomic execution using [EXEC](EXEC).

## Return value
Simple string reply: always OK.

## Related Commands
[MULTI](MULTI),
[EXEC](EXEC),
[DISCARD](DISCARD)
