Cause for now, streamingpro needs you to compile some dependencies manually. So we provide some pre-build package.


```
spark 1.5.1:

地址：   http://pan.baidu.com/s/1jINITb4
提取码： tgyt

spark 1.6.1

地址：   http://pan.baidu.com/s/1o8b7DuM
提取码： 2tk8
```


Declare a job in file like `test.json`: 


```
{
  "test": {
    "desc": "测试",
    "strategy": "streaming.core.strategy.SparkStreamingStrategy",
    "algorithm": [],
    "ref": [
      "testJoinTable"
    ],
    "compositor": [
      {
        "name": "streaming.core.compositor.spark.streaming.source.MockInputStreamCompositor",
        "params": [{"data1":["1","2","3"],"data2":["1","2","3"],"data3":["1","2","3"],"data4":["1","2","3"]}]
      },
      {
        "name": "streaming.core.compositor.spark.streaming.transformation.SingleColumnJSONCompositor",
        "params": [
          {
            "name": "a"
          }
        ]
      },
      {
        "name": "streaming.core.compositor.spark.streaming.transformation.JSONTableCompositor",
        "params": [
          {
            "tableName": "test"
          }
        ]
      },
      {
        "name": "streaming.core.compositor.spark.streaming.transformation.SQLCompositor",
        "params": [
          {
            "sql": "select a, \"5\" as b from test",
            "outputTableName": "test2"
          }
        ]
      },
      {
        "name": "streaming.core.compositor.spark.streaming.transformation.SQLCompositor",
        "params": [
          {
            "sql": "select t2.a,t2.b from test2 t2, testJoinTable t3 where t2.a = t3.a"
          }
        ]
      },
      {
        "name": "streaming.core.compositor.spark.streaming.output.SQLPrintOutputCompositor",
        "params": [
          {
          }
        ]
      }
    ],
    "configParams": {
    }
  },
  "testJoinTable": {
    "desc": "测试",
    "strategy": "streaming.core.strategy.SparkStreamingRefStrategy",
    "algorithm": [],
    "ref": [],
    "compositor": [
      {
        "name": "streaming.core.compositor.spark.source.MockJsonCompositor",
        "params": [
          {"a":"3"},
          {"a":"4"},
          {"a":"5"}
        ]
      },
      {
        "name": "streaming.core.compositor.spark.transformation.JSONTableCompositor",
        "params": [
          {
            "tableName": "testJoinTable"
          }
        ]
      }
    ],
    "configParams": {
    }
  }
}
```

Put it in HDFS, suppose the path is `hdfs://nodeserver:8020/tmp/test.json`

now summit you application and run：


```shell
 ./bin/spark-submit \
  --class streaming.core.StreamingApp \
  --master yarn-cluster \
  --executor-memory 5G \
  --driver-memory 6G \
  --conf "spark.locality.wait=10ms" \
  --num-executors 10 \
  --executor-cores 2 \
  /Users/allwefantasy/CSDNWorkSpace/streamingpro/target/streamingpro-0.1.1-SNAPSHOT-online.jar \
  -streaming.name 30 \
  -streaming.duration 30 \
  -streaming.job.file.path hdfs://nodeserver:8020/tmp/test.json \
  -streaming.spark.hadoop.fs.defaultFS hdfs://nodeserver:8020 \
  -streaming.rest true \
  -streaming.driver.port 9003
```

you can now find driver address in spark ui and add port 9003 to view welcome page:

```
http://driver:9003/index
```

Run local mode:

```
 ./bin/spark-submit \
  --class streaming.core.StreamingApp \
  --master local[2] \
  --executor-memory 5G \
  --driver-memory 6G \
  --conf "spark.locality.wait=10ms" \
  --num-executors 10 \
  --executor-cores 2 \
  /Users/allwefantasy/CSDNWorkSpace/streamingpro/target/streamingpro-0.1.1-SNAPSHOT-online.jar \
  -streaming.name 30 \
  -streaming.duration 30 \
  -streaming.job.file.path file://tmp/test.json \
  -streaming.rest true \
  -streaming.driver.port 9003
```