
### Kafka Compositor(Source Compositor)

```
{
   "name": "streaming.core.compositor.spark.streaming.source.KafkaStreamingCompositor",
   "params": [{
                 "topics":"your topic",
                 "metadata.broker.list":"brokers",
                 "auto.offset.reset": "smallest|largest"
             }]
}

```

### MockInputStream Compositor(Source Compositor)

```
{
        "name": "streaming.core.compositor.spark.streaming.source.MockInputStreamCompositor",
        "params": [{
                      "batch-1":["1","2","3"],
                      "batch-2":["1","2","3"],
                      "batch-3":["1","2","3"],
                      "batch-4":["1","2","3"]
                  }]
}
```

You can provide any data in `params` ,and every batch will read one of them in order. This compositor is useful when you are testing.

### JDBC Compositor(Source Compositor)

```
{
        "name": "streaming.core.compositor.spark.source.JDBCCompositor",
        "params": [{
                      "url": "jdbc:postgresql:observer",
                      "datable": "schema.tablename"
                  }]
}
```

This compositor is not for streaming,but just read data from database as external table.

More properties:

| Property Name | Meaning | 
|:-----------|:------------|
| url | The JDBC URL to connect to| 
| dbtable | The JDBC table that should be read. Note that anything that is valid in a FROM clause of a SQL query can be used. For example, instead of a full table you could also use a subquery in parentheses.| 
|driver|The class name of the JDBC driver to use to connect to this URL.|
|partitionColumn, lowerBound, upperBound, numPartitions|These options must all be specified if any of them is specified. They describe how to partition the table when reading in parallel from multiple workers. partitionColumn must be a numeric column from the table in question. Notice that lowerBound and upperBound are just used to decide the partition stride, not for filtering the rows in table. So all rows in the table will be partitioned and returned.|
|fetchSize|The JDBC fetch size, which determines how many rows to fetch per round trip. This can help performance on JDBC drivers which default to low fetch size (eg. Oracle with 10 rows).|









