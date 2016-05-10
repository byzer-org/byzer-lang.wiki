## Adding other Runtime support 

For now, StreamingPro can run on Spark Streaming. If you want it runs on other
 platform like Storm/Fink, you can do something follow: 

```
 class StormRuntime extends StreamingRuntime with PlatformManagerListener  
```