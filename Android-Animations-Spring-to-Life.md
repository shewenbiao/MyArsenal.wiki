## About
Learn how to create richer, more dynamic animations for your applications. This session will cover a new physics-based animation library that provides a set of APIs for building animations that dynamically react to user input.

## Physics-based Animation
### What?
Physics-based Animations，翻译过来就是基于物理的动画，在日常生活中当一个事物发生变化的时候，物理性的过渡或者说符合自然性的过渡，更容易让我们感知察觉，同样，更自然、不间断、有良好发展趋势的动画会给我们带来更好的用户体验。Physics-based Animations是根据物理学的基本原理构建的动画，动画由力产生，当力趋于平衡时动画处于静止。Physics-based Animations概括起来就是下面几点：

* Animation driven by force(动画由力驱动)
* The force determines acceleration(力决定了动画的加速和减速)
* Animation values and velocities update each frame(在每一帧中动画值和速度都会更新)
* Animation stops when force reaches equilibrium(当受力达到平衡时动画停止)

### Benefits
Other animations available in Android are driven by fixed durations and with the changes in animation values. To change an animation during its run without introducing any visual disruption is highly challenging.

With physics-based animation, the animation can track velocity, flawlessly correct the course, and move naturally towards the new position. Animations keep momentum by keeping the velocity continuous, which renders a smooth transition from one value to another.

* **Natural-looking**

  Animations are more flexible and mimic real time movements. Drawing influence from physics creates motion that is easy to understand and works holistically.

* **Course Correction（路线纠正）**

  Animations keep momentum when their target changes, and end with a smoother motion.

* **Reduced visual janks（减少视觉冲击）**

  Animations appear more responsive and smooth, and reduce overall visual disruptions.

The following figures illustrate the difference between an Animator-based animation and a physics-based animation. The animation in figure 1 is built by using ObjectAnimator. The animation in figure 2 is built by using physics-based APIs.
![](https://github.com/shewenbiao/MyArsenal/blob/master/Figure%201:%20Animation%20built%20by%20using%20ObjectAnimator.gif)

Figure 1: Animation built by using ObjectAnimator

![Figure 2: Animation built by using physics-based APIS](https://github.com/shewenbiao/MyArsenal/blob/master/Figure%202%3A%20Animation%20built%20by%20using%20physics-based%20APIs.gif)

Figure 2: Animation built by using physics-based API

As shown in the velocity graphs below, the Animator-based animation cannot track its velocity. After reconfiguration, the animation re-started at a near-0 velocity in the next frame. The sudden change in the velocity resulted in a visual disconnection before and after the change in the target value.

Whereas, the physics-based animation can track its velocity. The change in the target value triggers the change in force. The new force is then set on the existing velocity. Due to this, the animation can move naturally towards the new position.

![Figure 3: Velocity graph of Animator-based animation](https://github.com/shewenbiao/MyArsenal/blob/master/Figure%203%3A%20Velocity%20graph%20of%20Animator-based%20animation.png)

Figure 3: Velocity graph of Animator-based animation

![Figure 4: Velocity graph of physics-based animation](https://github.com/shewenbiao/MyArsenal/blob/master/Figure%204%3A%20Velocity%20graph%20of%20physics-based%20animation.png)

Figure 4: Velocity graph of physics-based animation

### How to use
**Adding support library**

In order to use the physics-based support library, you must modify your app project's classpath dependencies within your development environment.

To add a support library to your application project:

1. Open the build.gradle file of your application.
2. Add the support library to the dependencies section.

```java
dependencies {
    ...
    compile "com.android.support:support-dynamic-animation:26.0.0-beta2"
}
```
### Spring Animation

Physics-based animations are driven by force. Spring force, is one such force that guides interactivity and motion. The properties of a spring, the value, and the velocity are used in creating a spring-based animation. For more information about spring-based animations, go to [Spring Animation](https://developer.android.com/topic/libraries/support-library/preview/spring-animation.html).

**Creating a spring animation:**
```java
ImageView img = root.findViewById(R.id.img_simple_spring);
SpringAnimation springAnimation = new SpringAnimation(img, DynamicAnimation.X);
springAnimation.setStartVelocity(2000);
SpringForce springForce = new SpringForce();   
springForce.setDampingRatio(SpringForce.DAMPING_RATIO_HIGH_BOUNCY);
springForce.setStiffness(SpringForce.STIFFNESS_LOW);
springForce.setFinalPosition(img.getX());
springAnimation.setSpring(springForce);
springAnimation.start();
```
![](https://github.com/shewenbiao/MyArsenal/blob/master/spring.gif)

解释下上面的代码:
创建完SpringAnimation后我们需要设置初速度，接着创建了一个
SpringForce实例，并设置了DampingRatio(弹性阻尼)和Stiffness(刚度)，
DampingRatio可以理解成反弹次数，系统中有以下几个可选，
```java
public static final float DAMPING_RATIO_HIGH_BOUNCY = 0.2F;
public static final float DAMPING_RATIO_MEDIUM_BOUNCY = 0.5F;
public static final float DAMPING_RATIO_LOW_BOUNCY = 0.75F;
public static final float DAMPING_RATIO_NO_BOUNCY = 1.0F;
```
默认设置为DAMPING_RATIO_MEDIUM_BOUNCY，在官网上贴了四张很Q弹的图片，分别对应不同值的效果，该值越大，反弹次数越少，值为1时不反弹。
Stiffness可以理解成要恢复成未拉伸状态所需的时间，系统中有以下几个可选
```java
public static final float STIFFNESS_HIGH = 10000.0F;
public static final float STIFFNESS_MEDIUM = 1500.0F;
public static final float STIFFNESS_LOW = 200.0F;
public static final float STIFFNESS_VERY_LOW = 50.0F;
```
默认设置为STIFFNESS_MEDIUM，在官网同样贴了四张对应不同值得对比图，该值越大，恢复到之前状态的时间就越短。可以修改DampingRatio或Stiffness查看效果

![](https://github.com/shewenbiao/MyArsenal/blob/master/physics2.gif)

setFinalPosition()方法指定最后静止时的位置。


**创建自定义的动画属性**

SpringAniamtion和FlingAnimation的构造函数只能接收一个可动画属性参数，如ALPHA、ROTATION、SCALE等，如果要同时为多个属性生成动画，一种方法是创建多个对应类的实例，然后传入要改变的动画值，这种做法比较麻烦，我们可以创建一个新的属性，该属性封装了我们想改变的其他动画属性值，做法如下:
```java
FloatPropertyCompat<View> scale = 
        new FloatPropertyCompat<View>("scale") {
            @Override
            public float getValue(View view) {
                // return the value of any one property
                return view.getScaleX();
            }
 
            @Override
            public void setValue(View view, float value) {
                // Apply the same value to two properties
                view.setScaleX(value);
                view.setScaleY(value);
            }
        };
```
创建FloatPropertyCompat实例，在setValue()方法中更新要修改的动画属性，在getValue()方法中返回当前属性值，示例代码统一改变了SCALE_X和SCALE_Y属性，自定义属性创建好之后可以像其他动画属性一样使用它，
```java
SpringAnimation stretchAnimation =
            new SpringAnimation(emoji, scale);
```
在创建使用自定义属性的动画时，最好也调用setMinimumVisibleChange()方法并传递一个有意义的值，以确保动画不会消耗太多的CPU性能
```java
stretchAnimation.setMinimumVisibleChange(
                DynamicAnimation.MIN_VISIBLE_CHANGE_SCALE);
```
效果如下:

![](https://github.com/shewenbiao/MyArsenal/blob/master/stretch.gif)


**动画监听**

DynamicAnimation提供了两个动画监听器OnAnimationUpdateListener和 OnAnimationEndListener，从名字也可以猜到前者监听动画值改变，后者监听动画结束状态。添加动画变化监听需要调用addUpdateListener()方法，重写onAnimationUpdate()方法执行具体操作；添加动画结束监听需要调用addEndListener()方法，重写onAnimationEnd()方法执行具体操作；若要移除动画监听，则需要调用removeUpdateListener()和removeEndListener()。监听动画结束的使用场景:
```java
// Creating two views to demonstrate the registration of the update listener.
final View view1 = findViewById(R.id.view1);
final View view2 = findViewById(R.id.view2);
// Setting up a spring animation to animate the view1 and view2 translationX and translationY properties
final SpringAnimation anim1X = new SpringAnimation(view1,
        DynamicAnimation.TRANSLATION_X);
final SpringAnimation anim1Y = new SpringAnimation(view1,
    DynamicAnimation.TRANSLATION_Y);
final SpringAnimation anim2X = new SpringAnimation(view2,
        DynamicAnimation.TRANSLATION_X);
final SpringAnimation anim2Y = new SpringAnimation(view2,
        DynamicAnimation.TRANSLATION_Y);
// Registering the update listener
anim1X.addUpdateListener(new DynamicAnimation.OnAnimationUpdateListener() {
// Overriding the method to notify view2 about the change in the view1’s property.
    @Override
    public void onAnimationUpdate(DynamicAnimation dynamicAnimation, float value,
                                  float velocity) {
        anim2X.animateToFinalPosition(value);
    }
});
anim1Y.addUpdateListener(new DynamicAnimation.OnAnimationUpdateListener() {
  @Override
    public void onAnimationUpdate(DynamicAnimation dynamicAnimation, float value,
                                  float velocity) {
        anim2Y.animateToFinalPosition(value);
    }
});
```
我们可以结合animateToFinalPosition()方法实现链式弹力动画效果，即一个View的动画依赖于另一个，效果如下:

![](https://github.com/shewenbiao/MyArsenal/blob/master/spring_chain.gif)

**Cancelling animation**

You can cancel or skip to the end of the animation. An ideal situation where you need to cancel or skip to the end of the amiation is when a user interaction demands the animation to be terminated immediately. This is mostly when a user exits an app abruptly or the view becomes invisible.

There are two methods that you can use to terminate the animation. The cancel() method terminates the animation at the value where it is. Whereas, the skipToEnd() method skips the animation to the final value and then terminates it.

Before you can terminate the animation, it is important to first check the state of the spring. If the state is undamped, the animation can never reach the rest position. To check the state of the spring, call the canSkipToEnd() method. If the spring is damped, the method returns true, otherwise false.

Once you know the state of the spring, you can terminate an animation by using either skipToEnd() method or the cancel() method.The cancel() method must be called only on the main thread.


### Fling Animation

Fling animation, a type of physics-based animation, has an initial momentum(动力) and gradually slows down. For more information about fling-based animations, go to [Fling Animation](https://developer.android.com/topic/libraries/support-library/preview/fling-animation.html).

**Creating a fling animation:**
```java
ImageView img = root.findViewById(R.id.img_simple_fling);
FlingAnimation flingAnimation = new FlingAnimation(img, DynamicAnimation.X);
flingAnimation.setStartVelocity(500f);
flingAnimation.setFriction(0.5f);
flingAnimation.start();
```
![](https://github.com/shewenbiao/MyArsenal/blob/master/fling.gif)

创建一个FlingAnimation实例，默认情况下该实例的初速度是0pixels/s，因此我们需要调用setStartVelocity()方法给它赋予一个大于0的初速度，否则它是不会动的；另外这里介绍下Friction，翻译过来就是摩擦力的意思，在现实生活中如果一个物体保持一个速度在无摩擦力的情况下会一直运动下去，这里也是(比如这里设置Fraction为0.01f，发现小球滚到屏幕外了)，我们需要给该实例设置一个摩擦系数，设置的值越大，说明摩擦力越大，动画越快停下来，默认该值为1；最后调用start()方法开始动画。

## Reference

1. [Physics-based Animations](https://developer.android.com/topic/libraries/support-library/preview/physics-based-animation.html#spring-animation)
2. [Spring Animation](https://developer.android.com/topic/libraries/support-library/preview/spring-animation.html)
3. [Fling Animation](https://developer.android.com/topic/libraries/support-library/preview/fling-animation.html)
4. [2017 Google I/O Android Animation Spring to Life Topic](https://events.google.com/io/schedule/?section=may-19&sid=4179cd3a-8dc7-4266-b8ea-46486305d4c6&track=android)
5. [Adding Physics-Based Animations to Android Apps](https://code.tutsplus.com/zh-hans/tutorials/adding-physics-based-animations-to-android-apps--cms-29053)
6. [PhysicsBasedAnimation学习](http://rkhcy.github.io/2017/07/07/PhysicsBasedAnimation%E5%AD%A6%E4%B9%A0/)
7. [官方Demo](https://github.com/android/platform_frameworks_support/tree/master/samples/SupportAnimationDemos)



