# 签名命令
java -jar signapk.jar platform.x509.pem platform.pk8 PhicommAfterSales.apk out.apk


# 工厂模式
*#88#8  工厂模式
*#06#  imei meid号查询


# log打印
$ adb shell ps | grep phicare
u0_a108   20364 380   945540 87392 SyS_epoll_ 00000000 S com.phicomm.phicare
$ adb logcat | grep 20364
08-22 18:26:44.112  2521  4597 I ActivityManager: Start proc 20364:com.phicomm.phicare/u0a108 for activity com.phicomm.phicare/.ui.me.SplashActivity

#apk安装过程分析
http://blog.csdn.net/mnorst/article/details/38727799

classloader分析

# 反编译
http://blog.csdn.net/u014763302/article/details/51591159

https://www.cnblogs.com/andy-loong/p/6800368.html


# apk
apk 打包  安装  运行

# 可kill java相关进程，用户释放Android Studio所有资源
sudo pkill java

# gradle 命令
./gradlew build upload // 编译 上传

# 查询gradle依赖关系
./../gradlew dependencies
./gradlew -q :IM:dependencies --configuration releaseRuntimeClasspath

# 编译并上传
./gradlew :PhiHibeaver:build :PhiHibeaver:uploadArchives

# 清除Android相关进程
sudo pkill java

# Android栈查看 
adb shell dumpsys activity
