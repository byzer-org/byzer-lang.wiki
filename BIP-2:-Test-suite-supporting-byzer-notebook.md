**Status**: ACCEPTED

**Author**: _@hellozepp_

**Contributor**: _@hellozepp_

**Date**: 2022.03.09

**Pull Requests**: byzer-notebook [#94](https://github.com/byzer-org/byzer-notebook/pull/94)


## 背景

Byzer-notebook 没有质量检查工具和代码覆盖率工具，存在诸多漏洞，需要建设一个完整的质量套件，方便我们观测和提示代码质量，快速添加单元测试。


## 预期收益

- 修复现有代码缺陷，提升产品质量
- 添加一套易用的测试套件，方便RD快速提示Code Coverage到50%


## 变更点

1）变更模块：byzer-notebook

2）变更内容：

  - 集成Jacoco
  - github workflow 集成 sonarCloud
  - 添加易用的测试套件


## 使用介绍

下面将详细介绍如何在本地使用测试套件。



**前提条件**：



1. 安装 Docker Desktop：从 [Docker 官网](https://www.docker.com/products/docker-desktop) 下载适配您操作系统的安装包，安装并使用。

   

2. 安装JDK8和JDK11环境。

   

3. 测试

- IDE 中启动测试类 streamingpro-it/src/test/scala/tech/mlsql/it/ByzerScriptTestSuite

- 或者通过 maven 命令启动

```
export JAVA_8_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_161.jdk/Contents/Home
alias jdk8='export JAVA_HOME=$JAVA_8_HOME'
export JAVA_11_HOME=`/usr/libexec/java_home -v 11`
alias jdk11="export JAVA_HOME=$JAVA_11_HOME"
jdk8
mvn clean install
jdk11
mvn -DskipTests verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=byzer-org_byzer-notebook  -Dsonar.login=<OUR_SONAR_TOKEN>
```

> JAVA_8_HOME需要替换为您自己的java8路径
>
> OUR_SONAR_TOKEN为byzer组织的token，需要有用owner权限才可以提交



4. 效果演示

通过mvn命令执行install和测试，您将看到我们默认启动了一个mockserver容器：
![image-20220308170257865](https://user-images.githubusercontent.com/20615623/157388792-379eaed8-7b95-4142-9c8f-30bc27ed131b.png)

测试运行成功，容器会自动销毁。整个流程从启动容器到测试和销毁用时 1-3 分钟。

![image-20220309145145729](https://user-images.githubusercontent.com/20615623/157388848-152f2789-cfda-4e11-8afc-7760ac88953f.png)



我们可以在target目录看到生成的jacoco测试覆盖率报告：

![image-20220309145232790](https://user-images.githubusercontent.com/20615623/157388871-8541bdbc-9c6b-498f-a508-0f1307e701f4.png)

访问index.html，可以在本地查看覆盖率详情：

![image-20220309145355903](https://user-images.githubusercontent.com/20615623/157388887-985b7368-df5d-438e-a92b-a25b3b4bc547.png)

访问[sonarcloud](https://sonarcloud.io/project/overview?id=byzer-org_byzer-notebook)，查看代码覆盖率情况。

