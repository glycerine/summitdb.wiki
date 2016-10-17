### [SummitDB README](https://github.com/tidwall/summitdb)

BACKUP
======

Retrieve a backup of the database.

## Return value
Bulk string reply: The connection will be closed immediately following a successful transfer.

```
> BACKUP
BULK REPLY OF DATA
```

Or using an HTTP connection like such:

```
curl localhost:7481/backup -o backup.db
```

The backup file format is a series of commands which are stored as [RESP Arrays](http://redis.io/topics/protocol#resp-arrays).
The command:
```
SET mykey 123
```
Is stored on disk as:
```go
"*3\r\n$3\r\nSET\r\n$5\r\nmykey\r\n$3\r\n123\r\n"
```


To restore a system from a backup, issue each command to the leader. For example, using the `nc` command you could execute:
```sh
$ cat backup.db | nc localhost 7481
```

