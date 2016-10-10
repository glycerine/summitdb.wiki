<p align="center">
<img 
    src="https://github.com/tidwall/summitdb/blob/master/resources/logo.png" 
    width="400" height="98" border="0" alt="SummitDB">
<br>
<i>This wiki provides documentation for all SummitDB commands. If you would like to learn more about SummitDB please check out the project's main <a href="https://github.com/tidwall/summitdb">README</a> page.</i>
</p>

## Redis Commands
[EXPIRE](expire),
[EXPIREAT](expireat),
[DBSIZE](dbsize),
[DEL](del),
[DUMP](dump),
[EXISTS](exists),
[FLUSHDB](flushdb),
[FLUSHALL](flushall),
[PDEL](pdel),
[PERSIST](persist),
[PEXPIRE](pexpire),
[PEXPIREAT](pexpireat),
[PTTL](pttl),
[RENAME](rename),
[RENAMENX](renamenx),
[RESTORE](restore),
[TTL](ttl),
[TIME](time),
[TYPE](type)

## Strings
[APPEND](APPEND), 
[BITCOUNT](BITCOUNT), 
[BITOP](BITOP), 
[BITPOS](BITPOS), 
[DECR](DECR), 
[DECRBY](DECRBY), 
[GET](GET), 
[GETBIT](GETBIT), 
[GETRANGE](GETRANGE), 
[GETSET](GETSET), 
[INCR](INCR), 
[INCRBY](INCRBY), 
[INCRBYFLOAT](INCRBYFLOAT), 
[MGET](MGET), 
[MSET](MSET), 
[MSETNX](MSETNX), 
[PSETEX](PSETEX), 
[SET](SET), 
[SETBIT](SETBIT), 
[SETEX](SETEX), 
[SETNX](SETNX), 
[SETRANGE](SETRANGE), 
[STRLEN](STRLEN)

## Raft Management
[RAFTADDPEER](raftaddpeer),
[RAFTREMOVEPEER](raftremovepeer),
[RAFTLEADER](raftleader),
[RAFTSNAPSHOT](raftsnapshot),
[RAFTSTATE](raftstate),
[RAFTSTATS](raftstats)

## Indexes
[DELINDEX](delindex),
[INDEXES](indexes),
[SETINDEX](setindex)

## Keys and Index Iteration
[KEYS](keys),
[ITER](iter),
[RECT](rect)

## Transactions
[MULTI](multi),
[EXEC](exec),
[DISCARD](discard)

## Scripts
[EVAL](eval),
[EVALRO](evalro),
[EVALSHA](evalsha),
[EVALSHARO](evalsharo),
[SCRIPT LOAD](script-load),
[SCRIPT FLUSH](script-flush),
