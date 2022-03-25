### 1 Docker
1. [安装docker-compose慢](https://blog.csdn.net/huiyanghu/article/details/82253886)
2. [换源](http://testingpai.com/article/1607957866086)
3. - Docker分离模式后台启动 ``docker-compose up -d``
   - 进入某个容器``docker exec -it  CONTAINER_ID  bash``
   - 停止后重新启动 ``restart: always``
   - 停止部分容器 ``docker ps -a`` + ``docker stop 容器ID``
   - 停止所有容器 ``docker stop $(docker ps -aq)``
   - 删除所有容器``docker rm $(docker ps -aq)``
   - 查看日志方法：与Debian不同，不通过命令行
     - 显示部分容器日志 ``docker logs -f <container_ID> --since="2022-02-19"``
     - 显示所有容器日志  ``docker-compose logs``
    - 更新：shut down the services, run ``docker-compose pull``
    - 容器:
      - 删除：docker rm containerID
      - 启动停止的：docker start containerID
      - 停止：docker stop containerID
    - 镜像:
      - 删除：docker rmi imageID (必须先删除与其绑定的容器)
      - 启动与其绑定的容器：docker run imageID
4. - Mysql
    ```docker
    # Use root/example as user/password credentials
      version: '3.1'

      services:

        db:
          image: mysql
          # image: mysql: 5.7
          command: --default-authentication-plugin=mysql_native_password
          # restart: always
          environment:
            MYSQL_ROOT_PASSWORD: root
          ports:
            - 3306:3306
          volumes:
            - data:/var/lib/mysql
        adminer:
          image: adminer
          # restart: always
          ports:
            - 8080:8080

      volumes:
        data:
    ```
  - EMQX

    ```docker
      ---
      version: "4.3.10"
      services:
        emqx:
          image: emqx/emqx
          ports:
            - 1883:1883
            - 8081:8081
            - 8083:8083
            - 8084:8084
            - 8883:8883
            - 18083:18083
    ```

  - qbittorrent
  
    ```docker
    ---
    version: "2.1"
    services:
      qbittorrent:
        image: lscr.io/linuxserver/qbittorrent
        container_name: qbittorrent
        environment:
          - PUID=1000
          - PGID=1000
          - TZ=Europe/London
          - WEBUI_PORT=8090
        volumes:
          - /path/to/appdata/config:/config
          - /path/to/downloads:/downloads
        ports:
          - 6881:6881
          - 6881:6881/udp
          - 8090:8090
        restart: unless-stopped
    ```

    - frpc
    ```docker
    ---
    version: "3.1"
    services:
      frpc:
        image: snowdreamtech/frpc
        container_name: frpc
        volumes:
          - ./frpc/frpc.ini:/etc/frc/frpc.ini
        restart: always
        network_mode: "host"
    ```

### 2 Aliyun
**[阿里云服务器配置](https://help.aliyun.com/document_detail/25475.html?spm=a2c4g.11186623.2.14.81c071afVJYuXn#allowRemoteAccess)**
1. Login:
  - [Chirpstack](https://www.chirpstack.io/application-server/use/login/) 
  - 域名解析: ``chirpstack	A	默认	47.110.36.225``，但必须工信部备案
2. [ECS Linux解决SSH会话连接超时问题](https://help.aliyun.com/document_detail/38034.html)

### 3 Rabbitmq
1. [安装1](https://blog.csdn.net/HoloLens/article/details/80059991): 初始用户只有guest，需要手动创建admin
2. [安装2](https://www.xiaoheidiannao.com/215891.html): docker上一步创建的时候指定的admin用户，请确保该用户有访问 vhost “/”的权限

### 4 Influxdb
1. recreate的时候需要删除configuration文件夹
2. application里的Integration配置如下：
   -  2.x
   -  http://influxdb:8086/api/v2/write
   -  my-org
   -  my-bucket
   -  my-super-secret-auth-token

### 5 Grafana
1. 数据源
   - Name: InfluxDB
   - Query Language: Flux
   - URL: http://influxdb:8086/
   - Organisation: my-org
   - Default Bucket: my-bucket