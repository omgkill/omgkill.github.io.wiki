---
title: "git 使用"
description: ""
tags: ["git",]
date: "2023-07-21"
categories: ["git",]
---


# git 使用

### 远程仓库的使用

- 查看远程仓库

    - git remote
        - 看到origin 这是git给你克隆的仓库服务器的 默认名字
    - git remote -v
        - 会显示名字与url，拉取与推送会独立显示

- 添加远程仓库

    - git remote add <shortname> <url>

- 从远程仓库拉取

    - git fetch [remote-name]
    - fetch 命令会将数据拉去到你的本地仓库，它并不会自动合并或修改你当前的工作。当准备好时你必须手动将其合并入你的工作

- git clone

    - 命令会自动将其添加为远程仓库
    - 并默认以‘origin’ 为简写
    - git fetch origin 会抓取克隆（或上次抓取）后新推送的所有工作
    - 会自动设置本地master分支跟踪克隆的远程仓库的master分支

- git pull

    - 自动抓取然后合并远程分支到当前分支

- fetch 与pull区别

  **git fetch**：从远程获取最新版本到本地，但不会自动 merge，用于从远程跟踪分支下载和查看其他人完成的最新提交，但不将这些提交合并到本地存储库中。它从远程存储库中获取更改并将其存储在本地存储库中。

  **git pull**：从远程获取最新版本并 merge 到本地，它会自动将提交合并到您的本地存储库中，而无需查看提交。

  参考：https://worktile.com/kb/ask/22877.html

- 查看分支

    - `git branch -a`

- ***\*rebase和merge区别\****

  参考：https://baijiahao.baidu.com/s?id=1726894961804450124&wfr=spider&for=pc

  [git IDEA的分支合并时的冲突问题总结，merge和rebase的区别_rebase和merge的区别_YHJ的博客-CSDN博客](https://blog.csdn.net/weixin_40918067/article/details/116834268)

- 撤回

    - 在当前分支，打开终端，执行命令回退 `git reset --hard commit_id`。

- 推送到远程仓库

    - git push origin master
    - 如果远程仓库与本地有冲突，可以先把master拉取下来合并，解决完冲突，再推送

- 查看远程仓库

    - git remote show [remote-name]
    - 实例：git remote show origin

- 本地远程仓库的重命名

    - git remote rename [原名字] [新名字]
    - git remote rename pb paul
    - git remote 查看本地简称是否修改

- 本地远程仓库的删除

    - git remote rm paul

### 打标签

- 列出标签
    - git tag
- 搜索查找
    - git tag -l  ’v1.8.5*‘
- 标签类型
    - 轻量标签
        - 很像一个不会改变的分支-它知识一个特定提交的引用
    - 附注标签
        - 时存储再git数据库中的一个完整对象，他们可以被校验的：其中包括打标签者的名字、电子邮件地址、日期时间；还有一个标签信息；并且可以使用GUN Privacy Guard(GPG)签名与验证
- 创建附注标签
    - git tag -a v1.4 -m ‘my version 1.4’
    - -m 选项指定一个将会存储再标签中的信息
    - git show v1.4 查看提交信息
- 创建轻量标签
    - git tag v1.4
- 后期打标签
    - 可以对过去的提交打标签
    - 查看log， git log —pretty=online
    - git tag -a v1.2 [校验和，也就是commentId]
- 共享标签
    - 默认情况下，git push 命令不会传送标签到远程仓库服务器上
    - git push origin [tagname]
    - 一次性推送很多标签
        - git push origin -- tags
- 检出标签
    - git checkout -b [branchname] [tagname]7887
    - 示例：git checkout -b version2 v2.0.0
- Git 别名
    - git config --global [alias.co](http://alias.co) checkout
    - git config —global [alias.ci](http://alias.ci) commit
    - 当输入git commit时，只需要输入git ci
    - 为解决取消暂存文件的易用性问题，可以向Git添加自己的取消暂存别名：
        - git config —global alias.unstage ‘reset HEAD —’
        - 这会使下面的两个命令等价：
            - git unstage fileA
            - git reset HEAD — fileA
    - 如果想要执行外部命令，需要在命令前面加入！符号
        - git config —global alias.visual ‘!gitk’
- Git 分支
    - 查看各个分支当前所指的对象
        - git log —oneline —decorate
    - 切换分支
        - git checkout testing
    - 查看分叉历史
        - git log —oneline —decorate —graph -all
- 分支的新建和合并
    - 现在有个bug，需要修复。流程如下
    - 创建issue分支
        - git checkout - b iss53
    - 提交了修复代码
    - 线上有个紧急问题
    - git checkout master
    - git checkout - b hotfix
    - 修改提交
    - 运行测试
    - git checkout master
    - git merge hotfix
        - fast-forward ，由于当前master分支所指向的提交是你当前提交的直接上游，所以git只是简单的将指针向前移动。
    - git branch -d hotfix
    - git checkout iss53
    - 如果想要hotfix的修改，可以git merge master

### 分支管理

- 获取当前分支列表
    - git branch
    - *代表现在检出的那一个分支
- 查看每一个分支最后的提交
    - git branch -v
- 查看哪些分支已经合并到当前分支
    - git branch —merged
- 删除分支
    - git branch -d
    - 强制删除 git branch -D
- 查看所有包含未合并工作的分支
    - git branch —no-merged

### 分支开发工作流程

- 显示的获取远程引用的完整列表
    - git ls-remote
    - git remote show [仓库名] 获得远程分支的更多信息
- 创建分支
    - 正常的：git checkout -b [branch] [remotename]/[branch]
    - 快捷方式：git checkout —track origin/serverfix
- 修改上游分支
    - git branch -u origin/serverfix
- 查看设置的所有跟踪分支
    - git branch -vv
- 更新仓库数据
    - git fetch —all
- 删除远程分支
    - git push origin —delete serverfix

### 合并

- merge 与 rebase，这两种整合方法的最终结果没有任何区别，但是rebase使得提交历史中更加整洁。你在查看一个经过rebase的分支历史记录时会发现，尽管实际的开发工作时并行的，但它们看上去就像时先后串行的一样，提交历史是一条直线没有分叉
- 无论通过rebase还是第三方合并，整合的最终结果所指向的快照始终时一样的，只不过提交历史不同罢了。rebase是将一系列提交按照原有次序依次应用到另一分支上，而合并是最终结果合在一起。
- 有趣的rebase 例子
    - 创建分支server，提交C3,C4
    - 从C3创建特性分支client，提交C8,C9
    - 回到server分支，提交C10
    - 假设你希望将client中的修改合并到主分支并发布，但暂时并不想合并server中的修改，因为它们还需要经过更全面的测试
        - git rebase —onto master server client
            - 这个意思是，把client与server的共同祖先合并
        - git checkout master
        - git merge client
    - server也合并master
        - git rebase master server
- rebase的风险
    - 不要对在你的仓库外有副本的分支执行rebase
- 如果别人，push后，又 重新rebase，需要使用这个命令
    - git pull —rebase
    - 相当于：git fetch , git rebase master
- 总的原则，只对尚未推送或分享给别人的本地修改执行rebase操作清理历史，从不对已推送至别处的提交执行rebase操作，这样，你才能享受到两种方式带来的便利

### 提交准则

- 空白错误检查
    - git diff —check
- 暂存文件
    - git add —patch
- 优质提交信息的习惯会使Git的使用与协作容易的多

### 向一个项目贡献

- 带上-u 参数其实就相当于记录了push到远端分支的默认值，这样当下次我们还想要继续push的这个远端分支的时候推送命令就可以简写成git push即可。
    - git push -u origin featureA
    - -u 是 —set-upstream的简写，该标记为之后轻松地推送和拉去配置分支
- 推送远程分支,featureB是本地分支，featureBee是远程分支
    - git push -u origin featureB:featureBee
- 日志过滤器，要i求Git只显示所有在后面分支，但不在前面分支的提交列表
    - git log  issue54..origin/master
    - 另一个例子：git log featureA..origin/featureA
    - 没有合并日志git log —no-merge issue54..origin/master

### 派生的公开项目

- 合并修改
    - 先把目标克隆到本地
    - 提交修改
    - github上，fork目标项目到自己账号下
    - 添加自己的远程仓库地址，git remote add myfork (url)
    - git push -u myfork featureA
    - 发送拉去请求
- —squash
    - 选项接受被合并的分支上的所有工作，并将其压缩至一个变更集，是仓库变成一个真正的合并的状态，而不会真的生成一个合并提交
- —no-commit
    - 选项在默认合并过程中可以用来延迟生成合并提交

### 维护项目

- 应用邮件补丁
    - 使用apply命令应用补丁
        - git apply /temp/patch-ruby-client.patch
        - git apply 与 patch -p1 命令来应用补丁几乎是等效的，但这种方式更严格。
        - git apply命令采用了一种“全部应用，否则全部撤销”
        - 可以使用git apply 来检查补丁是否可以顺利应用
            - git apply —check xxx.patch
    - 使用am命令应用补丁
    - 找到分支的共同祖先
        - git merge-base contrib master
    - git diff master..contrib
        - 该命令仅会显示自当前特性分支与master分支的共同祖先起，该分支中的工作。
    - 另一种将引入的工作转移到其他分支的方法是拣选。
        - git cherry-pick [git commit id]
    - 为发布打标签
        - git tag -s v1.5 -m ‘my signed 1.5 tag’
    - 快照归档
        - git archive master —prefix=’project/’ | gzip > ‘git describe master’.tar.gz
    - 制作提交简报
        - git shortlog —no-merges mater —not v1.0.1