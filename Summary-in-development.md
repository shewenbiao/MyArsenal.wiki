**开发中遇到的问题和总结**

# List

* <a href="#1">1. Can NoticationManager.notify() be called from a worker thread?</a>
* <a href="#2">2. Android: Firebase remoteConfig getString() method is removing quotes from string inside default.xml</a>
* <a href="#3">3. 使用EventBus出现NoClassDefFoundError android/os/PersistableBundle问题</a>
* <a href="#4">4. 应用添加android.permission.PROCESS_OUTGOING_CALLS权限导致支持的设备数减少</a>
* <a href="#5">5. 应用targetSdkVersion升级到26需要注意的问题</a>

# Topic
## <a name="1">1. Can NoticationManager.notify() be called from a worker thread?</a>
从工作线程更新通知是可以接受的，因为通知不会存在于应用程序的进程中，因此您不会直接更新其UI。通知在系统进程中维护，通知的UI通过RemoteViews（[doc](http://developer.android.com/reference/android/widget/RemoteViews.html)）进行更新，RemoteViews允许操作由您自己以外的进程维护的视图层次结构。如果你查看Notification.Builder的[源代码](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/app/Notification.java#L1420)，你会发现它最终构建了一个RemoteViews。

如果您查看RemoteViews的[源代码](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/widget/RemoteViews.java)，您会看到当您操作视图时，它实际上只是创建一个Action（[source](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/widget/RemoteViews.java#L193)）对象并将其添加到要处理的队列中。 Action是一个Parcelable，它最终通过IPC发送到拥有Notification视图的进程，在那里它可以解压缩值并按照指示更新视图......在它自己的UI线程上。

## <a name="2">2. Android: Firebase remoteConfig getString() method is removing quotes from string inside default.xml</a>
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

## <a name="3">3. 使用EventBus出现NoClassDefFoundError android/os/PersistableBundle问题</a>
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

## <a name="4">4. 应用添加android.permission.PROCESS_OUTGOING_CALLS权限导致支持的设备数减少</a>

### 原因：
添加`android.permission.PROCESS_OUTGOING_CALLS`权限会默认添加`android.hardware.telephony` feature
（`<uses-feature android:name="android.hardware.telephony" android:required="true"/>`）, 即要求设备上具有telephony硬件功能支持， 而Google play 会利用在应用清单中声明的 <uses-feature> 元素从不符合应用的硬件和软件功能要求的设备上将应用滤除， 所以就导致了应用支持的设备数减少。
### 解决方法：
在AndroidManifest.xml中显示声明不需要设备具有telephony硬件功能（<`uses-feature android:name="android.hardware.telephony" android:required="false"/>`）。 当然还是视需求而定，比如我某个功能就需要设备上具有所需的硬件或软件功能，否则就不能正常工作， 这时需要根据减少的设备数，以及对应用功能的影响综合评估下是否需要设备具有相应的硬件或软件功能支持。
### 如何查看应用所需的feature:
使用aapt dump badging命令：
`$ aapt dump badging <path_to_exported_.apk>`

aapt存在于\<SDK\>/platform-tools/ 目录下。

### References
https://developer.android.google.cn/guide/topics/manifest/uses-feature-element

## <a name="5">5. 应用targetSdkVersion升级到26需要注意的问题</a>
### 5.1 [android8.0上后台Service限制](https://developer.android.google.cn/about/versions/oreo/background#services)
Android8.0系统不允许后台应用创建后台服务。 Android 8.0 引入了一种全新的方法，即` Context.startForegroundService()`，以在前台启动新服务。在系统创建服务后，应用有五秒的时间来调用该服务的 [startForeground()](#https://developer.android.google.cn/reference/android/app/Service#startForeground(int,%20android.app.Notification)) 方法以显示新服务的用户可见通知。
如果应用在此时间限制内未调用 `startForeground()`，则系统将停止服务并抛出 [ANR](#https://developer.android.google.cn/training/articles/perf-anr)。

### 处理方式：

启动service的时候按版本判断
```java
if (Build.VERSION.SDK_INT >= 26) {
    context.startForegroundService(intent);
} else {
    // Pre-O behavior.
    context.startService(intent);
}

在Service的onCreate()方法或onStartCommand()方法里调用以下代码

if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    NotificationChannel channel = new NotificationChannel(channelId, channelName, NotificationManager.IMPORTANCE_HIGH);
    NotificationManager notificationManager = (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
    notificationManager.createNotificationChannel(channel);
    NotificationCompat.Builder builder = new NotificationCompat.Builder(this, channelId);
    startForeground(id, builder.build());
}
```
### 5.2 [android8.0上Broadcast限制](https://developer.android.google.cn/about/versions/oreo/background#broadcasts)


* 针对Android 8.0 的应用无法继续在AndroidManifest中为隐式广播注册广播接收器。 隐式广播是一种不专门针对该应用的广播。 例如，`ACTION_PACKAGE_REPLACED` 就是一种隐式广播，因为它将发送到所有注册该广播的监听者，让后者知道设备上的某些软件包已被替换。
不过，`ACTION_MY_PACKAGE_REPLACED` 不是隐式广播，因为不管已为该广播注册侦听器的其他应用有多少，它都会只发送到软件包已被替换的应用。

* 应用可以继续在它们的manifest中注册显式广播。

* 应用可以在运行时使用 `Context.registerReceiver()` 为任意广播（不管是隐式还是显式）注册接收器。

* 需要[签名权限](https://developer.android.google.cn/guide/topics/manifest/permission-element#plevel)的广播不受此限制所限，因为这些广播只会发送到使用相同证书签名的应用，而不是发送到设备上的所有应用。

**注：** 很多隐式广播当前均已不受此限制。 应用可以继续在其清单中为这些广播注册接收器，不管应用针对哪个API级别。 有关已豁免广播的列表，请参阅[隐式广播例外](https://developer.android.com/guide/components/broadcast-exceptions)。

### 例子：
如果应用有监听`ACTION_PACKAGE_REPLACED`，`ACTION_PACKAGE_ADDED`,`ACTION_PACKAGE_REMOVED`广播，并且是在manifest中注册的话，在Android8.0上注册这些广播的receiver是监听不到这些广播的，解决方式是在应用的常驻service里去动态注册这些广播。

### 5.3 [android8.0上System Alert Window显示](https://developer.android.google.cn/about/versions/oreo/android-8.0-changes#o-apps)

使用 [SYSTEM_ALERT_WINDOW](https://developer.android.google.cn/reference/android/Manifest.permission#SYSTEM_ALERT_WINDOW) 权限的应用无法再使用以下窗口类型来在其他应用和系统窗口上方显示提醒窗口：

* [TYPE_PHONE](https://developer.android.google.cn/reference/android/view/WindowManager.LayoutParams#TYPE_PHONE)
* [TYPE_PRIORITY_PHONE](https://developer.android.google.cn/reference/android/view/WindowManager.LayoutParams#TYPE_PRIORITY_PHONE)
* [TYPE_SYSTEM_ALERT](https://developer.android.google.cn/reference/android/view/WindowManager.LayoutParams#TYPE_SYSTEM_ALERT)
* [TYPE_SYSTEM_OVERLAY](https://developer.android.google.cn/reference/android/view/WindowManager.LayoutParams#TYPE_SYSTEM_OVERLAY)
* [TYPE_SYSTEM_ERROR](https://developer.android.google.cn/reference/android/view/WindowManager.LayoutParams#TYPE_SYSTEM_ERROR)

相反，应用必须使用名为 [TYPE_APPLICATION_OVERLAY](https://developer.android.google.cn/reference/android/view/WindowManager.LayoutParams#TYPE_APPLICATION_OVERLAY) 的新窗口类型。

使用 TYPE_APPLICATION_OVERLAY 窗口类型显示应用的提醒窗口时，请记住新窗口类型的以下特性：

* 应用的提醒窗口始终显示在状态栏和输入法等关键系统窗口的下面。
* 系统可以移动使用 TYPE_APPLICATION_OVERLAY 窗口类型的窗口或调整其大小，以改善屏幕显示效果。
* 通过打开通知栏，用户可以访问设置来阻止应用显示使用 TYPE_APPLICATION_OVERLAY 窗口类型显示的提醒窗口。

### 5.4 [android8.0上Notification显示](https://developer.android.com/training/notify-user/channels)
Android8.0上notification必须设置channel，否则不会显示。

**创建notification示例：**
```java
NotificationManager notificationManager = (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    NotificationChannel channel = new NotificationChannel(channelId, channelName, NotificationManager.IMPORTANCE_HIGH);
    notificationManager.createNotificationChannel(channel);
}
NotificationCompat.Builder builder = new NotificationCompat.Builder(this, channelId);
notificationManager.notify(notificationId, builder.build());
```
### 5.5 [android>=7.0上文件分享](https://developer.android.google.cn/about/versions/nougat/android-7.0-changes#sharing-files)
Android7.0不识别uri以`file://`开头,要将其转换为`content://`才能识别uri,否则会报`FileUriExposedException`错误。

要在应用间共享文件，您应发送一项 `content://` URI，并授予URI临时访问权限。进行此授权的最简单方式是使用 [FileProvider](https://developer.android.google.cn/reference/android/support/v4/content/FileProvider) 类。如需了解有关权限和共享文件的详细信息，请参阅[共享文件](https://developer.android.google.cn/training/secure-file-sharing/)。 

**例子：**

**1. xml的创建：**
```java
file_paths.xml中编写该Provider对外提供文件的目录：文件放置在res/xml/下。 

文件内容：

<?xml version="1.0" encoding="utf-8"?>
<paths>
    <external-path path="." name="external_storage_root" />
</paths>
```
内部的element可以是files-path，cache-path，external-path，external-files-path，external-cache-path，分别对应Context.getFilesDir()，Context.getCacheDir()，Environment.getExternalStorageDirectory()，Context.getExternalFilesDir()，Context.getExternalCacheDir()等几个方法。后来翻看源码发现还有一个没有写进文档的，但是也可以使用的element，是root-path，直接对应文件系统根目录。不过既然没有写进文档中，其实还是有将来移除的可能的。使用的话需要注意一下风险。

**2. Manifests.xml中配置**
```java
<manifest>

　　 ...

　　<application>

　　　　 ...

　　　　<provider
    　　　　android:name="android.support.v4.content.FileProvider"
    　　　　android:authorities="${applicationId}.fileprovider"
    　　　　android:exported="false"
    　　　　android:grantUriPermissions="true">
    　　　　　　<meta-data
        　　　　　　android:name="android.support.FILE_PROVIDER_PATHS"
        　　　　　　android:resource="@xml/file_paths"/>
　　　　</provider>

　　　　...

　　</application>

</manifest>
```
为了避免和其它app冲突，authorities最好带上自己app的包名。

**3. Uri使用**
```java
1)getUriForFile方法转换：

public static Uri getUriForFile(Context context, File file) {
return FileProvider.getUriForFile(context, BuildConfig.APPLICATION_ID + ".fileprovider", file);
}

//第二个参数是manifest中定义的`authorities`

2）intent加Flags

intent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);
```
### 5.6 [android>=6.0上Runtime Permissions](https://developer.android.google.cn/about/versions/marshmallow/android-6.0-changes#behavior-runtime-permissions)