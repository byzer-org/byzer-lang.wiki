# Build

Since this project  depends on 

* [ServiceFramework](https://github.com/allwefantasy/ServiceFramework.git)
* [ServiceframeworkDispatcher](https://github.com/allwefantasy/ServiceframeworkDispatcher.git)

you should install them in your local maven repository/private maven repository to resolve the dependency issue.

Step 1


```
git clone https://github.com/allwefantasy/ServiceFramework.git
cd ServiceFramework
mvn install -Pscala-2.11 -Pjetty-9 -Pweb-include-jetty-9
//if you wanna use spark 1.6, then build as follow commands:

./dev/change-version-to-2.10.sh
mvn install -Pscala-2.10 -Pjetty-9 -Pweb-include-jetty-9
```

step 2

```
git clone https://github.com/allwefantasy/ServiceframeworkDispatcher.git
cd ServiceframeworkDispatcher
mvn -DskipTests clean install
```

step 3 

```
git clone https://github.com/allwefantasy/streamingpro.git
// for spark 1.6.*
mvn clean package  -pl streamingpro-spark -am  -Ponline -Pscala-2.10  -Pcarbondata -Phive-thrift-server -Pspark-1.6.1 -Pshade
// for spark 2.*
mvn clean package  -pl streamingpro-spark-2.0 -am  -Ponline -Pscala-2.11  -Phive-thrift-server -Pspark-2.1.0 -Pshade 
```

