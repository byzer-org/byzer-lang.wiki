StreamingPro 目前具备两个功能：

* 通过配置SQL来完成ETL，支持流式/批处理 
* 支持交互式SQL查询

目前StreamingPro 使用 velocity 模板引擎，而且我们希望页面是直接继承到StreamingPro 而不是通过StreamingPro的RestAPI完成。

交互查询我们目前已经提供一个简单的界面，现在还差一个Web界面，展现和修改配置：

下面是一个典型的处理流程：

![](https://github.com/allwefantasy/streamingpro/blob/master/images/Snip20160510_4.png)

对应的JSON配置文件为：

```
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
```

