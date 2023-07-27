---
title: "使用docker启动测试服"
description: ""
date: "2022-01-01"
draft: true
tags: ["docker"]
categories: ["docker","index"]
---

1. 申请端口
   - check out svn文档，svn地址：http://svn.super-chameleon.com:8822/svn/AMS_TD/Source/trunk/Server/Tools/Ops/ds/port.xlsx
   - 填写自己的名字和端口（端口从10000开始，依次增加，不要重复），提交svn
2. 下载脚本
   - 脚本地址：http://svn.super-chameleon.com:8822/svn/AMS_TD/Source/trunk/Server/Tools/Ops/ds/deploy_docker_game.sh
3. 执行脚本
   - ./deploy_docker_game.sh -p 端口 -s 服id -n 容器名
   - 端口
     - 端口就是上面申请的端口
   - 服id
     - 这个服id有两个选项，一个是自己的服id，一个是共通使用一个服id
     - 如果是开发，可以使用自己的服id
     - 如果是运营，可以使用共通的服id。共通服id:9000
   - 容器名
     - 这个最好是使用者的名字，以后好区分
4. 一个额外参数 -b，mysql 参数 INNODB_BUFFER_POOL_SIZE， 单位是M,不填默认值是128M
   示例：./deploy_docker_game.sh -p 10000 -s 11 -n name -b 6144
5. 脚本执行，会有log显示
   - 看到deploy success说明部署成功
6. tips
   - docker 目前只支持linux
   - 可以在10.0.3.2服测试/home/ams2/ds

如何操作容器 

通过管理界面操作
   - http://10.0.3.2:9000/#!/home

或者通过命令行操作容器
1. 查看当前机器有哪些容器
   - docker ps 
   - 或者 docker container ls
2. 运行容器(这个需要谷歌一下，命令参数比较多)
   - docker run -d 容器名
3. 进入容器
   - docker exec -it 容器名 bash
4. 退出容器
   - exit
5. 关闭容器
   - docker stop 容器名
6. 开启容器
   - docker start 容器名
   - 但是这个不会启动服务，最好的方式是删除容器，然后使用docker run
7. 删除容器
   - docker rm 容器名
   - 强制删除
   - docker rm -f 容器名
8. 查看容器日志
   - docker logs 容器名
   - docker logs -f 容器名
9. 容器内ams2部署地址
   - /home/ams2_deploy
10. 容器内Mysql地址
    - /home/elex/mysql
11. 容器内Cluster Redis 地址 
    - /home/elex/redis