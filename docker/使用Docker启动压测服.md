---
title: "使用Docker启动压测服"
date: 2023-01-01T16:01:23+08:00
lastmod: 2023-03-07T16:01:23+08:00
draft: true
tags: ["docker", "nexus3","jenkins","压测"]
categories: ["docker"]
author: "啊沉"

---

1. gm服部署nexus3，这个用于docker image 仓库。
   - 参考：http://confluence.super-chameleon.com:8093/pages/viewpage.action?pageId=75479441
2. gm服部署jenkins
   - 参考：http://confluence.super-chameleon.com:8093/pages/viewpage.action?pageId=75479445
   - 需要安装docker plugin
     - 插件管理中安装Docker, 系统管理->插件管理-> 可选插件->搜索docker
     - 配置docker镜像仓库地址和密钥，路径：系统管理->系统配置-> Declarative Pipeline (Docker)
       ![img_7.png](https://raw.githubusercontent.com/omgkill/image/main/wiki/doc/img_7.png)
   - 安装gradle plugin
     - 配置gradle，名字：gradle564，版本：Gradle 5.6.4，路径：系统管理->全局工具配置-> Gradle
       ![img_8.png](https://raw.githubusercontent.com/omgkill/image/main/wiki/doc/img_8.png)
3. jenkins配置
   - 参考：http://confluence.super-chameleon.com:8093/pages/viewpage.action?pageId=96209340
4. 构建ams2-base 和 ams2-ds
5. svn checkout 脚本
   - svn地址：http://svn.super-chameleon.com:8822/svn/AMS_TD/Source/trunk/Server/Tools/Ops/ds/deploy_stressing
6. 进入deploy_stressing文件夹
7. 执行脚本， 默认启动8001服
   - python deploy_stressing_server.py -g <game服内网ip> -d <mysql与clusterRedis服内网ip> -n <docker镜像仓库所在服内网ip>
8. 如果要重启game服，要多加一个参数：-r
    - python deploy_stressing_server.py -g <game服内网ip> -d <mysql与clusterRedis服内网ip> -n <docker镜像仓库所在服内网ip> -r true
9. 脚本支持重复执行，如果脚本中途执行失败，可以重复执行
10. docker储存到宿主机的数据
    - mysql的数据存储地址，在宿主机的:/home/docker/docker/volume/stress_db_mysql
    - redis的数据存储地址，在宿主机：/home/docker/docker/volume/stress_db_redis
    - game log的数据存储地址，在宿主机：/home/docker/docker/volume/stress_game_log
11. 示例
    - python .\deploy_stressing_server.py -g 10.0.3.203 -d 10.0.3.21 -n 10.0.3.2
    

##脚本说明
1. 脚本需要两台服务器。 一个台部署game与local redis，一台部署mysql与cluster redis
2. 两台机器容器如何互联，参考：http://confluence.super-chameleon.com:8093/pages/viewpage.action?pageId=96209514
3. 如果要删除所有docker数据，执行一下命令
   - yum remove -y docker*




##报错解决
```shell
报错解决

[root@server2002 home]# docker network rm  docker_gwbridge
Error response from daemon: network docker_gwbridge has active endpoints




[root@server2002 home]# docker network inspect docker_gwbridge
[
    {
        "Name": "docker_gwbridge",
        "Id": "0eecc7be54a618d305be26b9081998437529e5dace05c71b538da63611509cc3",
        "Created": "2022-04-24T07:35:29.709419174Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.19.0.0/16",
                    "Gateway": "172.19.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Containers": {
            "f32013a3de270374e0baf8e030e7182f0a75024a796b2459e703f15deeb48725": {
                "Name": "gateway_f32013a3de27",
                "EndpointID": "376c39efa00c1cd178d27f5daec7ffcb0ed06f71db8e15bab66834bb438342a2",
                "MacAddress": "02:42:ac:13:00:02",
                "IPv4Address": "172.19.0.2/16",
                "IPv6Address": ""
            }
        },
        "Options": {
            "com.docker.network.bridge.enable_icc": "false",
            "com.docker.network.bridge.enable_ip_masquerade": "true",
            "com.docker.network.bridge.name": "docker_gwbridge"
        },
        "Labels": {}
    }
]

docker network disconnect -f docker_gwbridge   gateway_def4bf4c78ab

docker network rm docker_gwbridge
```