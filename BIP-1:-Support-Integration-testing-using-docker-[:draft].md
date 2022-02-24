Status: DISCUSSION
Author: hellozepp
Contributor: hellozepp
Date: 2022.02.24
Issue: #1234
Pull Requests: #1234

## 背景

Byzer缺少一个可以进行集群测试的流程，存在以下的一些问题：

1）经常会有人反馈Byzer local模式正常，提交到yarn上就会有问题的case

2）PR 提交后常规的scalatest本地测试很难发现集群环境潜在的问题

3）发布前人工测试缺少yarn测试的环境，缺少yarn环境自动化发版测试

## 预期收益

- 完善CI流程，支持可以自动跑在yarn环境的PR触发的集成测试

## 变更点

1）变更模块：byzer-build、streamingpro-it

2）变更内容：

  - byzer-build支持构建Byzer on yarn的镜像

  - 集成测试支持本地和github上通过docker进行yarn集群测试

## 技术设计


【整理中】

## 兼容性

仅支持spark3版本的byzer on yarn测试

## 测试计划

- 测试spark2环境是否可以正常跳过

- 测试PR测试是否有足够资源

- 测试主链路，hadoop3和byzer-lang容器是否正常启动，是否可以正常接收http请求

- 测试结果后是否在target中可以找到启动日志

- byzer的tar包不存在时，是否会提示用户先打包在测试
