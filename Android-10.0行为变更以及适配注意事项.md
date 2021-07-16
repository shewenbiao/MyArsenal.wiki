## List
* <a href="#1">行为变更</a>
    * <a href="#11">1.针对所有应用的行为变更</a>
        * <a href="#111">Go 设备上的 SYSTEM_ALERT_WINDOW</a>
        * <a href="#112">关于以旧版 Android 系统为目标平台的应用的警告</a>
        * <a href="#113">应用使用情况</a>
        * <a href="#114">HTTPS 连接变更</a>
        * <a href="#115">android.preference 库已弃用</a>
        * <a href="#116">ZIP 文件实用程序库变更</a>
        * <a href="#117">在后台运行时访问设备位置信息需要权限</a>
        * <a href="#118">针对从后台启动 Activity 的限制</a>
        * <a href="#119">对 /proc/net 文件系统的访问权限实施了限制</a>
        * <a href="#1110">对不可重置的设备标识符实施了限制</a>
        * <a href="#1111">限制了对剪贴板数据的访问权限</a>
        * <a href="#1112">保护 USB 设备序列号</a>
        * <a href="#1113">限制对屏幕内容的访问</a>
    * <a href="#12">2.针对target为29+应用的行为变更</a>
        * <a href="#121">外部存储访问权限范围限定为应用文件和媒体</a>
        * <a href="#122">对启用和停用 WLAN 实施了限制</a>
        * <a href="#123">一些电话 API、蓝牙 API 和 WLAN API 需要精确位置权限</a>
* <a href="#2">targetSdkVersion升级到29适配</a>
    * <a href="#21">访问外部存储</a>
    * <a href="#22">后台启动Activity</a>
    * <a href="#23">访问设备序列号和 IMEI </a>

## <a name="1">1.行为变更</a>
### <a name="11">1.针对所有应用的行为变更</a>
* <a href="#111">Go 设备上的 SYSTEM_ALERT_WINDOW</a>
* <a href="#112">关于以旧版 Android 系统为目标平台的应用的警告</a>
* <a href="#113">应用使用情况</a>
* <a href="#114">HTTPS 连接变更</a>
* <a href="#115">android.preference 库已弃用</a>
* <a href="#116">ZIP 文件实用程序库变更</a>
* <a href="#117">在后台运行时访问设备位置信息需要权限</a>
* <a href="#118">针对从后台启动 Activity 的限制</a>
* <a href="#119">对 /proc/net 文件系统的访问权限实施了限制</a>
* <a href="#1110">对不可重置的设备标识符实施了限制</a>
* <a href="#1111">限制了对剪贴板数据的访问权限</a>
* <a href="#1112">保护 USB 设备序列号</a>
* <a href="#1113">限制对屏幕内容的访问</a>

Android官网原文链接：
1. https://developer.android.google.cn/about/versions/10/behavior-changes-all
1. https://developer.android.google.cn/about/versions/10/privacy

#### <a name="111">1.Go 设备上的 SYSTEM_ALERT_WINDOW</a>
在 Android 10（Go 版本）设备上运行的应用无法获得 SYSTEM_ALERT_WINDOW 权限。这是因为绘制叠加层窗口会使用过多的内存，这对低内存 Android 设备的性能十分有害。

如果在搭载 Android 9 或更低版本的 Go 版设备上运行的应用获得了 SYSTEM_ALERT_WINDOW 权限，则即使设备升级到 Android 10，也会保留此权限。不过，尚不具有此权限的应用在设备升级后便无法获得此权限了。

如果 Go 设备上的应用发送具有 ACTION_MANAGE_OVERLAY_PERMISSION 操作的 intent，则系统会自动拒绝此请求，并将用户转到设置屏幕，上面会显示不允许授予此权限，原因是它会减慢设备的运行速度。如果 Go 设备上的应用调用 Settings.canDrawOverlays()，则此方法始终返回 false。同样，这些限制不适用于在设备升级到 Android 10 之前便已收到 SYSTEM_ALERT_WINDOW 权限的应用。
#### <a name="112">2.关于以旧版 Android 系统为目标平台的应用的警告</a>
在搭载 Android 10 或更高版本的设备上，如果用户首次运行以 Android 5.1（API 级别 22）或更低版本为目标平台的应用，则会看到警告。如果此应用要求用户授予权限，则系统会先向用户提供调整应用权限的机会，然后才会允许此应用首次运行。
#### <a name="113">3.应用使用情况</a>
Android 10 引入了与应用使用情况相关的以下行为变更：

* **UsageStats 应用使用情况方面的改进** - 当在分屏或画中画模式下使用应用时，Android 10 现在能够使用 UsageStats 准确地跟踪应用使用情况。此外，Android 10 可以正确地跟踪免安装应用的使用情况。

* **按应用开启灰度模式** - Android 10 可针对各个应用设置灰度显示模式。

* **按应用开启干扰模式** - Android 10 可以选择性地将应用设置为“干扰模式”，此时系统会禁止显示其通知，并且不会将其显示为推荐的应用。

* **暂停和播放** - 在 Android 10 中，暂停的应用无法播放音频。
#### <a name="114">4.HTTPS 连接变更</a>
如果在 Android 10 上运行的应用将 null 传递给 setSSLSocketFactory()，则会出现 IllegalArgumentException。在以前的版本中，将 null 传递给 setSSLSocketFactory() 与传入当前的默认 SSL 套接字工厂效果相同
#### <a name="115">5.android.preference 库已弃用</a>
从 Android 10 开始，将弃用 android.preference 库。开发者应该改为使用 AndroidX preference 库，这是 Android Jetpack 的一部分。
#### <a name="116">6.ZIP 文件实用程序库变更</a>
Android 10 对 java.util.zip 软件包（用于处理 ZIP 文件）中的类进行了以下变更。这些变更会让库的行为在 Android 和使用 java.util.zip 的其他平台之间更加一致。

**Inflater**

在以前的版本中，如果在调用 end() 之后调用 Inflater 类中的某些方法，这些方法会抛出 IllegalStateException。在 Android 10 中，这些方法会改为抛出 NullPointerException。

**ZipFile**

在 Android 10 及更高版本中，如果所提供的 ZIP 文件不包含任何文件，则 ZipFile 的构造函数（采用的参数类型为 File、int 和 Charset）不会抛出 ZipException。

**ZipOutputStream**

在 Android 10 及更高版本中，如果 ZipOutputStream 中的 finish() 方法尝试为不包含任何文件的 ZIP 文件写入输出流，则此方法不会抛出 ZipException。

#### <a name="117">7.在后台运行时访问设备位置信息需要权限</a>
为了让用户更好地控制应用对位置信息的访问权限，Android 10 引入了 ACCESS_BACKGROUND_LOCATION 权限。

与 ACCESS_FINE_LOCATION 和 ACCESS_COARSE_LOCATION 权限不同，ACCESS_BACKGROUND_LOCATION 权限仅会影响应用在后台运行时对位置信息的访问权限。除非符合以下条件之一，否则应用将被视为在后台访问位置信息：
* 属于该应用的 Activity 可见。
* 该应用运行的某个前台设备已声明前台服务类型为 location。

要声明您的应用中的某个服务的前台服务类型，请将应用的 targetSdkVersion 或 compileSdkVersion 设置为 29 或更高版本。
#### <a name="118">8.针对从后台启动 Activity 的限制</a>
从 Android 10 开始，系统会增加[针对从后台启动 Activity 的限制](https://developer.android.google.cn/guide/components/activities/background-starts)。此项行为变更有助于最大限度地减少对用户造成的中断，并且可以让用户更好地控制其屏幕上显示的内容。只要您的应用启动 Activity 是因用户互动直接引发的，该应用就极有可能不会受到这些限制的影响。
#### <a name="119">9.对 /proc/net 文件系统的访问权限实施了限制</a>
在搭载 Android 10 或更高版本的设备上，应用无法访问 /proc/net，其中包含与设备的网络状态相关的信息。需要访问这些信息的应用（如 VPN）应使用 NetworkStatsManager 或 ConnectivityManager 类。
#### <a name="1111">10.对不可重置的设备标识符实施了限制</a>
从 Android 10 开始，应用必须具有 READ_PRIVILEGED_PHONE_STATE 特许权限才能访问设备的不可重置标识符（包含 IMEI 和序列号）。

许多使用场景都不需要不可重置的设备标识符。例如，如果您的应用将不可重置的设备标识符用于广告跟踪或用户分析目的，请为这些特定使用场景使用 [Android 广告 ID](https://developer.android.google.cn/training/permissions/usage-notes#d_create_a_unique_identifier_for_advertising_or_user_analytics)。要了解详情，请参阅[唯一标识符的最佳做法](https://developer.android.google.cn/training/articles/user-data-ids)。

> **注意**：从 Google Play 商店安装的第三方应用无法声明特许权限。
#### <a name="1111">11.限制了对剪贴板数据的访问权限</a>
除非您的应用是默认输入法 (IME) 或是目前处于焦点的应用，否则它无法访问 Android 10 或更高版本平台上的剪贴板数据。
#### <a name="1112">12.保护 USB 设备序列号</a>
如果您的应用以 Android 10 或更高版本为目标平台，则该应用只能在用户授予其访问 USB 设备或配件的权限后才能读取序列号。
#### <a name="1113">13.限制对屏幕内容的访问</a>
为了保护用户的屏幕内容，Android 10 更改了 READ_FRAME_BUFFER、CAPTURE_VIDEO_OUTPUT 和 CAPTURE_SECURE_VIDEO_OUTPUT 权限的作用域，从而禁止以静默方式访问设备的屏幕内容。从 Android 10 开始，这些权限只能[通过签名访问](https://developer.android.google.cn/guide/topics/permissions/overview#signature_permissions)。

需要访问设备屏幕内容的应用应使用 [MediaProjection](https://developer.android.google.cn/reference/android/media/projection/MediaProjection) API，此 API 会显示提示，要求用户同意访问。
### <a name="12">2.针对target为29+应用的行为变更</a>
* <a href="#121">外部存储访问权限范围限定为应用文件和媒体</a>
* <a href="#122">对启用和停用 WLAN 实施了限制</a>
* <a href="#123">一些电话 API、蓝牙 API 和 WLAN API 需要精确位置权限</a>

Android官网原文链接：
1. https://developer.android.google.cn/about/versions/10/behavior-changes-10
1. https://developer.android.google.cn/about/versions/10/privacy

#### <a name="121">1.外部存储访问权限范围限定为应用文件和媒体</a>
默认情况下，对于以 Android 10 及更高版本为目标平台的应用，其访问权限范围限定为外部存储，即分区存储。此类应用可以查看外部存储设备内以下类型的文件，无需请求任何与存储相关的用户权限：
* 特定于应用的目录中的文件（使用 [getExternalFilesDir()](https://developer.android.google.cn/reference/android/content/Context#getExternalFilesDir(java.lang.String)) 访问）。
* 应用创建的照片、视频和音频片段（通过[媒体库](https://developer.android.google.cn/training/data-storage/files/media)访问）。

要详细了解分区存储以及如何共享、访问和修改在外部存储设备上保存的文件，请参阅有关[如何管理外部存储设备中的文件](https://developer.android.google.cn/training/data-storage/files/external)以及如何[访问和修改媒体文件](https://developer.android.google.cn/training/data-storage/files/media)的指南。
#### <a name="122">2.对启用和停用 WLAN 实施了限制</a>
以 Android 10 或更高版本为目标平台的应用无法启用或停用 WLAN。WifiManager.setWifiEnabled() 方法始终返回 false。

如果您需要提示用户启用或停用 WLAN，请使用[设置面板](https://developer.android.google.cn/about/versions/10/features#settings-panels)。
#### <a name="123">3.一些电话 API、蓝牙 API 和 WLAN API 需要精确位置权限</a>
如果应用以 Android 10 或更高版本为目标平台，则它必须具有 ACCESS_FINE_LOCATION 权限才能使用 WLAN、WLAN 感知或蓝牙 API 中的一些方法。以下部分列举了受影响的类和方法。
## <a name="2">2.targetSdkVersion升级到29适配</a>
* <a href="#21">访问外部存储</a>
* <a href="#22">后台启动Activity</a>
* <a href="#23">访问设备序列号和 IMEI </a>
### <a name="21">1.访问外部存储</a>
在AndroidManifest.xml的application标签下声明`android:requestLegacyExternalStorage="true"`
### <a name="22">2.后台启动Activity</a>
和targetSdk版本无关

有功能涉及到后台启动Activity的话，需要申请SYSTEM_ALERT_WINDOW权限
### <a name="23">3.访问设备序列号和 IMEI </a>
和targetSdk版本无关

访问设备序列号或 IMEI 的应用, 可以使用用户可以重置的标识符（[唯一标识符的最佳做法](https://developer.android.google.cn/training/articles/user-data-ids)）