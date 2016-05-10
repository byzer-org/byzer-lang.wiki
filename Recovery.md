StreamingPro will save state of InputStream when every batch is completed, default in memory. If you have configured the path of HDFS,then it will be saved in HDFS.

Recovery make sure data consuming consistency when you  restart application  or  changes job flows with Rest API.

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