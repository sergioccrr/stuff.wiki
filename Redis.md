####Strings

```json
    "key": "value"
```

Most used commands: `get, set`

####Hashes

```json
    "key": {
        "field1": "value",
        "field2": "value"
    }    
```

Most used commands: `hset, hget`

####Lists

```json
    "key": {
        "0": "value",
        "1": "value"
    }
```

Most used commands: `rpush, lrange`

####Sets

```json
    "key": [
        "valueA",
        "valueB"
    ]
```

Most used commands: `sadd, smembers, srandmember`

####Sorted Sets

```json
    "key": {
        "150": "valueA",
        "150": "valueB",
        "100": "valueC"
    }
```

Most used commands: `zadd, zscore, zrange`