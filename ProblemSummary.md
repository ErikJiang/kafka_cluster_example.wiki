1. 

问题：
`driver failed programming external connectivity on endpoint`

处理：
``` bash
# 检测使用该端口的容器
docker container ls -a
# 删除该端口的容器
docker container rm -f
# 重启 docker 服务
```