## Properties 


| Property Name	 | Default  |Meaning |
|:-----------|:------------|:------------|
| streaming.name | (none) required | equal to spark.app.name | 
| streaming.master | (none) required | equal to  spark.master | 
| streaming.duration | 10 seconds| duration in spark streaming | 
| streaming.rest |true/false,default is false | enable rest api|
| streaming.checkpoint | (none)| checkpoint path | 
| streaming.kafka.offsetPath | (none)| where Kafka offset will be saved. if not set, offset will be saved in memory  | 
| streaming.driver.port | 9003| Driver port   | 
| streaming.spark.hadoop.* |(none)| hadoop configuration,eg. -streaming.spark.hadoop.fs.defaultFS hdfs://name:8020  | 
| streaming.job.file.path |(none)| load job config file from HDFS path  | 
| streaming.jobs |(none)| job names which you want to run in startup  | 
