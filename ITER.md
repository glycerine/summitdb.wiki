ITER index [PIVOT value] [RANGE min max] [LIMIT limit] [DESC|ASC]
=================================================================

Iterate through a specified index. This works in a similar manner to [KEYS](KEYS). 

This operation is very fast because the values are stored in a B-tree. In SummitDB it's OK to use this operation in production.

Please keep in mind that the default LIMIT is 100. This is to keep from having an accidental `ITER index` command on an index with lots of values. When specified, LIMIT is not constrained to 100 and can be any positive number.

## Options
- **PIVOT value** - The results will include all keys past value
- **RANGE min max** - Constrain the result between specified range. The values **-inf** and **+inf** may be used for boundless ranges. To return a single item you should use the RANGE with min and max being the same value, and LIMIT equal to 1. 
- **LIMIT limit** - Limit the number of results. The default is 100
- **DESC** - Return the results in descending order



