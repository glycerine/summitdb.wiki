SETINDEX index pattern ...
==========================

Creates a new index or replaces an existing one. 

An index allows for ordering by values rather than keys. An index is implemented as a B-tree structure that supports fast and stable retrieval of the rows.

There are four major types of indexes that SummitDB supports. 

- [Text](#text) - case-insensitive text
- [Binary](#binary) - raw bytes. case-sensitive text
- [Number](#number) - int64, uint64, and floats
- [JSON](#json) - document fields. Similar to MongoDB
- [Spatial](#spatial) - multi-dimensional for geospatial, time, and ranges

===

<a name="text"></a>
SETINDEX index pattern TEXT [COLLATE collate] [ASC|DESC]
========================================================



