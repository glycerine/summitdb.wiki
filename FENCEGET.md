### [SummitDB README](https://github.com/tidwall/summitdb)

FENCEGET token
===========

A fencing token is simply a number that increases. See FENCE for details. FENCEGET simply reads the token without incrementing its value. The read guaranteed to be consistent across the cluster. The value is a 64-bit unsigned integer. A FENCEGET call on a non-existent token will return "0".

## Return value
Bulk string reply: the value of token. 

## Examples

```
> FENCEGET mytoken
"0"
> FENCE mytoken
"1"
> FENCE mytoken
"2"
> FENCEGET mytoken
"2"
> FENCE mytoken
"3"
```
