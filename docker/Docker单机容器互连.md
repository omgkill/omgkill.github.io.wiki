---
title: "Docker单机容器互连"
date: "2022-10-15"
lastmod: 2023-03-07T16:01:23+08:00
draft: false
tags: ["docker", "网络"]
categories: ["docker"]
author: "啊沉"

---

1. 安装docker
   - yum install -y docker
2. 创建网络
   - docker network create test_net
3. 创建redis1
   - docker run -d --rm --name redis1 -h redis1 --net test_net 10.0.3.2:5001/base_redis
   
4. 创建redis2
   - docker run -d --rm --name redis2 -h redis2 --net test_net 10.0.3.2:5001/base_redis
5. 测试
   - docker exec -it redis1 ping -c 3 redis2