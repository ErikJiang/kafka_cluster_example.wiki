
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
![](https://user-images.githubusercontent.com/10629406/52687391-ab74db80-2f8c-11e9-8f72-aabc62a79e90.gif)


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

