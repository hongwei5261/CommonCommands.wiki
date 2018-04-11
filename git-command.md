# 1.git安装
# 2.生成key
> ssh-keygen -t rsa 一路回车。.ssh/目录下生成一对公私钥。
id_rsa.pub内容copy到http://172.16.99.44:8080/#/settings/ssh-keys，github拷贝到https://github.com/settings/keys
# 3.配置用户名和邮箱
$ git config --global user.email "email@xxx.com"

$ git config --global user.name "username"

# 4.常用命令
**克隆命令**
git clone https://github.com/hongwei5261/CommonCommands.wiki.git

**提交命令**
git add . 或者 git add xxx.java
git commit （跳转的添加提交记录的页面）或者git commit -m "init xxx" 直接提交
git push origin master 有些情况是git push origin HEAD:refs/for/master

**暂存修改**
git stash save -a "message"  将当前修改暂存
对应命令git stash pop或者git stash pop stash@{x},x出现使用git stash list

# merge
git merge dev // 将dev分支合并到当前分支

# git 模板
git config --global commit.template /home/weihong/doc/template/phicomm-template


**回退命令**
