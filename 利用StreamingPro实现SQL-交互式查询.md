StreamingPro 不仅仅支持流式计算，也支持作为Spark常驻程序，提供交互式查询界面，允许同时定义多个数据源，进行
join查询等。

```

spark 1.5.1

地址：   http://pan.baidu.com/s/1skFhRNR
提取码： 6444

spark 1.6.1:

地址：   http://pan.baidu.com/s/1bGsyuE
提取码： hp6d

```

根据你的版本下载相应包。之后按如下命令启动：




```shell
 ./bin/spark-submit   --class streaming.core.StreamingApp \
--master yarn-cluster \
/Users/allwefantasy/CSDNWorkSpace/streamingpro/target/streamingpro-0.1.6-SNAPSHOT-dev-1.5.1.jar    \
-streaming.name sql    \
-streaming.platform spark   \
-streaming.rest true   \
-streaming.driver.port 9004   \
-streaming.spark.service true
```

之后到 spark streaming UI 上找到driver 的地址，将其端口访问9004

```
http://driver:9004/sqlui
```

你也可以本地测试：


```shell
 ./bin/spark-submit   --class streaming.core.StreamingApp \
--master local[2] \
/Users/allwefantasy/CSDNWorkSpace/streamingpro/target/streamingpro-0.1.6-SNAPSHOT-dev-1.5.1.jar    \
-streaming.name sql    \
-streaming.platform spark   \
-streaming.rest true   \
-streaming.driver.port 9004   \
-streaming.spark.service true
```