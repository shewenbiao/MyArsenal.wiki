## List
* <a href="#1">行为变更</a>
    * <a href="#11">1.针对所有应用的行为变更</a>
        * <a href="#111">Go 设备上的 SYSTEM_ALERT_WINDOW</a>
        * <a href="#112">关于以旧版 Android 系统为目标平台的应用的警告</a>
        * <a href="#113">应用使用情况</a>
        * <a href="#114">HTTPS 连接变更</a>
        * <a href="#115">android.preference 库已弃用</a>
        * <a href="#116">ZIP 文件实用程序库变更</a>
    * <a href="#12">2.针对target为29+应用的行为变更</a>
* <a href="#2">targetSdkVersion升级到29适配</a>

## <a name="1">1.行为变更</a>
### <a name="11">1.针对所有应用的行为变更</a>
* <a href="#111">Go 设备上的 SYSTEM_ALERT_WINDOW</a>
* <a href="#112">关于以旧版 Android 系统为目标平台的应用的警告</a>
* <a href="#113">应用使用情况</a>
* <a href="#114">HTTPS 连接变更</a>
* <a href="#115">android.preference 库已弃用</a>
* <a href="#116">ZIP 文件实用程序库变更</a>

Android官网链接：https://developer.android.google.cn/about/versions/10/behavior-changes-all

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


### <a name="12">2.针对target为29+应用的行为变更</a>

## <a name="2">2.targetSdkVersion升级到29适配</a>