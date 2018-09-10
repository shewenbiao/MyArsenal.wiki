开发中遇到的问题和总结

## 1. Can NoticationManager.notify() be called from a worker thread?
从工作线程更新通知是可以接受的，因为通知不会存在于应用程序的进程中，因此您不会直接更新其UI。通知在系统进程中维护，通知的UI通过RemoteViews（[doc](http://developer.android.com/reference/android/widget/RemoteViews.html)）进行更新，RemoteViews允许操作由您自己以外的进程维护的视图层次结构。如果你查看Notification.Builder的[源代码](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/app/Notification.java#L1420)，你会发现它最终构建了一个RemoteViews。

如果您查看RemoteViews的[源代码](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/widget/RemoteViews.java)，您会看到当您操作视图时，它实际上只是创建一个Action（[source](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/widget/RemoteViews.java#L193)）对象并将其添加到要处理的队列中。 Action是一个Parcelable，它最终通过IPC发送到拥有Notification视图的进程，在那里它可以解压缩值并按照指示更新视图......在它自己的UI线程上。

## 2. Android: Firebase remoteConfig getString() method is removing quotes from string inside default.xml
获取firebase后台配置的数据是没问题的，只有获取默认配置文件里的数据才有该问题。
### 影响：json数据格式错误，解析时出错。
### 原因：使用Gradle tools version 3.0以上版本, 目前google还未解决该bug。
### 例子：
config_default.xml配置如下：
```java
<?xml version="1.0" encoding="utf-8"?>
<defaultsMap>
       <entry>
            <key>LOCAL_JSON</key>
            <value>[{"title":"TitleA","path":"pathA","image_url":" Some URL A"},{"title":"TitleB","path":"pathB","image_url":" Some URL B"}]</value>
        </entry>
</defaultsMap>
```
使用Firebase remote config getString()获取回来的数据格式如下：
```java
"[{title:TitleA,path:pathA,image_url: Some URL A},{title:TitleB,path:pathB,image_url: Some URL B}]"
```
明显，字符串里的双引号被去掉了，已经是一个错误的json数据格式，在解析的时候就会出错。
### 网上的解决解决方案有以下四种：

1. Use `firebaseConfig.setDefaults(Map)`; for setting up the default configuration.

2. Use backslash (\\) before Double Quotes(") in your String in .xml file.

3. Replace `classpath 'com.android.tools.build:gradle:3.0.1'` with

   `classpath 'com.android.tools.build:gradle:2.3.3'` 

   and 

   Relpace `google()` with `maven { url 'https://maven.google.com' }`

4. Add `android.enableAapt2 = false` in gradle.properties

### 重点
1. 经验证以上的四种方法，1和3方法是可行的，第2种方法不起作用，第4种方法会出现编译上的问题。
2. 另外，个人觉得第3种方法去降低Gradle tools版本的方式也是不可取的，除了第1种方法外，还可以将默认json字符串数据写到`strings.xml`里(注意：json字符串里的双引号前要加反斜线\\)，
在具体实现的时候判断如果没有获取到后台配的数据，再去获取`strings.xml`中的默认数据，当然最好的是等着google尽快解决该问题。

### References
https://stackoverflow.com/questions/47800718/android-firebase-remoteconfig-getstring-method-is-removing-quotes-from-string

## 3. 使用EventBus出现NoClassDefFoundError android/os/PersistableBundle问题
注：该问题只在Android5.0以下会出现
```java
E/AndroidRuntime(28537): java.lang.NoClassDefFoundError: android/os/PersistableBundle
E/AndroidRuntime(28537): 	at java.lang.Class.getDeclaredMethods(Native Method)
E/AndroidRuntime(28537): 	at java.lang.Class.getPublicMethodsRecursive(Class.java:894)
E/AndroidRuntime(28537): 	at java.lang.Class.getMethods(Class.java:877)
E/AndroidRuntime(28537): 	at org.greenrobot.eventbus.SubscriberMethodFinder.findUsingReflectionInSingleClass(SubscriberMethodFinder.java:157)
E/AndroidRuntime(28537): 	at org.greenrobot.eventbus.SubscriberMethodFinder.findUsingInfo(SubscriberMethodFinder.java:88)
E/AndroidRuntime(28537): 	at org.greenrobot.eventbus.SubscriberMethodFinder.findSubscriberMethods(SubscriberMethodFinder.java:64)
E/AndroidRuntime(28537): 	at org.greenrobot.eventbus.EventBus.register(EventBus.java:140)
```
### 原因： 
在注册EventBus的Activity或Fragment里重写了带有PersistableBundle参数的方法，比如：
```java
@Override
public void onCreate(Bundle savedInstanceState, PersistableBundle persistentState) {
  super.onCreate(savedInstanceState, persistentState);
}
@Override
public void onSaveInstanceState(Bundle outState, PersistableBundle outPersistentState) {
  super.onSaveInstanceState(outState, outPersistentState);
}
```
### 解决方法：
换成不带PersistableBundle参数的方法，比如：
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
  super.onCreate(savedInstanceState);
}
 
@Override
protected void onSaveInstanceState(Bundle outState) {
  super.onSaveInstanceState(outState);
}
```
### References
1. https://github.com/greenrobot/EventBus/issues/156
2. http://greenrobot.org/eventbus/documentation/faq/
