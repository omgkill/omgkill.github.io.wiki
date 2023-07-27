---
title: "Docker 跨主机容器间网络通信"
date: 2023-01-01
tags: ["docker", "网络"]
categories: ["docker"]
author: "啊沉"
---

#Docker 跨主机容器通信实践

1. DockerOverlay网络
   - Overlay是一种覆盖在主机上的虚拟网络，我理解的overlay他需要借助插件或工具完成对数据的保存和转发。我们这里使用etcd来完成overlay的跨主机容器通信
2. 本文以两台机器为例，ip分配是 10.0.3.2 与 10.0.3.21
3. 检查两台机器hostname是否不同，如果相同需要修改。不然无法联通
4. 两台机器安装docker
   - yum install -y docker
5. 修改docker配置,指定外部存储使用etcd，/etc/docker/daemon.json 加如下数据
   - 主机10.0.3.2
     - "cluster-store":"etcd://10.0.3.2:2379","cluster-advertise":"10.0.3.2:2375"
   - 主机10.0.3.21
     - "cluster-store":"etcd://10.0.3.21:2379","cluster-advertise":"10.0.3.21:2375"
6. 重启docker
   - systemctl daemon-reload
   - systemctl restart docker
7. 启动etcd
   - 主机10.0.3.2, etcd节点名为node1
     ```commandline
      docker run -d --name etcd --rm \
      --publish 2379:2379 \
      --publish 2380:2380 \
      --env ALLOW_NONE_AUTHENTICATION=yes \
      --env ETCD_NAME=node1 \
      --env ETCD_LISTEN_PEER_URLS=http://0.0.0.0:2380 \
      --env ETCD_ADVERTISE_CLIENT_URLS=http://10.0.3.2:2379 \
      --env ETCD_LISTEN_CLIENT_URLS=http://0.0.0.0:2379 \
      --env ETCD_INITIAL_ADVERTISE_PEER_URLS=http://10.0.3.2:2380 \
      --env ETCD_INITIAL_CLUSTER_TOKEN=etcd-cluster \
      --env ETCD_INITIAL_CLUSTER=node1=http://10.0.3.2:2380,node2=http://10.0.3.21:2380 \
      --env ETCD_INITIAL_CLUSTER_STATE=new \
      bitnami/etcd:3.5.3 etcd --enable-v2
     ```
   - 主机10.0.3.21, etcd节点名为node1
     ```commandline
     docker run -d --name etcd --rm \
     --publish 2379:2379 \
     --publish 2380:2380 \
     --env ALLOW_NONE_AUTHENTICATION=yes \
     --env ETCD_NAME=node2 \
     --env ETCD_LISTEN_PEER_URLS=http://0.0.0.0:2380 \
     --env ETCD_ADVERTISE_CLIENT_URLS=http://10.0.3.21:2379 \
     --env ETCD_LISTEN_CLIENT_URLS=http://0.0.0.0:2379 \
     --env ETCD_INITIAL_ADVERTISE_PEER_URLS=http://10.0.3.21:2380 \
     --env ETCD_INITIAL_CLUSTER_TOKEN=etcd-cluster \
     --env ETCD_INITIAL_CLUSTER=node1=http://10.0.3.2:2380,node2=http://10.0.3.21:2380 \
     --env ETCD_INITIAL_CLUSTER_STATE=new \
     bitnami/etcd:3.5.3 etcd --enable-v2
     ```
8. 查看etcd node
   ```commandline
   [root@ams2-10 ~]# docker exec -it etcd etcdctl member list
   796e13f38b3a972b, started, node2, http://10.0.3.21:2380, http://10.0.3.21:2379, false
   ff63796d3826f6b6, started, node1, http://10.0.3.2:2380, http://10.0.3.2:2379, false
   ```
9. 创建overlay network
   - 主机10.0.3.2
   
     ```shell
         [root@ams2-10 SFS2X]# docker  network  create -d  overlay etcdnet
         f2c12e0259409c0f11c9c4a4a585753d46a80ac60c336625fd48e5322be9084e
     ```
     
      - 查看网络，发现多了刚刚创建的etcdnet.而且scope是global的
      ```commandline
          [root@ams2-10 SFS2X]# docker network ls 
          NETWORK ID          NAME                DRIVER              SCOPE
          f406ad6eb59c        bridge              bridge              local
          f2c12e025940        etcdnet             overlay             global
          097d3b78ec65        host                host                local
          02d4e89d5af5        none                null                local
      ```
      - 我们inspect下etcdnet信息
      ```shell
          [root@ams2-10 SFS2X]# docker network inspect etcdnet
            [
                {
                    "Name": "etcdnet",
                    "Id": "f2c12e0259409c0f11c9c4a4a585753d46a80ac60c336625fd48e5322be9084e",
                    "Created": "2022-04-18T14:18:10.96517192Z",
                    "Scope": "global",
                    "Driver": "overlay",
                    "EnableIPv6": false,
                    "IPAM": {
                        "Driver": "default",
                        "Options": {},
                        "Config": [
                            {
                                "Subnet": "10.0.0.0/24",
                                "Gateway": "10.0.0.1"
                            }
                        ]
                    },
                    "Internal": false,
                    "Attachable": false,
                    "Containers": {},
                    "Options": {},
                    "Labels": {}
                }
            ]
     ```
     
   - 主机10.0.3.21
     - 查看网络，发现也有etcdnet了，也就是说一个主机创建，同集群下的主机都会自动创建
     ```commandline
        [root@ams2-10 ~]# docker network ls
        NETWORK ID          NAME                DRIVER              SCOPE
        3ed479747a1e        bridge              bridge              local
        f2c12e025940        etcdnet             overlay             global
        4097f7659809        host                host                local
        e72e71890e1a        none                null                local 
        ```
     
10. 开启一个redis服务
    - 主机 10.0.3.2
       ```shell
        [root@ams2-10 SFS2X]# docker run -d --rm --name redis1 -h redis1 --net etcdnet 10.0.3.2:5001/base_redis
        8769e01b7003bb42edf226c812405a2e955fb0e16fae0752c37a703efdcc2135
       ```
    - 主机10.0.3.21
      - 尝试也创建一个docker name为redis1的容器.
      ```shell
        [root@ams2-10 ~]# docker run -d --rm --name redis1 -h redis1 --net etcdnet 10.0.3.2:5001/base_redis
        9499adbbce469022ec1bef41415d58398fa79bc1a155316a07182f0278657a4d
        /usr/bin/docker-current: Error response from daemon: service endpoint with name redis1 already exists.
      ```
      - 报错了，也就是不能创建相同name的容器。我们起一个name为redis2的容器
      ```shell
        [root@ams2-10 ~]# docker run -d --rm --name redis2 -h redis2 --net etcdnet 10.0.3.2:5001/base_redis
        fea93e725e69f01ffa2e5431d470e230aa8496d8a9106a10ea738c0ff411e340
      ```
11. 查看网络信息
    - 主机 10.0.3.2
      - 运行docker network ls，多了一个docker_gwbridge，看下这个网络容器的详情信息
           ```shell
            [root@ams2-10 SFS2X]# docker inspect docker_gwbridge
            [
                {
                    "Name": "docker_gwbridge",
                    "Id": "d56f9aef3da6f93cc2749efcdace3265bb29150f145041e4d736e3928fd4e363",
                    "Created": "2022-04-18T14:34:44.715406625Z",
                    "Scope": "local",
                    "Driver": "bridge",
                    "EnableIPv6": false,
                    "IPAM": {
                        "Driver": "default",
                        "Options": null,
                        "Config": [
                            {
                                "Subnet": "172.18.0.0/16",
                                "Gateway": "172.18.0.1"
                            }
                        ]
                    },
                    "Internal": false,
                    "Attachable": false,
                    "Containers": {
                        "d0ffff5fdc19975d8930e25438b1e03f7a960f5387dc5a577e02c89809be0d62": {
                            "Name": "gateway_d0ffff5fdc19",
                            "EndpointID": "e90ebc5c48f17d5e64bdcf442173617d0b35ed81af33a901a3ae8a75a7d11a55",
                            "MacAddress": "02:42:ac:12:00:02",
                            "IPv4Address": "172.18.0.2/16",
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

          ```
      - 我们再看下 etcdnet详情, 可以看到给两个容器分配了ip
          ```shell
            [root@ams2-10 SFS2X]# docker network inspect etcdnet
            [
                {
                    "Name": "etcdnet",
                    "Id": "f2c12e0259409c0f11c9c4a4a585753d46a80ac60c336625fd48e5322be9084e",
                    "Created": "2022-04-18T14:18:10.96517192Z",
                    "Scope": "global",
                    "Driver": "overlay",
                    "EnableIPv6": false,
                    "IPAM": {
                        "Driver": "default",
                        "Options": {},
                        "Config": [
                            {
                                "Subnet": "10.0.0.0/24",
                                "Gateway": "10.0.0.1"
                            }
                        ]
                    },
                    "Internal": false,
                    "Attachable": false,
                    "Containers": {
                        "d0ffff5fdc19975d8930e25438b1e03f7a960f5387dc5a577e02c89809be0d62": {
                            "Name": "redis1",
                            "EndpointID": "fbc06b25b76eb1e4475582f0eeb51d509ca72f070891140ab482d0f54a140601",
                            "MacAddress": "02:42:0a:00:00:02",
                            "IPv4Address": "10.0.0.2/24",
                            "IPv6Address": ""
                        },
                        "ep-69ecc615e82eeddbd03cd27006130607e2440d2e1025978c00267c1ba2f7544b": {
                            "Name": "redis2",
                            "EndpointID": "69ecc615e82eeddbd03cd27006130607e2440d2e1025978c00267c1ba2f7544b",
                            "MacAddress": "02:42:0a:00:00:03",
                            "IPv4Address": "10.0.0.3/24",
                            "IPv6Address": ""
                        }
                    },
                    "Options": {},
                    "Labels": {}
                }
            ]
          ```
      - 进入redis1容器，ifconfig看下一下
          ```shell
            [root@ams2-10 SFS2X]# docker exec -it redis1 yum install -y net-tools.x86_64
            [root@ams2-10 SFS2X]# docker exec -it redis1 ifconfig
            eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1450
                    inet 10.0.0.2  netmask 255.255.255.0  broadcast 0.0.0.0
                    inet6 fe80::42:aff:fe00:2  prefixlen 64  scopeid 0x20<link>
                    ether 02:42:0a:00:00:02  txqueuelen 0  (Ethernet)
                    RX packets 13  bytes 1034 (1.0 KiB)
                    RX errors 0  dropped 0  overruns 0  frame 0
                    TX packets 11  bytes 894 (894.0 B)
                    TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

            eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
                    inet 172.18.0.2  netmask 255.255.0.0  broadcast 0.0.0.0
                    inet6 fe80::42:acff:fe12:2  prefixlen 64  scopeid 0x20<link>
                    ether 02:42:ac:12:00:02  txqueuelen 0  (Ethernet)
                    RX packets 7138  bytes 16361245 (15.6 MiB)
                    RX errors 0  dropped 0  overruns 0  frame 0
                    TX packets 7125  bytes 387572 (378.4 KiB)
                    TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

            lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
                    inet 127.0.0.1  netmask 255.0.0.0
                    inet6 ::1  prefixlen 128  scopeid 0x10<host>
                    loop  txqueuelen 1000  (Local Loopback)
                    RX packets 56  bytes 4827 (4.7 KiB)
                    RX errors 0  dropped 0  overruns 0  frame 0
                    TX packets 56  bytes 4827 (4.7 KiB)
                    TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

            [root@ams2-10 SFS2X]#
          ```
12. 测试是否ping通
    - 主机10.0.3.2
    - 我们ping一下redis2 的ip 和容器名，发现都可以ping通
        ```shell
           [root@ams2-10 SFS2X]# docker exec -it redis1 ping -c 5 redis2
            PING redis2 (10.0.0.3) 56(84) bytes of data.
            64 bytes from redis2.etcdnet (10.0.0.3): icmp_seq=1 ttl=64 time=0.325 ms
            64 bytes from redis2.etcdnet (10.0.0.3): icmp_seq=2 ttl=64 time=0.557 ms
            64 bytes from redis2.etcdnet (10.0.0.3): icmp_seq=3 ttl=64 time=0.446 ms
            64 bytes from redis2.etcdnet (10.0.0.3): icmp_seq=4 ttl=64 time=0.430 ms
            64 bytes from redis2.etcdnet (10.0.0.3): icmp_seq=5 ttl=64 time=0.578 ms
            --- redis2 ping statistics ---
            5 packets transmitted, 5 received, 0% packet loss, time 3999ms
            rtt min/avg/max/mdev = 0.325/0.467/0.578/0.093 ms
        ```
    - 尝试连接redis2的服务，看到没问题
        ```shell
            # 可以正常链接
            [root@ams2-10 SFS2X]# docker exec -it redis1 /home/elex/redis/bin/redis-cli -h redis2 set m1 dd
            OK
            [root@ams2-10 SFS2X]# docker exec -it redis1 /home/elex/redis/bin/redis-cli -h redis2 get m1
            "dd"
        ``` 
    - 主机10.0.3.21，
      - redis2 同样可以通过ip和容器名 ping通


ps
 - 查看etcd版本号
   - curl http://10.0.3.2:2379/versoin
 - 