---
title: "创建wiki.js"
description: "windows11 WSL2 如何搭建wifi.js"
published: true
date: 2023-07-02T03:41:16.389Z
tags: ["wiki", "blob"]
editor: "markdown"
dateCreated: 2023-07-01T12:34:48.432Z
---

# 部署WIKI.js
- wiki的介绍地址
	- https://sspai.com/post/78945
- wiki 的docker compose文件,文件名：docker-compose.yml
	```
  	version: "3"
    services:

      db:
        image: postgres:11-alpine
        environment:
          POSTGRES_DB: wiki
          POSTGRES_PASSWORD: wikijsrocks
          POSTGRES_USER: wikijs
        logging:
          driver: "none"
        restart: unless-stopped
        volumes:
          - db-data:/var/lib/postgresql/data

      wiki:
        image: ghcr.io/requarks/wiki:2
        depends_on:
          - db
        environment:
          DB_TYPE: postgres
          DB_HOST: db
          DB_PORT: 5432
          DB_USER: wikijs
          DB_PASS: wikijsrocks
          DB_NAME: wiki
        restart: unless-stopped
        ports:
          - "80:3000"

    volumes:
      db-data:
  ```
- 安装docker
	- yum install -y docker
- 安装docker compose
	- curl -L https://github.com/docker/compose/releases/download/1.23.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
  - chmod +x /usr/local/bin/docker-compose
  - curl -L https://raw.githubusercontent.com/docker/compose/1.29.1/contrib/completion/bash/docker-compose > /etc/bash_completion.d/docker-compose
- 存储选择git
  - 需要去docker里生成ssh key
  - 选择ssh类型的github 仓库地址


- 报错1:Cannot connect to the Docker daemon at unix:///var/run/docker.sock
	- mv /usr/bin/systemctl /usr/bin/systemctl.old
  - curl https://raw.githubusercontent.com/gdraheim/docker-systemctl-replacement/master/files/docker/systemctl.py > /usr/bin/systemctl
  - chmod +x /usr/bin/systemctl
  - 在cmd下， wsl --shutdown
  - 在cmd下， wsl
- 启动服务
	- service docker start
  - docker-compose up -d
- 报错2:wsl Cannot start service db: oci runtime error: systemd cgroup flag passed, but systemd support for mana
```
I just performed the following steps, and it appears that the error has disappeared. FYI.

Re-enable Hyper-V and restart the computer.
Edit (or create) the file /etc/wsl.conf in WSL, and add the follow lines:
[boot]
systemd=true
Run wsl --shutdown as an administrator in PowerShell to close the WSL instance, and then restart WSL.
After logging back into WSL, I found that the systemctl command could be used properly and the error had disappeared. At the moment, my Docker seems to be running well.
```
	- 参考：https://github.com/microsoft/WSL/issues/9868