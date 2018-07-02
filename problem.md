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

# RelativeLayout或者ConstraintLayout资源找不到问题

``` java
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
   // 第一个 
    <TextView
        android:id="@+id/text1"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:paddingBottom="1dp"
        app:layout_constraintTop_toTopOf="parent"
        tools:text="11111" />
   // 第二个 
    <TextView
        android:id="@+id/text3"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_marginTop="8dp"
        android:text="3333"
        app:layout_constraintTop_toBottomOf="@+id/text2" />
    // 第三个
    <TextView
        android:id="@+id/text2"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_marginTop="44dp"
        android:text="2222"
        app:layout_constraintTop_toBottomOf="@id/text1" />

</android.support.constraint.ConstraintLayout>
```
在第二个TextView中layout_constraintTop_toBottomOf的值需要写成带有“+”号的资源，否则可能出先找不到资源的情况
在第三个TextView中layout_constraintTop_toBottomOf的值可以省掉“+”号，在它上面已经定义了

# ARouter调试出现类文件找不到
通过Instant Run生成的apk可能不全，特别是使用apt生成过文件的情况下

# Unable to merge dex
1.引用implementation "com.android.support:multidex:1.0.2" 并配置multiDexEnabled true
2.引用包重复

# TabLayout里面TabItem左右默认有一个padding
获取TabItem的父View，对它的父类设置padding
tabView.setPadding(0,0,0,0);

# Arouter在Fragment中不支持startActivityForResult

# RecyclerView复用图片显示错乱问题
public void onViewRecycled(BaseViewHolder holder) {
        ImageView imageView = holder.getView(R.id.conversation_img);
        if (imageView != null) {
            Glide.clear(imageView);
        }
    }


# 通过注解解决友盟统计问题






