# 内存泄露问题
LeakCanary
Android Studio -> Monitors -> Memory

# 电流问题
三方工具ITest GT Emmagee

# 斐讯自己的手机登录按钮无响应
手机为4.4（sdk为19），应用的theme用了sdk为21的资源

# vivo x9升级解析包错误
路径错误

# 整体anr问题
刷新过多；rxjava加载数据后在onNext中做了比较多的数据库操作；item里面有数据库操作，没有使用异步


# 使用eventbus是出现has no public methods called onEvent
需要保证onEvent不混淆

-keepclassmembers  class com.phicomm.rungroup.im.conversation.ConversationActivity {
     public void onEvent*(**);
}
