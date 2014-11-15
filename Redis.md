####Strings

```
    "key": "value"
```

Most used commands: `get, set`

####Hashes

```
    "key": {
        "field1": "value",
        "field2": "value"
    }    
```

Most used commands: `hset, hget`

####Lists

```
    "key": {
        0: "value",
        1: "value"
    }
```

Most used commands: `rpush, lrange`

####Sets

```
    "key": [
        "valueA",
        "valueB"
    ]
```

Most used commands: `sadd, smembers, srandmember`

####Sorted Sets

```
    "key": {
        "150": "valueA",
        "150": "valueB",
        "100": "valueC"
    }
```

Most used commands: `zadd, zscore, zrange`
