SETINDEX index pattern ...
==========================

Creates a new index or replaces an existing one. 

An index allows for ordering by values rather than keys. An index is implemented as a B-tree structure that supports fast and stable retrieval of the rows.

There are four major types of indexes that SummitDB supports. 

- [Text](#text) - text and binary
- [Number](#number) - int64, uint64, and floats
- [JSON](#json) - document fields. Similar to MongoDB
- [Spatial](#spatial) - multi-dimensional for geospatial, time, and ranges


<a name="text"></a>
SETINDEX index pattern TEXT [CS] [COLLATE collate] [DESC]
=========================================================

Set an index ordered by text or binary. This operation will replace an existing index with the same name. The second parameter is a pattern that is used to filter on keys.

## Options

- CS - case-sensitive ordering, useful for raw binary
- COLLATE - collate i18n ordering. This is similar to the SQL COLLATE keyword found in traditional databases
- DESC - order descending

## Return value
Simple string reply: OK if SET was executed correctly.

## Examples

Let's say you want to create an index for ordering names:

```
redis> SETINDEX names user:*:name TEXT
OK
redis> SET user:0:name tom
OK
redis> SET user:1:name Randi
OK
redis> SET user:2:name jane
OK
redis> SET user:4:name Janet
OK
redis> SET user:5:name Paula
OK
redis> SET user:6:name peter
OK
redis> SET user:7:name Terri
OK
redis> ITER names
 1) "user:2:name"
 2) "jane"
 3) "user:4:name"
 4) "Janet"
 5) "user:5:name"
 6) "Paula"
 7) "user:6:name"
 8) "peter"
 9) "user:1:name"
10) "Randi"
11) "user:7:name"
12) "Terri"
13) "user:0:name"
14) "tom"
````



