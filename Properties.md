## Properties 


| Property Name	 | Default  |Meaning |
|:-----------|:------------|:------------|
| streaming.name | (none) required | equal to spark.app.name | 
| streaming.master | (none) required | equal to  spark.master | 
| streaming.duration | 10 seconds| duration in spark streaming | 
| streaming.rest |true/false,default is false | enable rest api|
| streaming.spark.service |true/false,default is false | as a SQL Service if true,also,streaming.platform should be spark|
| streaming.platform | spark/spark-streaming,default is spark-streaming | to run as batch program or streaming program|
| streaming.checkpoint | (none)| checkpoint path | 
| streaming.kafka.offsetPath | (none)| where Kafka offset will be saved. if not set, offset will be saved in memory  | 
| streaming.driver.port | 9003| Driver port   | 
| streaming.spark.hadoop.* |(none)| hadoop configuration,eg. -streaming.spark.hadoop.fs.defaultFS hdfs://name:8020  | 
| streaming.job.file.path |(none)| load job config file from HDFS path  | 
| streaming.jobs |(none)| job names which you want to run in startup  | 
| streaming.zk.servers |(none)| when using spark as SQL service, you can configure zookeeper and streamingpro will register the driver address and port to zookeeper | 
| streaming.zk.conf_root_dir |(none)| zookeeper path | 
| streaming.sql.source.path |(none)| SQLSourceCompositor path | 
| streaming.sql.out.path |(none)| SQLOutputCompositor path | 
| streaming.sql.params.[param-name] |(none)| sql in CompositorHelper can have variant expression,eg select * from :table, then :table can be replace by param-name with the same name | 