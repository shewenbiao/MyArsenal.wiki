开发中遇到的问题和总结

# 1. Can NoticationManager.notify() be called from a worker thread?
从工作线程更新通知是可以接受的，因为通知不会存在于应用程序的进程中，因此您不会直接更新其UI。通知在系统进程中维护，通知的UI通过RemoteViews（[doc](http://developer.android.com/reference/android/widget/RemoteViews.html)）进行更新，RemoteViews允许操作由您自己以外的进程维护的视图层次结构。如果你查看Notification.Builder的[源代码](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/app/Notification.java#L1420)，你会发现它最终构建了一个RemoteViews。

如果您查看RemoteViews的[源代码](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/widget/RemoteViews.java)，您会看到当您操作视图时，它实际上只是创建一个Action（[source](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/widget/RemoteViews.java#L193)）对象并将其添加到要处理的队列中。 Action是一个Parcelable，它最终通过IPC发送到拥有Notification视图的进程，在那里它可以解压缩值并按照指示更新视图......在它自己的UI线程上。