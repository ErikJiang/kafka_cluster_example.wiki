#### 1. 问题：`driver failed programming external connectivity on endpoint`

处理：
``` bash
# 检测使用该端口的容器
docker container ls -a
# 删除该端口的容器
docker container rm -f
# 重启 docker 服务
```
Windows 用户需要在 `控制面板` \ `所有控制面板项` \ `电源选项` \ `系统设置` 中，将关机设置中的`快速启动`禁用掉，原因见：https://stackoverflow.com/a/47818614

#### 2. 问题：kafka 服务关闭并报错：NodeExistsException
```
ERROR [KafkaServer id=1] Fatal error during KafkaServer startup. Prepare to shutdown (kafka.server.KafkaServer)
org.apache.zookeeper.KeeperException$NodeExistsException: KeeperErrorCode = NodeExists
```

处理：检查 `volumes` 本地挂载的目录中是否存在数据文件，若存在，尝试清空文件重新构建服务


