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
wget https://download.jetbrains.8686c.com/cpp/CLion-2016.2.2.tar.gz // 下载资源

# 查找文件
find . -name *.txt


#快捷方式路径
/usr/share/applications/

# ssh远程登陆
ssh name@remoteserver -p 2222
sudo scp -p 22322 rdadmin@172.16.99.189:/home/rdadmin/bin/repo .

# 截长图
使用Firefox(ubuntu自带浏览器)
shift+F2
打开dev控制台
输入下面的指令来截取整个网页
screenshot fileName --fullpage
