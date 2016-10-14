### [SummitDB README](https://github.com/tidwall/summitdb)

FENCE token
===========

A fencing token is simply a number that increases. It's guaranteed to be consistent across the cluster and can never be deleted or decremented. The value is a 64-bit unsigned integer. The first FENCE call will return "1".

## Return value
Bulk string reply: the value of token. 

## Examples

```
> FENCE mytoken
"1"
> FENCE mytoken
"2"
> FENCE mytoken
"3"
```
