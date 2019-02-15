### 🐞 kafka cluster example

这个实例做了些什么？
1. 搭建了拥有 3 节点 kafka、 3 节点 zookeeper 的 docker 集群服务；
2. 分别创建了 1 个消息发布者和 2 个相同消费组的消息订阅者的 docker 应用；
3. 使用 `ab` 进行并发测试，验证该实例消息的订阅 / 发布功能；

通过这个实例，能够了解些什么？

1. [使用 Docker Compose 构建 Kafka 集群](https://github.com/ErikJiang/kafka_cluster_example/wiki/KafkaClusterBuild)

2. [使用 Golang 创建 Kafka Pub/Sub 实例](https://github.com/ErikJiang/kafka_cluster_example/wiki/GoKafkaPubSubBuild)

3. [使用 ApacheBench 进行并发测试](https://github.com/ErikJiang/kafka_cluster_example/wiki/ApacheBenchTest)

4. [使用 Makefile 简化构建操作命令](https://github.com/ErikJiang/kafka_cluster_example/wiki/UseMakefileBuild)

---


