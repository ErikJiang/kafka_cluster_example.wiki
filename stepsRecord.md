### 1. 构建Kafka集群

``` bash
docker-compose -f kafka/docker-compose.yml up -d
```

### 2. hosts 域名设置
使用 `ipconfig` 或 `ifconfig -a` 查看本地IP，比如查看到 IP 为 192.168.0.189；

* windows 用户可以使用 [Hosts File Editor](https://github.com/scottlerch/HostsFileEditor) 进行修改；
* linux 用户直接 `vim /etc/hosts` 修改即可；

使得 192.168.0.189 此 IP 与 kfk1、kfk2、kfk3 三者相关联；

### 3. 检查Kafka集群是否正常启动

使用如下命令进行测试：
``` bash
# 查看 kfk1 相关信息
kafkacat -L -b kfk1:19092

# 创建一个中间人（broker）为 kfk1 向主题(topic) hello 推送消息的生产者
kafkacat -P -b kfk1:19092 -t hello

# 创建一个中间人（broker）为 kfk3 从主题(topic) hello 接收消息的消费者
kafkacat -C -b kfk3:39092 -t hello
```

### 4. 使用生产者服务推送消息

进入生产者目录：
``` bash
cd src/apiServer/
```

启动生产者服务：
``` bash
go run main.go --kv=true --kb=kfk1:19092,kfk2:29092,kfk3:39092
```

可以使用 kafkacat 进行消费测试：
``` bash
# 生产者服务默认主题为 hello
kafkacat -C -b kfk2:29092 -t hello
```