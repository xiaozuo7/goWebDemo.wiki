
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

+ mysql_sh

```bash
docker run --name {$databases_alias} -d -p 3306:3306 -v /home/{$user}/docker_volume/mysql/:/var/lib/mysql -e MYSQL_ROOT_PASSWORD={$pswd} mysql:5.7  # databases_alias为数据库别名、user为本机用户名、pswd为数据库密码 
```

+ redis_sh

```bash
docker run --name {$databases_alias} -d -p 6379:6379 -v /home/{$user}/docker_volume/redis:/data redis redis-server --appendonly yes --requirepass {$pswd} # databases_alias为数据库别名 user为用户名 pswd为数据库密码 
```

+ 容器加速

> 位置：阿里云-->控制台-->产品与服务-->容器镜像服务

```bash
# ubuntu
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://kd5v1bsi.mirror.aliyuncs.com"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```