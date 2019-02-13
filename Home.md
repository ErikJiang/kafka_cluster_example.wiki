
> Hope you guys like it!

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

## 搭建 Kafka 集群
搭建过程参照了 [Building Apache Kafka cluster using docker-compose and VirtualBox](https://better-coding.com/building-apache-kafka-cluster-using-docker-compose-and-virtualbox/) ，有兴趣可以看看原文；

服务构建的关联图参考如下：
![](https://user-images.githubusercontent.com/10629406/52687391-ab74db80-2f8c-11e9-8f72-aabc62a79e90.gif)

### 1. 首先准备基本环境
* 一台类 unix 系统的主机（mac、centos、ubuntu...）
* 安装 docker 及 docker-compose，具体安装请根据系统环境搜索对应安装方法，这里提供一个[ centos 的安装方法](http://erikjiang.github.io/2018/11/13/InstallDockerCentOS/)

### 2. 编写 docker compose 配置
项目 compose 编排配置见: [kafka/docker-compose.yml](https://github.com/ErikJiang/kafka_cluster_example/blob/master/kafka/docker-compose.yml)

#### 2.1. 多节点 zookeeper
``` yaml
  zk1:
    image: confluentinc/cp-zookeeper:5.1.0
    container_name: zk1
    ports:
      - "12181:12181"
    environment:
      ZOOKEEPER_SERVER_ID: 1
      ZOOKEEPER_CLIENT_PORT: 12181
      ZOOKEEPER_TICK_TIME: 2000
      ZOOKEEPER_INIT_LIMIT: 5
      ZOOKEEPER_SYNC_LIMIT: 2
      ZOOKEEPER_SERVERS: zk1:12888:13888;zk2:22888:23888;zk3:32888:33888
    volumes:
      - ./zk1/data:/var/lib/zookeeper/data
      - ./zk1/log:/var/lib/zookeeper/log

  zk2:
    image: confluentinc/cp-zookeeper:5.1.0
    container_name: zk2
    ports:
      - "22181:22181"
    environment:
      ZOOKEEPER_SERVER_ID: 2
      ZOOKEEPER_CLIENT_PORT: 22181
      ZOOKEEPER_TICK_TIME: 2000
      ZOOKEEPER_INIT_LIMIT: 5
      ZOOKEEPER_SYNC_LIMIT: 2
      ZOOKEEPER_SERVERS: zk1:12888:13888;zk2:22888:23888;zk3:32888:33888
    volumes:
      - ./zk2/data:/var/lib/zookeeper/data
      - ./zk2/log:/var/lib/zookeeper/log

  zk3:
    image: confluentinc/cp-zookeeper:5.1.0
    container_name: zk3
    ports:
      - "32181:32181"
    environment:
      ZOOKEEPER_SERVER_ID: 3
      ZOOKEEPER_CLIENT_PORT: 32181
      ZOOKEEPER_TICK_TIME: 2000
      ZOOKEEPER_INIT_LIMIT: 5
      ZOOKEEPER_SYNC_LIMIT: 2
      ZOOKEEPER_SERVERS: zk1:12888:13888;zk2:22888:23888;zk3:32888:33888
    volumes:
      - ./zk3/data:/var/lib/zookeeper/data
      - ./zk3/log:/var/lib/zookeeper/log
```
如上所示，zookeeper 集群由 zk1、zk2、zk3 三个节点构成，其中端口（ZOOKEEPER_CLIENT_PORT） 12181、22181、32181 供客户端使用；
而 ZOOKEEPER_SERVERS 中的端口主要用于集群内部通信，区别在于像12888、22888、32888，后缀为2888的端口用于节点间对等通信，而像13888、23888、33888，后缀为3888的端口用于 leader 选举，具体说明见[ ZooKeeper 官方文档](https://zookeeper.apache.org/doc/current/zookeeperStarted.html)；


#### 2.2. 多节点 kafka
``` yaml
  kfk1:
    image: confluentinc/cp-kafka:5.1.0
    container_name: kfk1
    ports:
      - "19092:19092"
    expose:
      - "19092"
    depends_on:
      - zk1
      - zk2
      - zk3
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zk1:12181,zk2:22181,zk3:32181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kfk1:19092
    volumes:
      - ./kfk1/data:/var/lib/kafka/data
 
  kfk2:
    image: confluentinc/cp-kafka:5.1.0
    container_name: kfk2
    ports:
      - "29092:29092"
    expose:
      - "29092"
    depends_on:
      - zk1
      - zk2
      - zk3
    environment:
      KAFKA_BROKER_ID: 2
      KAFKA_ZOOKEEPER_CONNECT: zk1:12181,zk2:22181,zk3:32181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kfk2:29092
    volumes:
      - ./kfk2/data:/var/lib/kafka/data
 
  kfk3:
    image: confluentinc/cp-kafka:5.1.0
    container_name: kfk3
    ports:
      - "39092:39092"
    expose:
      - "39092"
    depends_on:
      - zk1
      - zk2
      - zk3
    environment:
      KAFKA_BROKER_ID: 3
      KAFKA_ZOOKEEPER_CONNECT: zk1:12181,zk2:22181,zk3:32181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kfk3:39092
    volumes:
      - ./kfk3/data:/var/lib/kafka/data
```
如上所示，kafka集群主要由kfk1、kfk2、kfk3构成，并且都分别连接了zookeeper 集群的客户端端口12181、22181、32181；

### 3. 设置 Hosts 域名
由于 docker network 外部无法访问到 kfk1、kfk2、kfk3，所以需要对 /etc/hosts 文件进行设置；添加如下即可：
```
# 假设本地IP为: 192.168.0.166
192.168.0.166 kfk1 kfk2 kfk3
```

### 4. 构建集群
进入 docker-compose.yml 所在目录，并执行：
``` sh
$ docker-compose up -d
```
ok，至此 zookeeper 及 kafka 集群构建完成，如果构建过程出现问题，可查看[问题汇总]()

### 5. 测试运行情况
我们将使用 kafkacat 工具来对我们搭建的集群进行测试

## 创建发布订阅服务


## 并发测试

---

https://better-coding.com/building-apache-kafka-cluster-using-docker-compose-and-virtualbox/

https://medium.com/@yusufs/getting-started-with-kafka-in-golang-14ccab5fa26

https://docs.confluent.io/current/app-development/kafkacat-usage.html

http://www.ruanyifeng.com/blog/2015/02/make.html

https://segmentfault.com/a/1190000016154678

https://github.com/krom/docker-compose-makefile

https://azer.bike/journal/a-good-makefile-for-go/

https://danyspin97.org/blog/makefiles-best-practices/

