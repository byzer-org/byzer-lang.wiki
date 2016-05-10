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