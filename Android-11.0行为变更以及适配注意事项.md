## List
* <a href="#1">行为变更</a>
    * <a href="#11">1.针对所有应用的行为变更</a>
        * <a href="#111">隐私设置</a>
            * 单次授权
            * 权限对话框的可见性
            * 数据访问审核
            * 系统提醒窗口权限
            * 永久 SIM 卡标识符
        * <a href="#112">应用使用情况统计信息</a>
        * <a href="#113">针对 5G 的模拟器支持</a>
        * <a href="#114">V1 版 Google 地图共享库已移除</a>
        * <a href="#115">与其他应用交互</a>
        * <a href="#116">非 SDK 接口限制</a>

    * <a href="#12">2.针对target为30+应用的行为变更</a>
        * <a href="#121">隐私设置</a>
            * 强制执行分区存储
            * 自动重置权限
            * 在后台访问位置信息的权限
            * 软件包可见性
        * <a href="#122">来自后台的自定义消息框被屏蔽</a>
        * <a href="#123">限制对 APN 数据库的读取访问</a>
        * <a href="#124">无障碍服务</a>
            * 在清单文件中声明与 TTS(文字转语音) 引擎的交互
            * 在元数据文件中声明“无障碍”按钮使用情况
        * <a href="#125">媒体 intent 操作需要系统默认相机</a>
        * <a href="#126">应用打包和安装</a>
            * 压缩的资源文件
            * 现在需要 APK 签名方案 v2
        * <a href="#127">Firebase JobDispatcher 和 GCMNetworkManager</a>
        * <a href="#128">设备到设备文件传输</a>
        * <a href="#129">OnSharedPreferenceChangeListener 的回调变更</a>
        * <a href="#1210">非 SDK 接口限制</a>
* <a href="#2">targetSdkVersion升级到30适配</a>

## <a name="1">行为变更</a>
### <a name="11">针对所有应用的行为变更</a>
Android官网相关文章链接：
https://developer.android.google.cn/about/versions/11/behavior-changes-all

以下行为变更将影响在 Android 11 上运行的所有应用，无论其采用哪种 targetSdkVersion 都不例外。您应该测试您的应用，然后根据需要进行修改，以适当地支持这些变更（如果适用）。
* <a href="#111">隐私设置</a>
* <a href="#112">应用使用情况统计信息</a>
* <a href="#113">针对 5G 的模拟器支持</a>
* <a href="#114">V1 版 Google 地图共享库已移除</a>
* <a href="#115">与其他应用交互</a>

#### <a name="111">隐私设置</a>
Android 11 引入了一些变更和限制来加强用户隐私保护，其中包括：

- [单次授权](https://developer.android.google.cn/about/versions/11/privacy/permissions#one-time)：让用户可以选择授予更多对位置信息、麦克风和摄像头的临时访问权限。

  从 Android 11 开始，每当应用请求与位置信息、麦克风或摄像头相关的权限时，面向用户的权限对话框会包含仅限这一次选项。如果用户在对话框中选择此选项，系统会向应用授予临时的单次授权。

  详细了解系统如何处理[单次授权](https://developer.android.google.cn/guide/topics/permissions/overview#one-time)。

  > **注意**：如果应用在[请求运行时权限](https://developer.android.google.cn/training/permissions/requesting)时已遵循最佳做法，您无需更改应用即可支持单次授权。

- [权限对话框的可见性](https://developer.android.google.cn/about/versions/11/privacy/permissions#dialog-visibility)

  一再拒绝某项权限表示用户希望“不再询问”。

  从 Android 11 开始，在应用安装到设备上后，如果用户在使用过程中多次针对某项特定的权限点按拒绝，那么在您的应用再次请求该权限时，用户将不会看到系统权限对话框。该操作表示用户希望“不再询问”。在之前的版本中，除非用户先前已选中“不再询问”对话框或选项，否则每当您的应用请求权限时，用户都会看到系统权限对话框。Android 11 中的这一行为变更旨在避免重复请求用户已选择拒绝的权限。

  > **注意**：如果您的应用已遵循[与权限相关的最佳做法](https://developer.android.google.cn/privacy/best-practices#permissions)，您无需更改您的应用即可支持此行为变更。

  详细了解如何在应用中[处理权限请求遭拒情况](https://developer.android.google.cn/training/permissions/requesting#handle-denial)。

- [数据访问审核](https://developer.android.google.cn/about/versions/11/privacy/data-access-auditing)

  深入了解您的应用在何处访问私密数据，无论是在您的应用自己的代码中，还是在依赖库的代码中。

  为了让应用及其依赖项访问用户私密数据的过程更加透明，Android 11 引入了数据访问审核功能。借助此流程得出的见解，您可以更好地识别可能出现的意外数据访问。您的应用可以注册 AppOpsManager.OnOpNotedCallback 实例，该实例可在每次发生以下任一事件时执行相应操作：

    - 应用的代码访问私密数据。为了帮助您确定应用的哪个逻辑部分调用了事件，您可以按归因标记审核数据访问。
    - 依赖库或 SDK 中的代码访问私密数据。

  如需了解详情，请参阅有关[如何审核对数据的访问权限](https://developer.android.google.cn/guide/topics/data/audit-access)的指南。

- [系统提醒窗口权限](https://developer.android.google.cn/about/versions/11/privacy/permissions#system-alert)

  根据请求自动向某些类型的应用授予 SYSTEM_ALERT_WINDOW 权限。此外，包含 ACTION_MANAGE_OVERLAY_PERMISSION intent 操作的 intent 始终会将用户转至系统设置中的屏幕。

  在 Android 11 中，向应用授予 SYSTEM_ALERT_WINDOW 权限的方式发生了一些变更。这些变更可以让权限的授予更有目的性，从而达到保护用户的目的。

  **根据请求自动向某些应用授予 SYSTEM_ALERT_WINDOW 权限**

  系统会根据请求自动向某些类型的应用授予 SYSTEM_ALERT_WINDOW 权限：

    - 系统会自动向具有 ROLE_CALL_SCREENING 且请求 SYSTEM_ALERT_WINDOW 的所有应用授予该权限。如果应用失去 ROLE_CALL_SCREENING，就会失去该权限。
    - 系统会自动向通过 MediaProjection 截取屏幕且请求 SYSTEM_ALERT_WINDOW 的所有应用授予该权限，除非用户已明确拒绝向应用授予该权限。当应用停止截取屏幕时，就会失去该权限。此用例主要用于游戏直播应用。

  这些应用无需发送 ACTION_MANAGE_OVERLAY_PERMISSION 以获取 SYSTEM_ALERT_WINDOW 权限，它们只需直接请求 SYSTEM_ALERT_WINDOW 即可。

  **MANAGE_OVERLAY_PERMISSION intent 始终会将用户转至系统权限屏幕**

  从 Android 11 开始，ACTION_MANAGE_OVERLAY_PERMISSION intent 始终会将用户转至**顶级设置**屏幕，用户可在其中授予或撤消应用的 SYSTEM_ALERT_WINDOW 权限。intent 中的任何 package: 数据都会被忽略。

  在更低版本的 Android 中，ACTION_MANAGE_OVERLAY_PERMISSION intent 可以指定一个软件包，它会将用户转至**应用专用屏幕**以管理权限。从 Android 11 开始将不再支持此功能，而是必须由用户先选择要授予或撤消哪些应用的权限。此变更可以让权限的授予更有目的性，从而达到保护用户的目的。

- [永久 SIM 卡标识符](https://developer.android.google.cn/training/articles/user-data-ids#mobile-service-subscriptions)

  在 Android 11 及更高版本中，使用 getIccId() 方法访问不可重置的 ICCID 受到限制。该方法会返回一个非 null 的空字符串。如需唯一标识设备上安装的 SIM 卡，请改用 getSubscriptionId() 方法。订阅 ID 会提供一个索引值（从 1 开始），用于唯一识别已安装的 SIM 卡（包括实体 SIM 卡和电子 SIM 卡）。除非设备恢复出厂设置，否则此标识符的值对于给定 SIM 卡是保持不变的。

如需了解详情，请参阅[隐私设置](https://developer.android.google.cn/about/versions/11/privacy)页面。
#### <a name="112">应用使用情况统计信息</a>
为了更好地保护用户，Android 11 将每个用户的应用使用情况统计信息存储在凭据加密存储空间中。因此，系统和任何应用都无法访问该数据，除非 isUserUnlocked() 返回 true，这发生在出现以下某种情况之后：

- 用户在系统启动后首次解锁其设备。
- 用户在设备上切换到自己的帐号。

如果您的应用已绑定到 UsageStatsManager 的实例，请检查您是否是在用户解锁其设备后在此对象上调用方法。如果并非如此，该 API 现在会返回 null 或空值。
#### <a name="113">针对 5G 的模拟器支持</a>
Android 11 添加了 5G API，使您的应用能够添加各种先进的功能。如需在添加这些功能时对其进行测试，您可以使用 Android SDK 模拟器的新功能。这项新功能是在模拟器版本 30.0.22 中添加的。选择 5G 网络设置可将 TelephonyDisplayInfo 设为 OVERRIDE_NETWORK_TYPE_NR_NSA，修改带宽估算值，还允许您设置按流量计费性，以验证您的应用是否会对 NET_CAPABILITY_TEMPORARILY_NOT_METERED 状态的变化做出适当的响应。
#### <a name="114">V1 版 Google 地图共享库已移除</a>
Android 11 中已完全移除 V1 版 Google 地图共享库。此库之前已被弃用，并已停止在 Android 10 中的应用中运行。对于搭载 Android 9（API 级别 28）或更低版本的设备，之前依赖于此共享库的应用应改用[适用于 Android 的 Google 地图 SDK](https://developers.google.cn/maps/documentation/android-sdk/intro)。

> **重要提示**：迁移到 Maps SDK for Android 后，请务必从应用清单文件的 \<uses-library> 元素中移除对 v1 版 Google 地图共享库的引用。应用无法再将 Google Play 过滤与 V1 版 Google 地图共享库和 \<uses-library> 元素一起使用。
#### <a name="115">与其他应用交互</a>
如果您的应用与其他应用分享内容 URI，相应 intent 必须至少设置以下 intent 标记中的一个，以便[授予对 URI 的访问权限](https://developer.android.google.cn/about/versions/11/privacy/package-visibility-use-cases#grant-uri-access)：FLAG_GRANT_READ_URI_PERMISSION 和 FLAG_GRANT_WRITE_URI_PERMISSION。这样一来，如果其他应用以 Android 11 为目标平台，相应应用仍可访问内容 URI。即使内容 URI 与不属于您的应用的内容提供程序相关联，您的应用也必须包含 intent 标记。

如果您的应用拥有已与内容 URI 相关联的内容提供程序，请确认[该内容提供程序未被导出](https://developer.android.google.cn/topic/security/best-practices#disallow-access-to-your-apps-content-providers)(`android:exported="false"`)。我们已建议采用这项安全最佳做法。

#### <a name="116">非 SDK 接口限制</a>
Android 11 包含更新后的受限制非 SDK 接口列表（基于与 Android 开发者之间的协作以及最新的内部测试）。在限制使用非 SDK 接口之前，我们会尽可能确保有可用的公开替代方案。

如果您的应用并非以 Android 11 为目标平台，那么其中一些变更可能不会立即对您产生影响。不过，虽然您目前可以使用一些非 SDK 接口（[具体取决于应用的目标 API 级别](https://developer.android.google.cn/distribute/best-practices/develop/restrictions-non-sdk-interfaces#list-names)），但只要您使用任何非 SDK 方法或字段，应用无法运行的风险终归较高。

如果您不确定自己的应用是否使用了非 SDK 接口，则可以[测试该应用](https://developer.android.google.cn/distribute/best-practices/develop/restrictions-non-sdk-interfaces#test-for-non-sdk)，进行确认。如果您的应用依赖于非 SDK 接口，您应该开始计划迁移到 SDK 替代方案。然而，我们知道某些应用具有使用非 SDK 接口的有效用例。如果您无法为应用中的功能找到无需使用非 SDK 接口的替代方案，则应[请求添加新的公共 API](https://developer.android.google.cn/distribute/best-practices/develop/restrictions-non-sdk-interfaces#feature-request)。

如需详细了解此 Android 版本中的变更，请参阅 [Android 11 中有关限制非 SDK 接口的更新](https://developer.android.google.cn/about/versions/11/non-sdk-11)。如需全面了解有关非 SDK 接口的详细信息，请参阅对[非 SDK 接口的限制](https://developer.android.google.cn/distribute/best-practices/develop/restrictions-non-sdk-interfaces)。

区分 SDK 接口和非 SDK 接口

一般而言，公共 SDK 接口是在 Android 框架[软件包索引](https://developer.android.google.cn/reference/packages)中记录的那些接口。非 SDK 接口的处理是 API 抽象出来的实现细节，因此这些接口可能会在不另行通知的情况下随时发生更改。

为了避免发生崩溃和意外行为，应用应仅使用 SDK 中经过正式记录的类。这也意味着当您的应用通过反射等机制与类互动时，不应访问 SDK 中未列出的方法或字段。

### <a name="12">2.针对target为30+应用的行为变更</a>

Android官网相关文章链接：
https://developer.android.google.cn/about/versions/11/behavior-changes-11

以下行为变更仅影响以 Android 11 或更高版本为目标平台的应用。如果您的应用将 targetSdkVersion 设为 30，您应酌情修改自己的应用，以便正确支持这些行为。

* <a href="#121">隐私设置</a>
    * 强制执行分区存储
    * 自动重置权限
    * 在后台访问位置信息的权限
    * 软件包可见性
* <a href="#122">来自后台的自定义消息框被屏蔽</a>
* <a href="#123">限制对 APN 数据库的读取访问</a>
* <a href="#124">无障碍服务</a>
    * 在清单文件中声明与 TTS(文字转语音) 引擎的交互
    * 在元数据文件中声明“无障碍”按钮使用情况
* <a href="#125">媒体 intent 操作需要系统默认相机</a>
* <a href="#126">应用打包和安装</a>
    * 压缩的资源文件
    * 现在需要 APK 签名方案 v2
* <a href="#127">Firebase JobDispatcher 和 GCMNetworkManager</a>
* <a href="#128">设备到设备文件传输</a>
* <a href="#129">OnSharedPreferenceChangeListener 的回调变更</a>
* <a href="#1210">非 SDK 接口限制</a>

#### <a name="121">隐私设置</a>
* [强制执行分区存储](https://developer.android.google.cn/about/versions/11/privacy/storage#scoped-storage)

  对外部存储目录的访问仅限于应用专用目录，以及应用已创建的特定类型的媒体。

* [自动重置权限](https://developer.android.google.cn/about/versions/11/privacy/permissions#auto-reset)

  如果用户几个月未与应用互动，系统会自动重置应用的敏感权限。

* [在后台访问位置信息的权限](https://developer.android.google.cn/about/versions/11/privacy/location#background-location)

  用户必须转到系统设置，才能向应用授予在后台访问位置信息的权限。

* [软件包可见性](https://developer.android.google.cn/about/versions/11/privacy/package-visibility)

  当应用查询设备上已安装应用的列表时，系统会过滤返回的列表。

如需了解详情，请参阅[隐私设置](https://developer.android.google.cn/about/versions/11/privacy)页面。

#### <a name="122">来自后台的自定义消息框被屏蔽</a>
出于安全方面的考虑，同时也为了保持良好的用户体验，如果包含自定义视图的消息框是以 Android 11 或更高版本为目标平台的应用从后台发送的，系统会屏蔽这些消息框。请注意，仍允许使用文本消息框；此类消息框是使用 Toast.makeText() 创建的，并不调用 setView()。

如果您的应用仍尝试从后台发布包含自定义视图的消息框，系统不会向用户显示相应的消息，而是会在 logcat 中记录以下消息：

> W/NotificationService: Blocking custom toast from package \
>   <package> due to package not in the foreground

#### <a name="123">限制对 APN 数据库的读取访问</a>
以 Android 11 为目标平台的应用现在必须具备 Manifest.permission.WRITE_APN_SETTINGS 特权，才能读取或访问电话提供程序 APN(即“接入点名称”设置，全称是Access Point Name，是用户在通过手机上网时必须配置的一个参数，它决定了用户手机通过哪种接入方式来访问移动网络。) 数据库。如果在不具备此权限的情况下尝试访问 APN 数据库，会生成安全异常。
#### <a name="124">无障碍服务</a>
* 在清单文件中声明与 TTS(文字转语音) 引擎的交互

  由于[软件包可见性](https://developer.android.google.cn/about/versions/11/privacy/package-visibility)发生了变更，因此以 Android 11 为目标平台且与文字转语音 (TTS) 引擎交互的应用需要将以下 <queries> 元素添加到其清单文件中：
```java
 <queries>
  <intent>
    <action
       android:name="android.intent.action.TTS_SERVICE" />
  </intent>
</queries>
```
* 在元数据文件中声明“无障碍”按钮使用情况

  从 Android 11 开始，您的无障碍服务无法在运行时声明与[系统的“无障碍”按钮相关联](https://developer.android.google.cn/guide/topics/ui/accessibility/service#button)。如果您将 AccessibilityServiceInfo.FLAG_REQUEST_ACCESSIBILITY_BUTTON 附加到 AccessibilityServiceInfo 对象的 flags 属性，框架就不会将“无障碍”按钮回调事件传递给您的服务。

  如需在无障碍服务中收到无障碍回调事件，请使用无障碍服务元数据文件声明您的服务与“无障碍”按钮的关联。在 accessibilityFlags 属性的定义中添加 flagRequestAccessibilityButton 值。无障碍服务元数据文件的常用位置为 res/raw/accessibilityservice.xml。

#### <a name="125">媒体 intent 操作需要系统默认相机</a>
从 Android 11 开始，只有预装的系统相机应用可以响应以下 intent 操作：

- android.media.action.VIDEO_CAPTURE
- android.media.action.IMAGE_CAPTURE
- android.media.action.IMAGE_CAPTURE_SECURE

如果有多个预装的系统相机应用可用，系统会显示一个对话框，供用户选择应用。如果您希望自己的应用使用特定的第三方相机应用来代表其捕获图片或视频，可以通过为 intent 设置软件包名称或组件来使这些 intent 变得明确。
#### <a name="126">应用打包和安装</a>
* 压缩的资源文件

  如果以 Android 11（API 级别 30）或更高版本为目标平台的应用包含压缩的 resources.arsc 文件或者如果此文件未按 4 字节边界对齐，应用将无法安装。如果存在其中任意一种情况，系统将无法对此文件进行内存映射。无法进行内存映射的资源表必须读入 RAM 中的缓冲区，从而给系统造成不必要的内存压力，并大大增加设备的 RAM 使用量。

* 现在需要 APK 签名方案 v2

  对于以 Android 11（API 级别 30）为目标平台，且目前仅使用 APK 签名方案 v1 签名的应用，现在还必须使用 [APK 签名方案 v2](https://source.android.google.cn/security/apksigning/v2) 或更高版本进行签名。用户无法在搭载 Android 11 的设备上安装或更新仅通过 APK 签名方案 v1 签名的应用。

  如需验证您的应用是否已使用 APK 签名方案 v2 或更高版本进行签名，您可以在命令行中使用 [Android Studio](https://developer.android.google.cn/studio/publish/app-signing#sign_release) 或 [apksigner](https://developer.android.google.cn/studio/command-line/apksigner) 工具。

  > 注意：为支持运行旧版 Android 的设备，除了使用 APK 签名方案 v2 或更高版本为您的 APK 签名之外，您还应继续使用 APK 签名方案 v1 进行签名。
#### <a name="127">Firebase JobDispatcher 和 GCMNetworkManager</a>
如果您的应用以 API 级别 30 或更高级别为目标平台，在搭载 Android 6.0（API 级别 23）或更高版本的设备上会停用 Firebase JobDispatcher 和 GcmNetworkManager API 调用。如需了解迁移，请参阅[从 Firebase JobDispatcher 迁移到 WorkManager](https://developer.android.google.cn/topic/libraries/architecture/workmanager/migrating-fb) 和[从 GCMNetworkManager 迁移到 WorkManager](https://developer.android.google.cn/topic/libraries/architecture/workmanager/migrating-gcm)。
#### <a name="128">设备到设备文件传输</a>
如果您的应用以 Android 11 或更高版本为目标平台，您将无法使用 allowBackup 属性停用应用文件的设备到设备迁移。系统会自动启用此功能。

不过，即使您的应用以 Android 11 或更高版本为目标平台，您也可以通过将 allowBackup 属性设为 false 来停用应用文件的云端备份和恢复。
#### <a name="129">OnSharedPreferenceChangeListener 的回调变更</a>
对于以 Android 11（API 级别 30）为目标平台的应用，现在每次调用 Editor.clear 时，都会使用 null 键回调 OnSharedPreferenceChangeListener.onSharedPreferenceChanged。
#### <a name="1210">非 SDK 接口限制</a>
Android 11 包含更新后的受限制非 SDK 接口列表（基于与 Android 开发者之间的协作以及最新的内部测试）。在限制使用非 SDK 接口之前，我们会尽可能确保有可用的公开替代方案。

如果您的应用并非以 Android 11 为目标平台，那么其中一些变更可能不会立即对您产生影响。不过，虽然您目前可以使用一些非 SDK 接口（[具体取决于应用的目标 API 级别](https://developer.android.google.cn/distribute/best-practices/develop/restrictions-non-sdk-interfaces#list-names)），但只要您使用任何非 SDK 方法或字段，应用无法运行的风险终归较高。

如果您不确定自己的应用是否使用了非 SDK 接口，则可以[测试该应用](https://developer.android.google.cn/distribute/best-practices/develop/restrictions-non-sdk-interfaces#test-for-non-sdk)，进行确认。如果您的应用依赖于非 SDK 接口，您应该开始计划迁移到 SDK 替代方案。然而，我们知道某些应用具有使用非 SDK 接口的有效用例。如果您无法为应用中的功能找到无需使用非 SDK 接口的替代方案，则应[请求添加新的公共 API](https://developer.android.google.cn/distribute/best-practices/develop/restrictions-non-sdk-interfaces#feature-request)。

如需详细了解此 Android 版本中的变更，请参阅 [Android 11 中有关限制非 SDK 接口的更新](https://developer.android.google.cn/about/versions/11/non-sdk-11)。如需全面了解有关非 SDK 接口的详细信息，请参阅对[非 SDK 接口的限制](https://developer.android.google.cn/distribute/best-practices/develop/restrictions-non-sdk-interfaces)。

区分 SDK 接口和非 SDK 接口

一般而言，公共 SDK 接口是在 Android 框架[软件包索引](https://developer.android.google.cn/reference/packages)中记录的那些接口。非 SDK 接口的处理是 API 抽象出来的实现细节，因此这些接口可能会在不另行通知的情况下随时发生更改。

为了避免发生崩溃和意外行为，应用应仅使用 SDK 中经过正式记录的类。这也意味着当您的应用通过反射等机制与类互动时，不应访问 SDK 中未列出的方法或字段。

## <a name="2">targetSdkVersion升级到30适配</a>

### References
1. [Android 分区存储常见问题解答](https://mp.weixin.qq.com/s/CRF5EK_GAdqB6XZnOc7PyA)
2. [Android 11 适配指北，你适配了吗？](https://mp.weixin.qq.com/s/vwbnZPAFKg1rMYUkHxpirQ)
3. [Android 10、11分区存储适配踩坑总结](https://mp.weixin.qq.com/s/l6tk2xDCWBdZgQmeOCbnfg)

