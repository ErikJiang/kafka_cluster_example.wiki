# 创建 Kafka 订阅发布实例

这里用到了两个重要的包：
* [github.com/Shopify/sarama](https://github.com/Shopify/sarama)
* [github.com/bsm/sarama-cluster](https://github.com/bsm/sarama-cluster)

为什么有了 sarama 还要使用 sarama-cluster ? 由于本项目实例使用到了 kafka consumer group 的特性，sarama 本身并不支持消费组，而作为 sarama 的扩展，sarama-cluster 能够有效支持消费组；

本项目采用的是一个发布者（produce）节点、两个消费者（consume）节点（同属一个消费组）的 docker compose 编排配置；

* produce dockerfile 配置文件见：[src/produce/dockerfile](https://github.com/ErikJiang/kafka_cluster_example/blob/master/src/produce/dockerfile)
* consume dockerfile 配置文件见：[src/consume/dockerfile](https://github.com/ErikJiang/kafka_cluster_example/blob/master/src/consume/dockerfile)
* docker-compose 编排配置文件见：[src/docker-compose.yml](https://github.com/ErikJiang/kafka_cluster_example/blob/master/src/docker-compose.yml)

## 关于发布的实现

## 关于订阅的实现

## Docker 服务编排

