### [SummitDB README](https://github.com/tidwall/summitdb)

JSET key path value [RAW]
=========================

Set a value in the JSON document specified by key based on the provided path. The assigned value type is auto-detected unless the RAW option is provides.

## Return value
Simple string reply: OK if SET was executed correctly. 

## Examples

```
> JSET user:101 name Tom
OK
> JSET user:101 age 46
OK
> GET user:101
"{\"age\":46,\"name\":\"Tom\"}"
> JGET user:101 age
"46"
> JSET user:101 name.first Tom
OK
> JSET user:101 name.last Anderson
OK
> GET user:101
"{\"age\":46,\"name\":{\"last\":\"Anderson\",\"first\":\"Tom\"}}"
> JDEL user:101 name.last
(integer) 1
> GET user:101
"{\"age\":46,\"name\":{\"first\":\"Tom\"}}"
> JSET user:101 friends.0 Carol
OK
> JSET user:101 friends.1 Andy
OK
> JSET user:101 friends.3 Frank
OK
> GET user:101
"{\"friends\":[\"Carol\",\"Andy\",null,\"Frank\"],\"age\":46,\"name\":{\"first\":\"Tom\"}}"
> JGET user:101 friends.1
"Andy"
```

## Related Commands
[JSET](https://github.com/tidwall/summitdb/wiki/JSET),
[JGET](https://github.com/tidwall/summitdb/wiki/JGET),
[JDEL](https://github.com/tidwall/summitdb/wiki/JDEL)
