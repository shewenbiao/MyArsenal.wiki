### 第一种：  
监控RECEIVE_BOOT_COMPLETED，即开机启动事件

### 第二种： 
监控sd卡mount事件． 开机总会扫描sd卡吧？ 监控sd卡事件也有类似开机启动效果。特别app安装在sd卡的情况下有些os是抓取不到RECEIVE_BOOT_COMPLETED

### 第三种： 
在application标签处加上android:installLocation="internalOnly"． 默认值就是internalOnly，所以可不加．限制app的安装位置，使其能抓取到RECEIVE_BOOT_COMPLETED

### 第四种： 
监听电话（`android.intent.action.NEW_OUTGOING_CALL`）或者短信事件。 手机总得打电话收发短信吧？ 万一实在不行。退而求其次。这样的方式还是可行的。

### 第五种：
暗码启动（https://www.jianshu.com/p/fa1143cf1b0f）

监听`android.provider.Telephony.SECRET_CODE`

### 第六种：
监听应用安装，卸载，替换

### 第七种：
监听网络连接变化，　WIFI状态变化，　蓝牙状态变化

### 第八种：
监听手机解锁（`android.intent.action.USER_PRESENT`）

### 第九种：
监听壁纸变化（`android.intent.action.WALLPAPER_CHANGED`）

### 等等其他方式

**这些方式也是进程保活的一种方法**

### 参考代码

```java
<receiver android:enabled="true" android:exported="true" android:name="com.applock.security.app.service.PermanentReceiver">
            <intent-filter android:priority="999">
                <action android:name="android.intent.action.BOOT_COMPLETED"/>
                <category android:name="android.intent.category.DEFAULT"/>
            </intent-filter>
            <intent-filter android:priority="999">
                <action android:name="android.intent.action.SCREEN_ON"/>
                <action android:name="android.intent.action.SCREEN_OFF"/>
                <action android:name="android.intent.action.USER_PRESENT"/>
                <action android:name="android.intent.action.WALLPAPER_CHANGED"/>
                <action android:name="android.provider.Telephony.SMS_RECEIVED"/>
            </intent-filter>
            <intent-filter android:priority="999">
                <action android:name="android.intent.action.QUICKBOOT_POWERON"/>
                <action android:name="android.net.conn.CONNECTIVITY_CHANGE"/>
                <action android:name="android.net.wifi.WIFI_STATE_CHANGED"/>
                <action android:name="android.net.wifi.STATE_CHANGE"/>
                <action android:name="android.bluetooth.adapter.action.STATE_CHANGED"/>
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.PACKAGE_ADDED"/>
                <action android:name="android.intent.action.PACKAGE_REMOVED"/>
                <action android:name="android.intent.action.PACKAGE_REPLACED"/>
                <action android:name="android.intent.action.PACKAGE_FULLY_REMOVED"/>
                <action android:name="android.intent.action.PACKAGE_DATA_CLEARED"/>
                <action android:name="android.intent.action.PACKAGE_RESTARTED"/>
                <action android:name="android.intent.action.PACKAGE_FIRST_LAUNCH"/>
                <data android:scheme="package"/>
            </intent-filter>
            <intent-filter android:priority="999">
                <action android:name="android.provider.Telephony.SECRET_CODE"/>
                <data android:scheme="android_secret_code"/>
            </intent-filter>
            <intent-filter android:priority="999">
                <action android:name="android.intent.action.NEW_OUTGOING_CALL"/>
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.MEDIA_MOUNTED"/>
                <action android:name="android.intent.action.MEDIA_UNMOUNTED"/>
                <data android:scheme="file"/>
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.DEVICE_STORAGE_LOW"/>
                <action android:name="android.intent.action.DEVICE_STORAGE_OK"/>
                <action android:name="android.intent.action.LOCALE_CHANGED"/>
                <action android:name="android.intent.action.CLOSE_SYSTEM_DIALOGS"/>
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.BATTERY_LOW"/>
                <action android:name="android.intent.action.BATTERY_OKAY"/>
                <action android:name="android.intent.action.BATTERY_CHANGED"/>
                <action android:name="android.intent.action.ACTION_POWER_CONNECTED"/>
                <action android:name="android.intent.action.ACTION_POWER_DISCONNECTED"/>
            </intent-filter>
        </receiver>
```