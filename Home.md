## arm64系统，使用 稳定版 镜像

docker pull techxuexi/techxuexi-arm64v8:latest


## 使用APP推送：

docker run \
  -ti --rm \
  --name=techxuexi \
  --shm-size="2g" \
  -e "AccessToken=***" \
  -e "Secret=***" \
  -e "ZhuanXiang=True" \
  -e "Pushmode=1" \
  -e "CRONTIME=25 16,0 * * *" \
  -e "Scheme=dtxuexi://appclient/page/study_feeds?url=" \
  techxuexi/techxuexi-amd64:latest

使用网页面板：

docker run \
  -ti --rm \
  --name=techxuexi-web \
  --shm-size="2g" \
  -e "ZhuanXiang=True" \
  -e "Pushmode=6" \
  -p "9980:80" \
  docker.mirror.aliyuncs.com/techxuexi/techxuexi-amd64
  
  # 在前面加 docker.mirror.aliyuncs.com 可以更快速拉取镜像
  # 不指定TAG，docker会默认使用 lates

### 从 Docker-compose 文件开始运行
*需要安装docker-compose

创建 docker-compose.yml 文件，以网页面板内容为参考

version: "3.6"

services:
    techxuexi:
        image: techxuexi/techxuexi-amd64
        container_name: techxuexi-web
        # 自动重启
        restart: always
        # 挂载目录
        volumes:
            - ./xuexi:/xuexi/user
        # 打开的端口
        ports:
            # 打开9980端口，访问 http://ip:9980 进行控制
            - 9980:80
        # 设置共享内存2g（shared memory）,减少chrome崩溃
        shm_size: 2gb
        # 环境变量
        environment:
            # 将在每天0：25和18：25自动运行一次学习，防止忘记点UID开始学习
            - CRONTIME=25 18,0 * * *
            # 每6小时运行一次
            # - CRONTIME=25 */6 * * *
            # 打开专项答题
            - ZhuanXiang=True
            # 信息推送模式：网页模式
            - Pushmode=6
            # 以下爱参数网页模式不需要，其他模式请根据实际情况修改
            # - "AccessToken={token}"
            # - "Secret={密钥}"
运行 docker-compose up -d 启动容器

