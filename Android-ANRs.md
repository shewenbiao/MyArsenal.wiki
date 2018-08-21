# ANRs
当Android应用程序的UI线程被阻塞太长时间，会触发“应用程序无响应”（ANR）错误。 如果应用程序位于前台，系统会向用户显示一个对话框，如图1所示.ANR对话框使用户有机会强制退出应用程序。
![Figure 1. ANR dialog displayed to the user  Figure 1. ANR dialog displayed to the user ](https://github.com/shewenbiao/MyArsenal/blob/master/anr-example-framed.png)

# What triggers ANR?
通常，如果应用程序无法响应用户输入，系统将显示ANR。例如，如果应用程序阻止UI线程上的某些I / O操作（通常是网络访问），则系统无法处理传入的用户输入事件。或许应用程序花费太多时间构建精心设计的内存结构或计算UI线程中游戏中的下一步行动。确保这些计算有效是非常重要的，但即使最有效的代码仍然需要时间来运行。

在您的应用程序执行可能冗长的操作的任何情况下，您不应该在UI线程上执行工作，而是创建工作线程并在那里完成大部分工作。这使UI线程（驱动用户界面事件循环）保持运行，并阻止系统断定您的代码已冻结。因为这种线程通常是在类级别完成的，所以您可以将响应性视为类问题。 （将其与基本代码性能进行比较，这是方法级别的考虑因素。）

在Android中，应用程序响应性由活动管理器和Window Manager系统服务监视。当Android检测到以下某种情况时，它将显示特定应用程序的ANR对话框：