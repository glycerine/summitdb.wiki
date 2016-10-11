SETINDEX name pattern ...
=========================

Set an index. If an index with the specified name already exists, it is overwritten. 

This command has a bunch of options, but the primary combinations are:

SETINDEX name pattern TEXT [COLLATE collate] [ASC|DESC]
-------------------------------------------------------
Create an index that is order by case-insensitive text. 

SETINDEX name pattern BINARY|INT|FLOAT|UINT [ASC|DESC]
------------------------------------------------------
Creates an index that is ordered by:
- BINARY - Raw bytes. Also can be used for case-sensitive text
- INT - 64-bit signed integer
- FLOAT - 64-bit floating point 
- UINT - 64-bit unsigned integer

SETINDEX name pattern JSON path [COLLATE collate] [ASC|DESC] [...]
------------------------------------------------------------------
Create an index on a JSON value based on the specified path. The path is in [GJSON format](https://github.com/tidwall/gjson).



SETINDEX name pattern SPATIAL [PATH path]
-----------------------------------------



