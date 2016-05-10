StreamingPro will save state of InputStream when batch is completed, default in memory. If you have configured the path in HDFS,then it will be saved in HDFS.

Recovery is activated when application  is restarted or job flows are changed by Rest API.

For now , Recovery  only works on   DirectKafkaInputDStream or TestInputStream.

### How to enable HDFS as state storage

for TestInputStream, set property like follow:

```
-streaming.testinputstream.offsetPath  <<your hdfs path>>
```

for DirectKafkaInputDStream,set property like follow:

```
-streaming.kafka.offsetPath  <<your hdfs path>>
```

### How to add recovery function to  the other InputStream 


```
class DirectKafkaRecoverSource(operator: SparkStreamingOperator) extends SparkStreamingRecoverSource 
```
