# ANRs
当Android应用程序的UI线程被阻塞太长时间，会触发“应用程序无响应”（ANR）错误。 如果应用程序位于前台，系统会向用户显示一个对话框，如图1示.ANR对话框使用户有机会强制退出应用程序。

![Figure 1. ANR dialog displayed to the user  Figure 1. ANR dialog displayed to the user ](https://github.com/shewenbiao/MyArsenal/blob/master/anr-example-framed.png)
***
# What triggers ANR?
通常，如果应用程序无法响应用户输入，系统将显示ANR。例如，如果应用程序在UI线程上在某些I/O操作（通常是网络访问）上阻塞了，则系统无法处理用户输入事件。或许应用程序在主线程上花费太多时间构建精心设计内存结构或计算游戏中的下一步行动。

在任何情况下， 你的应用不应该在UI线程上执行耗时工作，而是创建worker thread并在worker thread中完成。 

在Android中，应用程序响应性由活动管理器和Window Manager系统服务监视。当Android检测到以下某种情况时，它将显示特定应用程序的ANR对话框：  
 * 在5秒内无响应输入事件（如按键或屏幕触摸事件）。
 * BroadcastReceiver没有在10秒内完成执行。
***
# Detect and diagnose problems
Android提供了多种方法让您知道您的应用存在问题，并帮助您进行诊断。 如果您已经发布了应用程序，Android vitals可以提醒您问题正在发生，并且有一些诊断工具可以帮助您找到问题。

## Android vitals
当您的应用显示过多的ANR时，Android vitals可以通过[Play Console](https://play.google.com/apps/publish/signup/)提醒您，以帮助提高应用的性能。 Android vitals认为ANR过多：
 * Exhibits at least one ANR in at least 0.47% of its daily sessions.
 * Exhibits 2 or more ANRs in at least 0.24% of its daily sessions.

A daily session refers to a day in which your app was used. 

有关Google Play如何收集Android重要数据的信息，请参阅[Play Console](https://play.google.com/apps/publish/signup/)文档。
***
## Diagnosing ANRs
常见引起ANRs的原因:
 1. 应用程序在主线程上执行涉及I/O的操作。
 2. 应用程序正在主线程上进行长时间的计算。
 3. 主线程正在对另一个进程执行同步绑定调用，而其他进程需要很长时间才能返回。
 4. 主线程与另一个线程处于死锁状态。 有关更多信息，请参阅[Deadlock on Wikipedia.](https://en.wikipedia.org/wiki/Deadlock)。

The following techniques can help you find out which of these causes is causing your ANRs.

### Strict mode
使用[StrictMode](https://developer.android.google.cn/reference/android/os/StrictMode)可以帮助您在开发应用程序时在主线程上查找错误的I/O操作。 您可以在application or activity中使用[StrictMode](https://developer.android.google.cn/reference/android/os/StrictMode)。
### Enable background ANR dialogs
Android显示应用程序的ANR对话框，只有在设备的开发人员选项中启用了显示所有ANR时，才需要花费太长时间来处理广播消息。 因此，后台ANR对话框并不总是显示给用户，但应用程序仍可能遇到性能问题。
### Traceview
您可以使用Traceview对正在运行的应用程序进行跟踪，并确定主线程忙碌的位置。 有关如何使用Traceview的信息，请参阅[Profiling with Traceview and dmtracedump](https://developer.android.google.cn/studio/profile/traceview.html)
### Pull a traces file
Android在遇到ANR时会存储跟踪信息。 在较旧的OS版本中，设备上有一个/data/anr/traces.txt文件。 在较新的OS版本中，有多个/data/anr/anr_ *文件。 您可以以root身份使用[Android Debug Bridge (adb)](https://developer.android.google.cn/studio/command-line/adb.html)从设备或模拟器访问ANR信息：

`adb root`

`adb shell ls /data/anr`

`adb pull /data/anr/<filename>`

您可以使用设备上的Take bug report开发人员选项或开发计算机上的adb bugreport命令从物理设备捕获错误报告。 有关更多信息，请参阅[Capture and read bug reports.](https://developer.android.google.cn/studio/debug/bug-report.html)

***
# Fix the problems
确定问题后，可以使用本节中的提示来修复常见问题。
## Slow code on the main thread
确定在主线程中耗时超过5秒的代码位置。 在您的应用中查找可疑use cases并尝试重现ANR。




