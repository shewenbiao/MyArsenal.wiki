## List
* <a href="#1">1. What's New in Android</a>
* <a href="#2">2. What's New in Android Development Tools</a>
* <a href="#3">3. What's New in the Android Studio Build System</a>


## <a name="1">1. What's New in Android</a>

[视频链接](https://youtu.be/td3Kd7fOROw)

### 1.1 Bubbles
气泡是 Android Q 中的一项新功能。借助气泡，用户可以轻松地在设备上的任何位置进行多任务处理。气泡内置于“通知”系统中。它们会浮动在其他应用内容上层，并会跟随用户转到任意位置。气泡可以展开以显示应用功能和信息，并可在不使用时折叠起来。

当设备处于已锁定状态或“显示屏始终保持开启状态”处于活动状态时，气泡就会像往常的通知那样显示。

气泡是一种可以选择停用的功能。在应用显示其第一个气泡时，系统会显示一个权限对话框，其中提供两个选项：
* 屏蔽来自您的应用的所有气泡 - 通知不会被屏蔽，但永远不会显示为气泡
* 允许来自您的应用的所有气泡 - 通过 BubbleMetaData 发送的所有通知都会显示为气泡

![bubbles_screenshot](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/bubbles-screenshot.png)

最佳做法

* 气泡会占用屏幕空间并遮盖其他应用内容。仅当非常需要显示气泡（例如进行中的通信）或用户明确要求为某些内容显示气泡时，才将通知发送为气泡。
* 请注意，用户可以停用气泡。在这种情况下，气泡通知会显示为一般通知。您应该始终确保您的气泡通知也可以作为一般通知使用。
* 从气泡启动的进程（例如 Activity 和对话框）会显示在气泡容器中。这意味着气泡可以有任务堆栈。如果您的气泡中有很多功能或导航，情况就会变得很复杂。我们建议您尽量让功能保持具体且不复杂。

[气泡的使用](https://developer.android.com/preview/features/bubbles)

### 1.2 Sharing improvements
在Android Q 中将 [Direct Share API](https://developer.android.com/about/versions/marshmallow/android-6.0#direct-share) 替换为新的 [Sharing Shortcuts API](https://developer.android.com/preview/features/sharing)。现有的“直接共享”机制将继续有效，但优先级低于所有使用新版 API 的应用。

Sharing Shortcuts API 允许应用提前发布直接共享目标，而不是被动地按需检索结果。这就是 [ShortcutManager](https://developer.android.com/guide/topics/ui/shortcuts/managing-shortcuts) 的工作原理。由于这两个 API 类似，因此我们扩展了 [ShortcutInfo API](https://developer.android.com/reference/android/content/pm/ShortcutInfo) 以让这两个功能更易于使用。借助新版 API，您可以直接将类别或人员分配到共享目标。在同一应用更新共享目标或此应用被卸载之前，这些共享目标会一直保留在系统中

示例代码：[SharingShortcuts](https://github.com/googlesamples/android-SharingShortcuts)


![Share Sheet](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-22%20%E4%B8%8B%E5%8D%888.19.32.png)

### 1.3 Dark theme

原文链接（https://developer.android.com/preview/features/darktheme）

Android Q提供了一个新的Dark主题，适用于Android系统UI和设备上运行的应用程序。

Dark theme有很多好处：

* 可以大幅减少用电量（取决于设备的屏幕技术）。
* 提高低视力用户和对强光敏感的用户的可视性。
* 使任何人都可以在光线不足的环境中使用设备。

在Android Q中，有三种方法可以启用Dark主题：

* 新的系统设置（设置 - >显示 - >主题）允许用户启用Dark主题。
* 新的Quick Settings tile允许用户从通知托盘中快速切换主题（一旦启用Quick Settings）。
* 在Pixel设备上，Battery Saver模式还可以同时启用Dark主题。 其他OEM可能支持也可能不支持此行为。


**Supporting Dark theme in your app**

***

In order to support Dark theme, you must set your app's theme (usually found in res/values/styles.xml) to inherit from a DayNight theme:

`<style name="AppTheme" parent="Theme.AppCompat.DayNight">`

You can also use MaterialComponents' dark theming:

`<style name="AppTheme" parent="Theme.MaterialComponents.DayNight">`

这将应用程序的主题与系统控制的夜间模式联系起来，并为应用程序提供默认的Dark主题（启用时）。

**注意的点：**

您的主题和样式应避免使用硬编码颜色或旨在在Light theme主题下使用的图标。 您应该使用主题属性（首选）或夜间限定资源。

以下是要了解的两个最重要的主题属性：

* ？android：attr / textColorPrimary这是一种通用的文本颜色。 它在Light主题中接近黑色，在Dark主题上接近白色。 包含一个disable状态。
* ？attr / colorControlNormal通用图标颜色。 包含一个disable状态。

建议使用Material Design Components，因为它的颜色主题系统（例如主题属性？attr / colorSurface和？attr / colorOnSurface）可以轻松访问合适的颜色。 当然，您可以在主题中自定义这些属性。

**Force Dark**

***

Android Q提供Force Dark，这是开发人员快速实现Dark主题的功能，无需明确设置DayNight主题。

Force Dark分析以Light theme为主题的应用程序的每个View，并在绘制到屏幕之前自动应用Dark主题。 通过使用 Force Dark可以减少开发在实现Dark主题所需的时间。

应用必须通过在应用主题中设置android：forceDarkAllowed =“true”来使用Force Dark。 此属性设置在所有系统和AndroidX提供的Light theme主题上，例如Theme.Material.Light。 当您使用Force Dark时，您应该确保彻底测试您的应用并根据需要排除一些view。

如果您的应用使用dark theme（例如Theme.Material），则Fore Dark不会生效。 同样，如果您的应用主题继承自DayNight主题，也不会应用Force Dark。

**Disabling Force Dark on a view**

Force Dark can be controlled on specific views with the android:forceDarkAllowed layout attribute or with `setForceDarkAllowed()`.

### 1.4 Notification actions
![notifications_action](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-22%20%E4%B8%8B%E5%8D%888.23.17.png)

### 1.5 Gesture navigation

Android Q引入了完全手势系统导航的选项。 应用开发者应该为准备此功能做两件事：

* [将应用内容从边缘扩展到边缘](https://developer.android.com/preview/features/gesturalnav#edge-to-edge)。
* [处理冲突的app手势](https://developer.android.com/preview/features/gesturalnav#conflicting-gestures)。

![gesture_navigation](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-23%20%E4%B8%8B%E5%8D%882.54.17.png)

### 1.6 Playback capture
Android Q 包含一个新的 AudioPlaybackCapture API。应用可以借助此 API 复制其他应用正在播放的音频。该功能类似于屏幕采集，但针对的是音频。主要用例是影音在线播放应用，这些应用希望捕获游戏当前播放的音频。

![playback_capture](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-23%20%E4%B8%8B%E5%8D%884.30.33.png)

关于捕获音频的具体使用，见https://developer.android.com/preview/features/playback-capture

### 1.7 ANGLE
Android设备上的不同硬件供应商提供了许多OpenGL ES驱动程序。这会导致这些驱动程序的行为不一致。这也意味着错误修复通常不会传播到所有设备，并有助于导致OpenGL ES生态系统的碎片化。

随着Android Q的发布，Android开发人员和合作伙伴可以选择使用ANGLE运行，这是Chrome组织中的一个项目，它将ES层叠在Vulkan之上，而不是使用供应商提供的ES驱动程序。

当ANGLE可用时，开发人员和OEM可以决定特定应用程序是否应该使用ANGLE。由于完整的OpenGL驱动程序需要时间，因此Android Q引入了一个选择加入选项，让开发人员可以逐步进行转换。 ANGLE将随着时间的推移而更新，引入更多OpenGL功能，错误修复和性能优化。 Android Q引入了两项新功能，可帮助您根据每个应用评估和选择ANGLE：

为了在开发人员级别评估ANGLE，Android Q包含一个开发人员选项设置，允许开发人员指定非核心应用程序应该与ANGLE一起运行。

当Android Q发布时，ANGLE APK将包含一个配置文件，指示哪些应用程序应该或不应该使用ANGLE。

[How to select ANGLE](https://developer.android.com/preview/features/angle#select-angle)

### 1.8 CameraX
![CameraX](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-22%20%E4%B8%8B%E5%8D%889.04.55.png)
### 1.9 ViewBindings
![ViewBindings_1](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-22%20%E4%B8%8B%E5%8D%889.19.44.png)

![ViewBindings_2](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-22%20%E4%B8%8B%E5%8D%889.23.30.png)
### 1.10 External Storage
![External Storage](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-23%20%E4%B8%8B%E5%8D%885.23.24.png)

更多详情见：https://developer.android.com/preview/privacy/scoped-storage
### 1.11 Background Activity Starts
Android Q限制了应用何时可以start activities。 此行为更改有助于最大限度地减少用户的中断，并使用户更好地控制屏幕上显示的内容。

此行为更改适用于在Android Q上运行的所有应用，甚至是针对Android 9（API级别28）或更低级别的应用。 此外，即使您的应用面向Android 9或更低版本且最初安装在运行Android 9或更低版本的设备上，在设备升级到Android Q后，行为更改仍会生效。

实际上，大多数应用程序都不受此更改的影响。

![Background Activity Starts](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-23%20%E4%B8%8B%E5%8D%885.07.21.png)

更多详情见：https://developer.android.com/preview/privacy/background-activity-starts

### 1.12 Camera & Connectivity

Changes affecting all apps
***

The following change affects all apps running on Android Q, even if they target Android 9 (API level 28) or lower.

**访问所有camera信息需要请求权限**

Android Q更改了默认情况下getCameraCharacteristics（）方法返回的信息。 特别是，您的应用必须具有CAMERA权限才能访问此方法的返回值中包含的潜在设备特定元数据。

如果您的应用没有CAMERA权限，则无法访问以下信息：

* ANDROID_LENS_POSE_ROTATION
* ANDROID_LENS_POSE_TRANSLATION
* ANDROID_LENS_INTRINSIC_CALIBRATION
* ANDROID_LENS_RADIAL_DISTORTION
* ANDROID_LENS_POSE_REFERENCE
* ANDROID_LENS_DISTORTION
* ANDROID_LENS_INFO_HYPERFOCAL_DISTANCE
* ANDROID_LENS_INFO_MINIMUM_FOCUS_DISTANCE
* ANDROID_SENSOR_REFERENCE_ILLUMINANT1
* ANDROID_SENSOR_REFERENCE_ILLUMINANT2
* ANDROID_SENSOR_CALIBRATION_TRANSFORM1
* ANDROID_SENSOR_CALIBRATION_TRANSFORM2
* ANDROID_SENSOR_COLOR_TRANSFORM1
* ANDROID_SENSOR_COLOR_TRANSFORM2
* ANDROID_SENSOR_FORWARD_MATRIX1
* ANDROID_SENSOR_FORWARD_MATRIX2

Changes affecting apps targeting Android Q
***

The following changes affect apps only if they target Android Q.

**启用和禁用Wi-Fi的限制**

针对Android Q的应用无法启用或停用Wi-Fi。 WifiManager.setWifiEnabled（）方法始终返回false。

如果需要，请使用[Settings Panel](https://developer.android.com/preview/features#settings-panels)提示用户启用和禁用Wi-Fi。

![Connectivity](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-23%20%E4%B8%8B%E5%8D%885.19.59.png)

更多详情见：https://developer.android.com/preview/privacy/camera-connectivity

### 1.13 Settings Panel
![Settings Panel](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-23%20%E4%B8%8B%E5%8D%885.20.49.png)
### 1.14 Architecture Components
![Architecture_Component](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-22%20%E4%B8%8B%E5%8D%889.03.12.png)
### 1.15 ViewPager2
![ViewPager2](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-22%20%E4%B8%8B%E5%8D%889.18.57.png)

### 1.16 App access to device location
Android Q让用户可以更好地控制应用何时可以访问设备位置。 当在Android Q上运行的应用程序请求位置访问时，用户会看到如下图所示的对话框。此对话框允许用户授予对两个不同范围的位置访问权限：使用应用期间（仅限前台）或任何时候（前台和后台）。

![Request Location](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-23%20%E4%B8%8B%E5%8D%886.18.41.png)

为了支持用户对应用访问位置信息的额外控制，Android Q引入了新的位置权限ACCESS_BACKGROUND_LOCATION。 与现有的ACCESS_FINE_LOCATION和ACCESS_COARSE_LOCATION权限不同，新权限仅影响应用在后台运行时对位置的访问权限。

更多详情见：https://developer.android.com/preview/privacy/device-location

## <a name="2">2. What's New in Android Development Tools</a>
## <a name="3">3. What's New in the Android Studio Build System</a>
### 3.1 Workers
首先看下Android Gradle Plugin的多线程模式
* 子模块可以并行构建
* 一些任务通过JDK的executor service来分配工作量
* 单个模块的多个任务只能按顺序运行

从第三点就能看出来单个模块多个任务不能并行运行，这样明显影响build的效率。因此引入了Workers. Workers能够使单个模块的多个任务并行运行，提高build的效率

![workers1](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%889.44.07.png)
上图中分别为TaskB和TaskC创建了一个worker, 两个任务可并行运行，TaskC无需等待TaskB运行完成

**使能workers**
![workers2](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%889.45.15.png)

### 3.2 Artifact Transforms

* 与Gradle合作以获得更快的transform APIs
* 通过更好的调度改进并行化
* 启用预先dexded库的缓存

![Artifact Transforms1](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%889.46.20.png)

以下是Artifact Transforms和没有Artifact Transforms的区别，有Artifact Transforms的情况下，clean build速度提高了15%

![Artifact Transforms2](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-26%20%E4%B8%8A%E5%8D%882.37.57.png)

![Artifact Transforms3]
(https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-26%20%E4%B8%8A%E5%8D%882.37.33.png)

### 3.3 Lazy Task Configuration
![Lazy Task Configuration](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8810.56.21.png)

![Lazy Task Configuration2](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8810.56.41.png)

### 3.4 Incremental annotation processor
![incremental annotations](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%889.52.16.png)

### 3.5 Kotlin annotation processor

![Kotlin annotation](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8810.16.13.png)

### 3.6 Improve Sync
![improve sync](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8810.17.31.png)

### 3.7 Apply Change
![Apply Change](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8811.28.51.png)

### 3.8 Improved build output
![improved build output](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8811.29.42.png)

![improved build output2](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8811.30.54.png)

### 3.9 Build Speed

**3.9.1 Internal benchmarks**

为了在内部测量构建速度，使用一组基准测试，如下图所示

![internal benchmarks](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8811.33.09.png)

以下是测试的数据对比

Code Change

![Code Change](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8811.38.27.png)

![Code Change2](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8811.39.49.png)

Resource Change

![Resource Change](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8811.40.59.png)

![Resource Change2](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-26%20%E4%B8%8A%E5%8D%881.45.36.png)

**3.9.2 Example: Spotify**

![Spotify](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8811.44.11.png)

Spotify(incremental)

![Spotify incremental](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-26%20%E4%B8%8A%E5%8D%881.52.21.png)

Spotify(cached)

![Spotify Cached](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8811.47.06.png)

**3.9.3 Continued improvements**

![Continued improvements](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8810.27.52.png)

**3.9.4 Speed attribution**

![Speed attribution](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8810.28.47.png)

**3.9.5 Free tools**

![Free tools](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8810.36.58.png)

Gradle Scan: It will give you information about why the tasks run, what were the dependencies.(它将为您提供有关任务运行原因，依赖项的信息。)

Gradle Profiler: It will give you information about why your task ran and all that kind of stuff.(它将为您提供有关您的任务运行原因和所有类型的信息。)

**3.9.6 Chrome trace**

![Chrome trace](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-26%20%E4%B8%8A%E5%8D%882.24.49.png)

How to enable Chrome trace

![enable chrome trace](https://github.com/shewenbiao/MyArsenal/blob/master/google_io_2019_img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-06-24%20%E4%B8%8B%E5%8D%8810.40.58.png)
