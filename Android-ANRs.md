# ANRs
当Android应用程序的UI线程被阻塞太长时间，会触发“应用程序无响应”（ANR）错误。 如果应用程序位于前台，系统会向用户显示一个对话框，如图1示.ANR对话框使用户有机会强制退出应用程序。

![Figure 1. ANR dialog displayed to the user  Figure 1. ANR dialog displayed to the user ](https://github.com/shewenbiao/MyArsenal/blob/master/anr-example-framed.png)
***
# What triggers ANR?
通常，如果应用程序无法响应用户输入，系统将显示ANR。例如，如果应用程序在UI线程上在某些I/O操作（通常是网络访问）上阻塞了，则系统无法处理用户输入事件。或许应用程序在主线程上花费太多时间构建精心设计内存结构或计算游戏中的下一步移动。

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

```java
adb root

adb shell ls /data/anr

adb pull /data/anr/<filename>
```

您可以使用设备上的Take bug report开发人员选项或开发计算机上的adb bugreport命令从物理设备捕获错误报告。 有关更多信息，请参阅[Capture and read bug reports.](https://developer.android.google.cn/studio/debug/bug-report.html)

***
# Fix the problems
确定问题后，可以使用本节中的提示来修复常见问题。
## Slow code on the main thread
确定在主线程中耗时超过5秒的代码位置。 在您的应用中查找可疑的use cases并尝试重现ANR。

For example, figure 2 shows a Traceview timeline where the main thread is busy for more than 5 seconds.
![Traceview timeline showing a busy main thread](https://github.com/shewenbiao/MyArsenal/blob/master/QQ%E6%88%AA%E5%9B%BE20180824161952.png)

Figure 2 shows us that most of the offending code happens in the onClick(View) handler, as shown in the following code example:

```java
@Override
public void onClick(View view) {
    // This task runs on the main thread.
    BubbleSort.sort(data);
}
```

In this case, you should move the work that runs in the main thread to a worker thread. The Android Framework includes classes that can help to move the task to a worker thread, for more information, see Helper classes for threading. The following code shows how to use AsyncTask helper class to process the task on a worker thread:

```java
@Override
public void onClick(View view) {
   // The long-running operation is run on a worker thread
   new AsyncTask<Integer[], Integer, Long>() {
       @Override
       protected Long doInBackground(Integer[]... params) {
           BubbleSort.sort(params[0]);
       }
   }.execute(data);
}
```

Traceview shows that most of the code runs on a worker thread, as shown in figure 3. The main thread is available to respond to user events.

![Traceview timeline showing the work handled by a worker thread ](https://github.com/shewenbiao/MyArsenal/blob/master/QQ%E6%88%AA%E5%9B%BE20180824162523.png)

## IO on the main thread
在主线程上执行IO操作是导致主线程运行缓慢的常见原因，这可能导致ANR。 建议将所有IO操作移动到工作线程。

Some examples of IO operations are network and storage operations. For more information, see [Performing network operations](https://developer.android.google.cn/training/basics/network-ops/index.html) and [Saving data.](https://developer.android.google.cn/training/basics/data-storage/index.html).

## Lock contention
In some scenarios, the work that causes the ANR is not directly executed on the app’s main thread. If a worker thread holds a lock on a resource that the main thread requires to complete its work, then an ANR might happen.

For example, figure 4 shows a Traceview timeline where most of the work is performed on a worker thread.

![Traceview timeline that shows the work being executed on a worker thread](https://github.com/shewenbiao/MyArsenal/blob/master/QQ%E6%88%AA%E5%9B%BE20180824164600.png)

But if your users are still experiencing ANRs, you should look at the status of the main thread in Android Device Monitor. Usually, the main thread is in the RUNNABLE state if it’s ready to update the UI and is generally responsive.

But if the main thread can’t resume execution, then it’s in the BLOCKED status and can’t respond to events. The status shows on Android Device Monitor as Monitor or Wait, as shown in figure 5.

![Main thread in the Monitor status](https://github.com/shewenbiao/MyArsenal/blob/master/QQ%E6%88%AA%E5%9B%BE20180824164801.png)

The following trace shows an app’s main thread that is blocked waiting for a resource:

```java
...
AsyncTask #2" prio=5 tid=18 Runnable
  | group="main" sCount=0 dsCount=0 obj=0x12c333a0 self=0x94c87100
  | sysTid=25287 nice=10 cgrp=default sched=0/0 handle=0x94b80920
  | state=R schedstat=( 0 0 0 ) utm=757 stm=0 core=3 HZ=100
  | stack=0x94a7e000-0x94a80000 stackSize=1038KB
  | held mutexes= "mutator lock"(shared held)
  at com.android.developer.anrsample.BubbleSort.sort(BubbleSort.java:8)
  at com.android.developer.anrsample.MainActivity$LockTask.doInBackground(MainActivity.java:147)
  - locked <0x083105ee> (a java.lang.Boolean)
  at com.android.developer.anrsample.MainActivity$LockTask.doInBackground(MainActivity.java:135)
  at android.os.AsyncTask$2.call(AsyncTask.java:305)
  at java.util.concurrent.FutureTask.run(FutureTask.java:237)
  at android.os.AsyncTask$SerialExecutor$1.run(AsyncTask.java:243)
  at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1133)
  at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:607)
  at java.lang.Thread.run(Thread.java:761)
...
```

Reviewing the trace can help you locate the code that blocks the main thread. The following code is responsible for holding the lock that blocks the main thread in the previous trace:

```java
@Override
public void onClick(View v) {
    // The worker thread holds a lock on lockedResource
   new LockTask().execute(data);

   synchronized (lockedResource) {
       // The main thread requires lockedResource here
       // but it has to wait until LockTask finishes using it.
   }
}

public class LockTask extends AsyncTask<Integer[], Integer, Long> {
   @Override
   protected Long doInBackground(Integer[]... params) {
       synchronized (lockedResource) {
           // This is a long-running operation, which makes
           // the lock last for a long time
           BubbleSort.sort(params[0]);
       }
   }
}
```

Another example is an app’s main thread that is waiting for a result from a worker thread, as shown in the following code:

```java
@Override
public void onClick(View v) {
   WaitTask waitTask = new WaitTask();
   synchronized (waitTask) {
       try {
           waitTask.execute(data);
           // Wait for this worker thread’s notification
           waitTask.wait();
       } catch (InterruptedException e) {}
   }
}

class WaitTask extends AsyncTask<Integer[], Integer, Long> {
   @Override
   protected Long doInBackground(Integer[]... params) {
       synchronized (this) {
           BubbleSort.sort(params[0]);
           // Finished, notify the main thread
           notify();
       }
   }
}
```
还有一些其他情况可以阻止主线程，包括使用Lock，Semaphore的线程，以及资源池（例如数据库连接池）或其他互斥（互斥）机制。

如果您使用锁来确定何时去更新UI，请使用onProgressUpdate（）和onPostExecute（）等机制在工作线程和主线程之间进行通信。

## Deadlocks
当线程进入等待状态时发生死锁，因为另一个线程持有所需的资源，该线程也在等待第一个线程持有的资源。 如果应用程序的主线程处于这种情况，则可能会发生ANR。

For more information, see [Deadlock](https://en.wikipedia.org/wiki/Deadlock) and [ Deadlock prevention algorithms](https://en.wikipedia.org/wiki/Deadlock_prevention_algorithms) on Wikipedia.

## Slow broadcast receivers
应用可以通过广播接收器响应广播消息，例如启用或禁用飞行模式或改变连接状态。 当应用程序花费太长时间来处理广播消息时，会发生ANR。

An ANR occurs in the following cases:
 * A broadcast receiver hasn’t finished executing its onReceive() method within a considerable amount of time.
 * A broadcast receiver calls goAsync() and fails to call finish() on the PendingResult object.

您的应用只应在BroadcastReceiver的onReceive（）方法中执行简短操作。 但是，如果您的应用程序在onReceive（）方法中需要执行复杂操作，则应该启动IntentService去处理。

您可以使用Traceview之类的工具来识别您的广播接收器是否在应用程序的主线程上执行长时间运行的操作。

For example, figure 6 shows the timeline of a broadcast receiver that processes a message on the main thread for approximately 100 seconds.

![Traceview timeline showing the BroadcastReceiver work on the main thread ](https://github.com/shewenbiao/MyArsenal/blob/master/QQ%E6%88%AA%E5%9B%BE20180824171641.png)

This behavior can be caused by executing long-running operations on the onReceive() method of the BroadcastReceiver, as shown in the following example:

```java
@Override
public void onReceive(Context context, Intent intent) {
    // This is a long-running operation
    BubbleSort.sort(data);
}
```

In situations like these, it’s recommended to move the long-running operation to an IntentService because it uses a worker thread to execute its work. The following code shows how to use an IntentService to process a long-running operation:

```java
@Override
public void onReceive(Context context, Intent intent) {
    // The task now runs on a worker thread.
    Intent intentService = new Intent(context, MyIntentService.class);
    context.startService(intentService);
}

public class MyIntentService extends IntentService {
   @Override
   protected void onHandleIntent(@Nullable Intent intent) {
       BubbleSort.sort(data);
   }
}
```

As a result of using the IntentService, the long-running operation is executed on a worker thread instead of the main thread. Figure 7 shows the work deferred to the worker thread in the Traceview timeline.

![Traceview timeline showing the broadcast message processed on a worker thread ](https://github.com/shewenbiao/MyArsenal/blob/master/QQ%E6%88%AA%E5%9B%BE20180824171732.png)

Your broadcast receiver can use goAsync() to signal the system that it needs more time to process the message. However, you should call finish() on the PendingResult object. The following example shows how to call finish() to let the system recycle the broadcast receiver and avoid an ANR:

```java
final PendingResult pendingResult = goAsync();
new AsyncTask<Integer[], Integer, Long>() {
   @Override
   protected Long doInBackground(Integer[]... params) {
       // This is a long-running operation
       BubbleSort.sort(params[0]);
       pendingResult.finish();
   }
}.execute(data);
```

However, moving the code from a slow broadcast receiver to another thread and using [goAsync()](https://developer.android.google.cn/reference/android/content/BroadcastReceiver.html#goAsync()) will not fix the ANR if the broadcast is in the background. The ANR timeout still applies.

For more information about ANRs, see [Keeping your app responsive](https://developer.android.google.cn/training/articles/perf-anr.html). For more information about threads, see [Threading performance.](https://developer.android.google.cn/topic/performance/threads.html).

# References
1. https://developer.android.google.cn/topic/performance/vitals/anr
2. https://developer.android.google.cn/training/articles/perf-anr





