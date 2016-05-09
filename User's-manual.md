# Welcome to the streamingpro wiki!

## Configurations 


| Property Name	 | Default  |Meaning |
|:-----------|:------------|:------------|
| streaming.name | (none) required | equal to spark.app.name | 
| streaming.master | (none) required | equal to  spark.master | 
| streaming.duration | 10 seconds| duration in spark streaming | 
| streaming.rest |true/false,default is false | enable rest api|
| streaming.checkpoint | (none)| checkpoint path | 
| streaming.kafka.offsetPath | (none)| where Kafka offset will be saved. if not set, offset will be saved in memory  | 


## How to submit your StreamingPro Application

```
 ./bin/spark-submit \
  --class streaming.core.StreamingApp \
  --executor-memory 5G \
  --driver-memory 6G \
  --conf "spark.locality.wait=10ms" \  
  --num-executors 10 \
  --executor-cores 2 \
    your-jar-path \
  -streaming.name 30 \
  -streaming.duration 30\
  -streaming.master yarn-cluster\
  -streaming.rest 
```

