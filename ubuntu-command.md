# 代理设置

如果希望apt-get与其它应用程序都可以一直使用http代理，可以这样：
在终端下编辑~/.bashrc文件：　　vim ~/.bashrc
在文件末尾添加如下：
export http_proxy=http://用户名:密码@代理地址:代理端口

如：export http_proxy=http://rdadmin:kaixin.long@172.16.99.189:22322

# 通过修改别名的方式切换python版本
$ alias python='/usr/bin/python3'
$ python --version

# 下载命令
wget 
curl

