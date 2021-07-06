## Docker

+ 安装dokcer

```shell
curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
```

+ 查看容器

```shell
docker ps -a
```
+ 启动容器

```shell
docker start [CONTAINER NAME]
```

+ 删除容器

```shell
docker rm [CONTAINER ID]
```

+ 查看镜像

```shell
docker images
```

+ 删除镜像

```bash
docker rmi [IMAGE ID]
```

+ 进入容器

```shell
sudo docker exec -it [CONTAINER] bash
```