Google对动画的描述如下：

>  　　Animations can add visual cues that notify users about what's going on in your app. They are especially useful when the UI changes state, such as when new content loads or new actions become available. Animations also add a polished look to your app, which gives it a higher quality look and feel.

简单来说，动画就两个作用：
1. 添加视觉提示，以通知用户应用程序中发生的事情。 当UI更改状态时，例如新内容加载或某些操作可用时，它们特别有用。 
1. 为您的应用程序增添优美的外观，从而使其具有更高质量的外观。


Android包含不同的动画API，具体取决于您想要的动画类型.

## List
* ### <a href="#1">1.Property Animation（属性动画）</a>
* ### <a href="#2">2.Animate Drawable Graphics（为可绘制图形添加动画）</a>
    * <a href="#2.1">2.1 Use AnimationDrawable（帧动画）</a>
    * <a href="#2.2">2.2 Use AnimatedVectorDrawable（矢量图动画）</a>
* ### <a href="#3">3.Reveal or hide a view using animation（使用动画显示或隐藏视图）</a>
* ### <a href="#4">4.Move a View with Animation（使用动画移动视图）</a>
* ### <a href="#5">5.Move views using a fling animation（使用Fling动画移动视图）</a>
* ### <a href="#6">6.Enlarge a view using a zoom animation（使用缩放动画放大视图）</a>
* ### <a href="#7">7.Animate movement using spring physics（运用弹簧物理学原理为图形运动添加动画）</a>
* ### <a href="#8">8.Auto animate layout updates（自动为布局更新添加动画）</a>
* ### <a href="#9">9.Animate layout changes using a transition（使用过渡效果为布局变化添加动画）</a>
* ### <a href="#10">10.Create a custom transition animation（创建自定义过渡动画）</a>
* ### <a href="#11">11.Start an activity using an animation（使用动画启动Activity）</a>
* ### <a href="#12">12.Slide between fragments using ViewPager（利用ViewPager在Fragments之间滑动）</a>
* ### <a href="#13">13.Slide between fragments using ViewPager2（利用ViewPager２在Fragments之间滑动）</a>

## <a name="1">1.Property Animation（属性动画）</a>

[原文链接](https://developer.android.google.cn/guide/topics/graphics/prop-animation)

### <a name="2.1">2.1 Use AnimationDrawable（帧动画）</a>

[原文链接](https://developer.android.google.cn/guide/topics/graphics/drawable-animation)

**实现原理：**　通过加载一系列Drawable资源来创建动画。 这是一种传统的动画，它是用一系列不同的图像创建的，按顺序播放，就像一卷电影。 

虽然您可以使用AnimationDrawable类API在代码中定义动画的帧，但使用单个XML文件可以更简单地完成，该文件列出了组成动画的帧。 这种动画的XML文件属于Android项目的res / drawable /目录。 在这种情况下，指令是动画的每个帧的顺序和持续时间。

XML文件由作为根节点的<animation-list>元素和每个定义帧的一系列子<item>节点组成：帧的可绘制资源和帧持续时间。 示例XML文件：

```java
<animation-list xmlns:android="http://schemas.android.com/apk/res/android"
    android:oneshot="true">
    <item android:drawable="@drawable/rocket_thrust1" android:duration="200" />
    <item android:drawable="@drawable/rocket_thrust2" android:duration="200" />
    <item android:drawable="@drawable/rocket_thrust3" android:duration="200" />
</animation-list>
```
此动画仅运行三帧。 通过将列表的android：oneshot属性设置为true，它将仅循环一次然后停止并保持最后一帧。 如果设置为false，则动画将循环播放。 将此XML保存为项目的res / drawable /目录中的rocket_thrust.xml，可将其作为背景图像添加到View中，然后调用以进行播放。 这是一个示例Activity，其中动画被添加到ImageView，然后在触摸屏幕时进行动画处理：

```java
AnimationDrawable rocketAnimation;

public void onCreate(Bundle savedInstanceState) {
  super.onCreate(savedInstanceState);
  setContentView(R.layout.main);

  ImageView rocketImage = (ImageView) findViewById(R.id.rocket_image);
  rocketImage.setBackgroundResource(R.drawable.rocket_thrust);
  rocketAnimation = (AnimationDrawable) rocketImage.getBackground();

  rocketImage.setOnClickListener(new View.OnClickListener() {
      @Override
      public void onClick(View view) {
        rocketAnimation.start();
      }
  });
}
```
**重要的是要注意**，AnimationDrawable的start（）方法不能在Activity的onCreate（）方法中调用，因为AnimationDrawable尚未完全添加到窗口。 如果您想立即播放动画而不需要交互，那么您可以在Activity中的onStart（）方法中（Android使视图在屏幕上可见时）调用它。

### <a name="2.2">2.2 Use AnimatedVectorDrawable（矢量图动画）</a>

矢量drawable是一种可绘制的drawable，不会出现像素化或模糊。 AnimatedVectorDrawable类（以及用于向后兼容的AnimatedVectorDrawableCompat）允许您为矢量drawable的属性设置动画，例如旋转它或更改路径数据以将其变为不同的图像。

 You normally define animated vector drawables in three XML files:

*  A vector drawable with the `<vector>` element in `res/drawable/`
*  An animated vector drawable with the `<animated-vector>` element in `res/drawable/`
*  One or more object animators with the `<objectAnimator>` element in `res/animator/`

Animated vector drawables可以为`<group>`和`<path>`元素的属性设置动画。 `<group>`元素定义一组路径或subgroups，`<path>`元素定义要绘制的路径。

当您定义要添加动画的vector drawable时，要使用android：name属性为`<group>`和`<path>`指定唯一名称，以便您可以从动画定义中引用它们。例如：
```java
<!-- res/drawable/vectordrawable.xml -->
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:height="64dp"
    android:width="64dp"
    android:viewportHeight="600"
    android:viewportWidth="600">
    <group
        android:name="rotationGroup"
        android:pivotX="300.0"
        android:pivotY="300.0"
        android:rotation="45.0" >
        <path
            android:name="v"
            android:fillColor="#000000"
            android:pathData="M300,70 l 0,-70 70,70 0,0 -70,70z" />
    </group>
</vector>
```
The animated vector drawable definition refers to the groups and paths in the vector drawable by their names: 
```java
<!-- res/drawable/animvectordrawable.xml -->
<animated-vector xmlns:android="http://schemas.android.com/apk/res/android"
  android:drawable="@drawable/vectordrawable" >
    <target
        android:name="rotationGroup"
        android:animation="@anim/rotation" />
    <target
        android:name="v"
        android:animation="@anim/path_morph" />
</animated-vector>
```
 The animation definitions represent `ObjectAnimator` or `AnimatorSet` objects. The first animator in this example rotates the target group 360 degrees:

```java
<!-- res/animator/rotation.xml -->
<objectAnimator
    android:duration="6000"
    android:propertyName="rotation"
    android:valueFrom="0"
    android:valueTo="360" />
```
The second animator in this example morphs the vector drawable's path from one shape to another. Both paths must be compatible for morphing: they must have the same number of commands and the same number of parameters for each command.

```java
<!-- res/animator/path_morph.xml -->
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <objectAnimator
        android:duration="3000"
        android:propertyName="pathData"
        android:valueFrom="M300,70 l 0,-70 70,70 0,0   -70,70z"
        android:valueTo="M300,70 l 0,-70 70,0  0,140 -70,0 z"
        android:valueType="pathType" />
</set>
```
For more information, see the API reference for [AnimatedVectorDrawable](https://developer.android.google.cn/reference/android/graphics/drawable/AnimatedVectorDrawable.html). 

## <a name="3">3.Reveal or hide a view using animation（使用动画显示或隐藏视图）</a>

[原文链接](https://developer.android.google.cn/training/animation/reveal-or-hide-view)

## <a name="4">4.Move a View with Animation（使用动画移动视图）</a>

[原文链接](https://developer.android.google.cn/training/animation/reposition-view)

## <a name="5">5.Move views using a fling animation（使用Fling动画移动视图）</a>

[原文链接](https://developer.android.google.cn/guide/topics/graphics/fling-animation)

## <a name="6">6.Enlarge a view using a zoom animation（使用缩放动画放大视图）</a>

[原文链接](https://developer.android.google.cn/training/animation/zoom)

## <a name="7">7.Animate movement using spring physics（运用弹簧物理学原理为图形运动添加动画）</a>

[原文链接](https://developer.android.google.cn/guide/topics/graphics/spring-animation)

## <a name="8">8.Auto animate layout updates（自动为布局更新添加动画）</a>

[原文链接](https://developer.android.google.cn/training/animation/layout)

## <a name="9">9.Animate layout changes using a transition（使用过渡效果为布局变化添加动画）</a>

[原文链接](https://developer.android.google.cn/training/transitions)

## <a name="10">10.Create a custom transition animation(创建自定义过渡动画）</a>

[原文链接](https://developer.android.google.cn/training/transitions/custom-transitions)

## <a name="11">11.Start an activity using an animation（使用动画启动Activity)</a>

[原文链接](https://developer.android.google.cn/training/transitions/start-activity)

## <a name="12">12.Slide between fragments using ViewPager（利用ViewPager在Fragments之间滑动）</a>

[原文链接](https://developer.android.google.cn/training/animation/screen-slide)

## <a name="13">13.Slide between fragments using ViewPager2（利用ViewPager２在Fragments之间滑动）</a>

[原文链接](https://developer.android.google.cn/training/animation/screen-slide-2)

