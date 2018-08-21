# ANRs
    当Android应用程序的UI线程被阻塞太长时间，会触发“应用程序无响应”（ANR）错误。 如果应用程序位于前台，系统会向用户显示一个对话框，如图1所示.ANR对话框使用户有机会强制退出应用程序。
![Figure 1. ANR dialog displayed to the user  Figure 1. ANR dialog displayed to the user ](https://github.com/shewenbiao/MyArsenal/blob/master/anr-example-framed.png)

# What triggers ANR?
    通常，如果应用程序无法响应用户输入，系统将显示ANR。例如，如果应用程序在UI线程上在某些I/O操作（通常是网络访问）上阻塞了，则系统无法处理用户输入事件。或许应用程序在主线程上花费太多时间构建精心设计内存结构或计算游戏中的下一步行动。
    在任何情况下， 你的应用不应该在UI线程上执行耗时工作，而是创建worker thread并在worker thread中完成。
    在Android中，应用程序响应性由活动管理器和Window Manager系统服务监视。当Android检测到以下某种情况时，它将显示特定应用程序的ANR对话框：  
    * 在5秒内无响应输入事件（如按键或屏幕触摸事件）。
    * BroadcastReceiver尚未在10秒内完成执行。
