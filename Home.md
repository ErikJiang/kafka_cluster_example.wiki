### 🐞 kafka cluster example

这个实例做了些什么？
1. 搭建了拥有 3 个节点 kafka 和 3 个节点 zookeeper 的 docker 集群服务；
2. 分别创建了 1 个消息发布者和 2 个相同消费组的消息订阅者的 docker 服务；
3. 使用 `ab` 进行并发测试，验证该实例消息的订阅/发布功能；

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


