
### Hope you guys like it!

![](https://github.com/ErikJiang/kafka_cluster_example/blob/master/gopher.png)

> 本项目见：[kafka_cluster_example](https://github.com/ErikJiang/kafka_cluster_example)


这个实例做了些什么？
1. 搭建了一个拥有 3 个节点 kafka 和 zookeeper 的 docker 集群服务；
2. 创建了 1 个消息数据生产发布者和 2 个数据消费订阅者的 docker 服务；
3. 使用 ab 进行了并发测试，验证测试成果；

通过这个实例能够分享些什么？
1. 关于对 kafka 的理解
2. 如何使用 golang 的一些库来对 kafka 进行应用操作
3. 常见问题的处理
4. 构建过程对 makefile 的使用

---

1. [使用 Docker Compose 构建 Kafka 集群](https://github.com/ErikJiang/kafka_cluster_example/wiki/KafkaClusterBuild)

2. [使用 Golang 创建 Kafka Pub/Sub 实例](https://github.com/ErikJiang/kafka_cluster_example/wiki/GoKafkaPubSubBuild)

3. [使用 ApacheBench 进行并发测试](https://github.com/ErikJiang/kafka_cluster_example/wiki/ApacheBenchTest)

4. [使用 Makefile 简化构建命令操作](https://github.com/ErikJiang/kafka_cluster_example/wiki/UseMakefileBuild)

---

https://better-coding.com/building-apache-kafka-cluster-using-docker-compose-and-virtualbox/

https://medium.com/@yusufs/getting-started-with-kafka-in-golang-14ccab5fa26

https://docs.confluent.io/current/app-development/kafkacat-usage.html

http://www.ruanyifeng.com/blog/2015/02/make.html

https://segmentfault.com/a/1190000016154678

https://github.com/krom/docker-compose-makefile

https://azer.bike/journal/a-good-makefile-for-go/

https://danyspin97.org/blog/makefiles-best-practices/

