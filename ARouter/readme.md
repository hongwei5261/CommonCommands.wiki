###说明
.pos文件在https://www.processon.com导入使用

##源码解读

###一.源代码结构
模块|描述
---|---
app|应用程序module
arouter-annotation|注解module
arouter-api|接口sdk
arouter-compiler|编译module，
arouter-register|
module-java|java测试module
module-kotlin|kotlin测试module

###二.初始化流程
1.应用启动初始化ARouter
2.调用LogisticsCenter具体初始化，判断应用是否是新的版本
3.是新的版本
加载当前应用dex，并获取以com.alibaba.android.arouter.routes开头的类名，临时存在Set routerMap中
将routerMap保存至SharedPreferences
将最新版本号保存至SharedPreferences
4.不是新的版本
从SharedPreferences中获取routerMap
5.遍历routerMap
- com.alibaba.android.arouter.routes.ARouter\$\$Root开始的类暂存至Warehouse.groupsIndex,Warehouse.groupsIndex暂存所有实现IRouteGroup类集（在调用过程中Warehouse.routes会将IRouteGroup包含的map加入其中）
- com.alibaba.android.arouter.routes.ARouter\$\$Interceptors开始的类暂存至Warehouse.interceptorsIndex，Warehouse.interceptorsIndex暂存所有实现IInterceptor并注解的class
- com.alibaba.android.arouter.routes.ARouter\$\$Providers开始的类暂存至Warehouse.providersIndex，Warehouse.providersIndex暂存所有实现IProvider并注解的class

###三.Activity调用流程
1.根据注解，使用apt生成对应java文件，主页包括四类文件
- ARouter\$\$ProvidersXXX.java
- ARouter\$\$InterceptorsXXX.java
- ARouter\$\$RootXXX.java
- ARouter\$\$GroupXXX.java
2.构造对象
3.新建Postcard对象
4.调用启动开始
5.执行处理函数
6.判断Warehouse.routes是否包含当前需要的对象
不包含
将IRouteGroup包含的map加入Warehouse.routes中
递归调用本函数
7.包含
设置Postcard属性值，只有包含类型和目标类
8.执行函数
9.新建Intent类，并设置属性
10.跳转执行



