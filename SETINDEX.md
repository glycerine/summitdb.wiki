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

SETINDEX name pattern JSON path [CS] [COLLATE collate] [ASC|DESC] [...]
------------------------------------------------------------------
Create an index on a JSON value based on the specified path. The path uses the the [GJSON Path Syntax](https://github.com/tidwall/gjson#path-syntax). The **CS** option indicates that it should be a case-sensitive ordering when the JSON value is a string.

[Multi values](#json---multi-value-index) can be chained together to create a multi-value index, similar to a multi-column SQL index.



SETINDEX name pattern SPATIAL [PATH path]
-----------------------------------------




## Examples

#### JSON - text field

```
redis> SETINDEX last_name * JSON name.last
OK
redis> SET user1 '{"name":{"first":"Tom","last":"Johnson"},"age":38}'
OK
redis> SET user2 '{"name":{"first":"Janet","last":"Prichard"},"age":47}'
OK
redis> SET user3 '{"name":{"first":"Carol","last":"Anderson"},"age":52}'
OK
redis> SET user4 '{"name":{"first":"Alan","last":"Cooper"},"age":28}'
OK
redis> ITER last_name
1) "user3"
2) "{\"name\":{\"first\":\"Carol\",\"last\":\"Anderson\"},\"age\":52}"
3) "user4"
4) "{\"name\":{\"first\":\"Alan\",\"last\":\"Cooper\"},\"age\":28}"
5) "user1"
6) "{\"name\":{\"first\":\"Tom\",\"last\":\"Johnson\"},\"age\":38}"
7) "user2"
8) "{\"name\":{\"first\":\"Janet\",\"last\":\"Prichard\"},\"age\":47}"
```

#### JSON - numeric field

```
redis> SETINDEX age * JSON age
OK
redis> SET user1 '{"name":{"first":"Tom","last":"Johnson"},"age":38}'
OK
redis> SET user2 '{"name":{"first":"Janet","last":"Prichard"},"age":47}'
OK
redis> SET user3 '{"name":{"first":"Carol","last":"Anderson"},"age":52}'
OK
redis> SET user4 '{"name":{"first":"Alan","last":"Cooper"},"age":28}'
OK
redis> ITER age
1) "user4"
2) "{\"name\":{\"first\":\"Alan\",\"last\":\"Cooper\"},\"age\":28}"
3) "user1"
4) "{\"name\":{\"first\":\"Tom\",\"last\":\"Johnson\"},\"age\":38}"
5) "user2"
6) "{\"name\":{\"first\":\"Janet\",\"last\":\"Prichard\"},\"age\":47}"
7) "user3"
8) "{\"name\":{\"first\":\"Carol\",\"last\":\"Anderson\"},\"age\":52}"
```

#### JSON - multi-value indexes

```
redis> SETINDEX last_name_age * JSON name.last JSON age
OK
redis> SET user1 '{"name":{"first":"Tom","last":"Johnson"},"age":38}'
OK
redis> SET user2 '{"name":{"first":"Janet","last":"Prichard"},"age":47}'
OK
redis> SET user3 '{"name":{"first":"Carol","last":"Anderson"},"age":52}'
OK
redis> SET user4 '{"name":{"first":"Alan","last":"Cooper"},"age":28}'
OK
redis> SET user5 '{"name":{"first":"Sam","last":"Anderson"},"age":51}'
OK
redis> SET user6 '{"name":{"first":"Melinda","last":"Prichard"},"age":44}'
OK
redis> ITER last_name_age
 1) "user5"
 2) "{\"name\":{\"first\":\"Sam\",\"last\":\"Anderson\"},\"age\":51}"
 3) "user3"
 4) "{\"name\":{\"first\":\"Carol\",\"last\":\"Anderson\"},\"age\":52}"
 5) "user4"
 6) "{\"name\":{\"first\":\"Alan\",\"last\":\"Cooper\"},\"age\":28}"
 7) "user1"
 8) "{\"name\":{\"first\":\"Tom\",\"last\":\"Johnson\"},\"age\":38}"
 9) "user6"
10) "{\"name\":{\"first\":\"Melinda\",\"last\":\"Prichard\"},\"age\":44}"
11) "user2"
12) "{\"name\":{\"first\":\"Janet\",\"last\":\"Prichard\"},\"age\":47}"
```


