[GithubX-API](https://github.com/riskers/githubx-api) 是为了让 GithubX 能够在多设备之间同步数据而开发的项目，不过需要你自己部署，如果你有自己的服务器的话。

还需要你安装 [Docker](https://www.docker.com/) 和 [Docker Compose](https://docs.docker.com/compose/install/)

1. Download docker-compose yaml file

```bash
> curl -O https://raw.githubusercontent.com/riskers/GithubX-API/master/docker-compose.yaml
```

2. Deploy

```bash
> docker-compose up -d
```

3. 选择 「remote database」，并且填入 GithubX 部署的地址

![image](https://user-images.githubusercontent.com/5653652/171062304-b295d756-a570-4dd6-bd75-1be6d32a9c21.png)
