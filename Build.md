# Build

Since this project  depends on 

* [ServiceFramework](https://github.com/allwefantasy/ServiceFramework.git)
* [csdn_common](https://github.com/allwefantasy/csdn_common.git)
* [ServiceframeworkDispatcher](https://github.com/allwefantasy/ServiceframeworkDispatcher.git)

you should install them in your local maven repository/private maven repository to resolve the dependency issue.

Step 1

```
git clone https://github.com/allwefantasy/csdn_common.git
cd csdn_common
mvn -DskipTests clean install

//maybe required  when you compile ServiceFramework
git clone https://github.com/allwefantasy/active_orm
cd active_orm
mvn -DskipTests clean install

git clone https://github.com/allwefantasy/mongomongo
cd mongomongo
mvn -DskipTests clean install

```

step 2

```
git clone https://github.com/allwefantasy/ServiceFramework.git
cd ServiceFramework
mvn -DskipTests clean install
```

step 3

```
git clone https://github.com/allwefantasy/ServiceframeworkDispatcher.git
cd ServiceframeworkDispatcher
mvn -DskipTests clean install
```

step 4 

```
git clone https://github.com/allwefantasy/streamingpro.git

```

step 5

```
mv resources-debug/stragegy.v2.json.example resources-debug/stragegy.v2.json

Import StreamingPro to your IDE.

or deploy to your maven:

mvn -DskipTests clean deploy -Ponline,elasticsearch-support

or build your ower package:

mvn clean -Ponline -Pspark-2.0.0 -Pbuild-distr package
mvn clean -Ponline -Pspark-1.6.1 -Pbuild-distr package
```

Tips:

StreamingPro is a maven project and Intellj Idea is recommended cause it  have more powerful scala support which make
 your coding life more easy.