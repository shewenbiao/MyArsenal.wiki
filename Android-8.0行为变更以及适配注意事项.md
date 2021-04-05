## List
* <a href="#1">行为变更</a>
* <a href="#2">targetSdkVersion升级到26适配</a>


## 一. <a name="1">行为变更</a>
该文章摘录于官方文档[Android8.0行为变更](https://developer.android.google.cn/about/versions/oreo/android-8.0-changes)，以下只罗列了几个比较重要且适用于大部分项目的变更
   
1. <a href="#11">针对所有Target API级别的应用</a> 
    * <a href="#111">后台执行限制</a>
    * <a href="#112">Android 后台位置限制</a>
    * <a href="#113">应用快捷键</a>
    * <a href="#114">提醒窗口</a>
1. <a href="#12">针对Target API=28级别的应用</a>
    * <a href="#121">提醒窗口</a>
    * <a href="#122">安全性</a>
    * <a href="#123">帐号访问和可检测性</a>
    * <a href="#124">隐私</a>
    * <a href="#125">权限</a>

### <a name="11">针对所有Target API级别的应用</a>

**<a name="111">后台执行限制</a>**

Android 8.0 为提高电池续航时间而引入的变更之一是，当您的应用进入已缓存状态时，如果没有活动的组件，系统将解除应用具有的所有唤醒锁。

此外，为提高设备性能，系统会限制未在前台运行的应用的某些行为。具体而言：

* 后台运行的应用对后台服务的访问受到限制。
* 应用无法使用其清单注册大部分隐式广播（即，并非专门针对此应用的广播）。

Android 8.0 还对特定函数做出了以下变更：

如果针对 Android 8.0 的应用尝试在不允许其创建后台服务的情况下使用 startService() 函数，则该函数将引发一个 IllegalStateException。
新的 `Context.startForegroundService()` 函数将启动一个前台服务。现在，即使应用在后台运行，系统也允许其调用 `Context.startForegroundService()`。不过，应用必须在创建服务后的五秒内调用该服务的 [startForeground()](https://developer.android.google.cn/reference/android/app/Service#startForeground(int,%20android.app.Notification)) 函数。
如需了解详细信息，请参阅[后台执行限制](https://developer.android.google.cn/preview/features/background)。

**<a name="112">Android 后台位置限制</a>**

为节约电池电量、保持良好的用户体验和确保系统健康运行，在运行 Android 8.0 的设备上使用后台应用时，降低了后台应用接收位置更新的频率。此行为变更会影响包括 Google Play 服务在内的所有接收位置更新的应用。

此类变更会影响以下 API：

* Fused Location Provider (FLP)
* Geofencing
* GNSS Measurements
* Location Manager
* Wi-Fi Manager

为确保您的应用按预期方式运行，请完成以下步骤：

* 查看您的应用的逻辑，并确保您使用的是最新的位置 API。
* 测试您的应用是否在每个用例中都表现出预期行为。
* 考虑使用 [Fused Location Provider (FLP)](https://developers.google.cn/android/reference/com/google/android/gms/location/FusedLocationProviderApi) 或地理围栏来处理依赖于用户当前位置的用例。

如需了解此类变更的详细信息，请参阅[后台位置限制](https://developer.android.google.cn/preview/features/background-location-limits)。

**<a name="113">应用快捷键</a>**

Android 8.0 对应用快捷方式做出了以下变更：

* `com.android.launcher.action.INSTALL_SHORTCUT` 广播不再会对您的应用有任何影响，因为它现在是私有的隐式广播。相反，您应使用 [ShortcutManager](https://developer.android.google.cn/reference/android/content/pm/ShortcutManager) 类中的 [requestPinShortcut()](https://developer.android.google.cn/reference/android/content/pm/ShortcutManager#requestPinShortcut(android.content.pm.ShortcutInfo,%20android.content.IntentSender)) 函数创建应用快捷方式。
* 现在，[ACTION_CREATE_SHORTCUT](https://developer.android.google.cn/reference/android/content/Intent#ACTION_CREATE_SHORTCUT) Intent 可以创建可使用 ShortcutManager 类进行管理的应用快捷方式。此 Intent 还可以创建不与 `ShortcutManager` 交互的旧版启动器快捷方式。在以前，此 Intent 只能创建旧版启动器快捷方式。
* 现在，使用 `requestPinShortcut()` 创建的快捷方式和在处理 `ACTION_CREATE_SHORTCUT` Intent 的操作组件中创建的快捷方式均已转换为功能齐全的应用快捷方式。因此，应用现在可以使用 `ShortcutManager` 中的函数来更新这些快捷方式。
* 旧版快捷方式仍然保留了它们在旧版 Android 中的功能，但您必须在应用中手动将它们转换成应用快捷方式。

如需了解有关应用快捷方式变更的更多信息，请参阅[固定快捷方式和微件预览功能指南](https://developer.android.google.cn/preview/features/pinning-shortcuts-widgets)。

**<a name="114">提醒窗口</a>**

如果应用使用 [SYSTEM_ALERT_WINDOW](https://developer.android.google.cn/reference/android/Manifest.permission#SYSTEM_ALERT_WINDOW) 权限并且尝试使用以下窗口类型之一来在其他应用和系统窗口上方显示提醒窗口：

* TYPE_PHONE
* TYPE_PRIORITY_PHONE
* TYPE_SYSTEM_ALERT
* TYPE_SYSTEM_OVERLAY
* TYPE_SYSTEM_ERROR

...那么，这些窗口将始终显示在使用 `TYPE_APPLICATION_OVERLAY` 窗口类型的窗口下方。如果应用针对的是 Android 8.0，则应用会使用 [TYPE_APPLICATION_OVERLAY](https://developer.android.google.cn/reference/android/view/WindowManager.LayoutParams#TYPE_APPLICATION_OVERLAY) 窗口类型来显示提醒窗口。

如需了解详细信息，请参阅[针对 Android 8.0 的应用](https://developer.android.google.cn/about/versions/oreo/android-8.0-changes#o-apps)的行为变更内的[提醒窗口的常用窗口类型](https://developer.android.google.cn/about/versions/oreo/android-8.0-changes#cwt)部分。


### <a name="12">针对Target API=26级别的应用</a>
这些行为变更专门应用于针对 O 平台或更高平台版本的应用。针对 Android 8.0 或更高平台版本进行编译，或将 targetSdkVersion 设为 Android 8.0 或更高版本的应用开发者必须修改其应用以正确支持这些行为（如果适用）。

**<a name="121">提醒窗口</a>**

使用 [SYSTEM_ALERT_WINDOW](https://developer.android.google.cn/reference/android/Manifest.permission#SYSTEM_ALERT_WINDOW) 权限的应用无法再使用以下窗口类型来在其他应用和系统窗口上方显示提醒窗口：

* TYPE_PHONE
* TYPE_PRIORITY_PHONE
* TYPE_SYSTEM_ALERT
* TYPE_SYSTEM_OVERLAY
* TYPE_SYSTEM_ERROR

相反，应用必须使用名为 [TYPE_APPLICATION_OVERLAY](https://developer.android.google.cn/reference/android/view/WindowManager.LayoutParams#TYPE_APPLICATION_OVERLAY) 的新窗口类型。

使用 `TYPE_APPLICATION_OVERLAY` 窗口类型显示应用的提醒窗口时，请记住新窗口类型的以下特性：

* 应用的提醒窗口始终显示在状态栏和输入法等关键系统窗口的下面。
* 系统可以移动使用 `TYPE_APPLICATION_OVERLAY` 窗口类型的窗口或调整其大小，以改善屏幕显示效果。
* 通过打开通知栏，用户可以访问设置来阻止应用显示使用 `TYPE_APPLICATION_OVERLAY` 窗口类型显示的提醒窗口。

**<a name="122">安全性</a>**

如果您的应用的网络安全性配置[选择退出](https://developer.android.google.cn/training/articles/security-config#CleartextTrafficPermitted)对明文流量的支持，那么您的应用的 [WebView](https://developer.android.google.cn/reference/android/webkit/WebView) 对象无法通过 HTTP 访问网站。每个 WebView 对象必须转而使用 HTTPS。

有关提升应用安全性的其他准则，请参阅面向 [Android 开发者的安全性](https://developer.android.google.cn/topic/security)。

**<a name="123">帐号访问和可检测性</a>**

除非身份验证器拥有用户帐号或用户授予访问权限，否则，应用将无法再访问用户帐号。仅拥有 [GET_ACCOUNTS](https://developer.android.google.cn/reference/android/Manifest.permission#GET_ACCOUNTS) 权限尚不足以访问用户帐号。要获得帐号访问权限，应用应使用 [AccountManager.newChooseAccountIntent()](https://developer.android.google.cn/reference/android/accounts/AccountManager#newChooseAccountIntent(android.accounts.Account,%20java.util.List%3Candroid.accounts.Account%3E,%20java.lang.String[],%20java.lang.String,%20java.lang.String,%20java.lang.String[],%20android.os.Bundle)) 或特定于身份验证器的函数。获得帐号访问权限后，应用可以调用 [AccountManager.getAccounts()](https://developer.android.google.cn/reference/android/accounts/AccountManager#getAccounts()) 来访问帐号。

Android 8.0 已弃用 [LOGIN_ACCOUNTS_CHANGED_ACTION](https://developer.android.google.cn/reference/android/accounts/AccountManager#LOGIN_ACCOUNTS_CHANGED_ACTION)。相反，应用在运行时应使用 [addOnAccountsUpdatedListener()](https://developer.android.google.cn/reference/android/accounts/AccountManager#addOnAccountsUpdatedListener(android.accounts.OnAccountsUpdateListener,%20android.os.Handler,%20boolean)) 获取帐号更新信息。

有关新增 API 和增加的帐号访问和可检测性函数的信息，请参阅此文档的“新增 API”部分中的[帐号访问和可检测性](https://developer.android.google.cn/preview/api-overview#naa)。

**<a name="124">隐私性</a>**

以下变更影响 Android 8.0 的隐私性。

* 系统属性 `net.dns1`、`net.dns2`、`net.dns3` 和 `net.dns4` 不再可用，此项变更可加强平台的隐私性。
* 要获取 DNS 服务器之类的网络连接信息，具有 [ACCESS_NETWORK_STATE](https://developer.android.google.cn/reference/android/Manifest.permission#ACCESS_NETWORK_STATE) 权限的应用可以注册 [NetworkRequest](https://developer.android.google.cn/reference/android/net/NetworkRequest) 或 [NetworkCallback](https://developer.android.google.cn/reference/android/net/ConnectivityManager.NetworkCallback) 对象。这些类在 Android 5.0（API 级别 21）及更高版本中提供。
* Build.SERIAL 已弃用。需要知道硬件序列号的应用应改为使用新的 [Build.getSerial()](https://developer.android.google.cn/reference/android/os/Build#getSerial()) 函数，该函数要求具有 READ_PHONE_STATE 权限。
* [LauncherApps](https://developer.android.google.cn/reference/android/content/pm/LauncherApps) API 不再允许工作资料应用获取有关主个人资料的信息。当某个用户在托管配置文件中时，LauncherApps API 的行为就像同一配置文件组的其他配置文件中未安装任何应用一样。和之前一样，尝试访问无关联的个人资料会引发 SecurityExceptions。

**<a name="125">权限</a>**

在 Android 8.0 之前，如果应用在运行时请求权限并且被授予该权限，系统会错误地将属于同一权限组并且在清单中注册的其他权限也一起授予应用。

对于针对 Android 8.0 的应用，此行为已被纠正。系统只会授予应用明确请求的权限。然而，一旦用户为应用授予某个权限，则所有后续对该权限组中权限的请求都将被自动批准。

例如，假设某个应用在其清单中列出 [READ_EXTERNAL_STORAGE](https://developer.android.google.cn/reference/android/Manifest.permission#READ_EXTERNAL_STORAGE) 和 [WRITE_EXTERNAL_STORAGE](https://developer.android.google.cn/reference/android/Manifest.permission#WRITE_EXTERNAL_STORAGE)。应用请求 READ_EXTERNAL_STORAGE，并且用户授予了该权限。如果该应用针对的是 API 级别 24 或更低级别，系统还会同时授予 WRITE_EXTERNAL_STORAGE，因为该权限也属于同一 STORAGE 权限组并且也在清单中注册过。如果该应用针对的是 Android 8.0，则系统此时仅会授予 READ_EXTERNAL_STORAGE；不过，如果该应用后来又请求 WRITE_EXTERNAL_STORAGE，则系统会立即授予该权限，而不会提示用户。

## 二. <a name="2">targetSdkVersion升级到26适配</a>
* Android8.0上后台Service限制
* Android8.0上后台Broadcast限制
* Android8.0上System Alert Window显示
* Android8.0上Notification显示
* Android>=7.0上文件分享
* Android>=6.0上Runtime Permissions
* 设置静音模式
* 安装apk文件
* 获取来电号码

### Reference
https://github.com/shewenbiao/MyArsenal/wiki/Summary-in-development#5