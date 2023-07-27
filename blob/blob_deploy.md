---
title: "博客搭建"
description: ""
tags: ["blob"]
date: "2023-07-22"
categories: ["blob"]
---


# 博客搭建

1. 整体的说明（使用 Hugo 搭建博客）：https://www.diguage.com/post/building-blog-with-hugo/

2. 搭建具体流程：

   https://blog.csdn.net/weixin_52473454/article/details/131092259

    1. 安装hugo的时候，安装完，还需要安装extend版本。从hugo github找到extend版本，然后找到hugo.exe，然后用下载的替换

3. 添加搜索：

   https://sobaigu.com/hugo-set-featuer-search.html

    1. 搜索参考：

       https://fasionchan.com/

        1. 我们可以用搜索引擎来搜索呀。这样搜索效果更好

4. 关于博客文档的说明：https://github.com/xianmin/hugo-theme-jane/blob/master/README-zh.md

5. 博客主题参考

    1. https://hugoloveit.com/zh-cn/posts/
    2.

6. hugo中文文档：https://hugocn.netlify.app/about.html

7. 发布 ： hugo --theme=jane --baseURL="https://omgkill.github.io/" --buildDrafts

8. 生成文件 ：hugo --theme=jane --baseURL="https://omgkill.github.io/"

9. (但我没成功执行这个命令，我是克隆的)对与项目中包含submodule， clone下来应该没有submoudle的data。可以执行git submodule update *--init --recursive* 
