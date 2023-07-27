---
title: "windows子系统linux命令使用"
description: ""
tags: ["windows", "linux", "wsl",]
date: "2021-06-16"
categories: ["windows",]
---


1. 在cmd中执行linux命令
   wsl linux命令
   参考文章：https://docs.microsoft.com/zh-cn/windows/wsl/interop
2. cmd进入`ubuntu`
   bash
3. bash命令利用管道实现，执行命令
   run.bat文件

   ```bash
   @echo off
   echo sh redis.sh | bash
   ```

   redis.sh文件

   ```bash
   #!/bin/bash 
   echo 123456 | sudo -S service redis-server start   
   ```

