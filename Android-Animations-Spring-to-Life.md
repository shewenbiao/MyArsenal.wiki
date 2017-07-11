## About
Learn how to create richer, more dynamic animations for your applications. This session will cover a new physics-based animation library that provides a set of APIs for building animations that dynamically react to user input.

## Physics-based Animation
### What
Physics-based Animations，翻译过来就是基于物理的动画，在日常生活中当一个事物发生变化的时候，物理性的过渡或者说符合自然性的过渡，更容易让我们感知察觉，同样，更自然、不间断、有良好发展趋势的动画会给我们带来更好的用户体验。Physics-based Animations是根据物理学的基本原理构建的动画，动画由力产生，当力趋于平衡时动画处于静止。Physics-based Animations概括起来就是下面几点：

* 动画由力驱动
* 力决定了动画的加速和减速
* 在每一帧中动画值和速度都会更新
* 当受力达到平衡时动画停止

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
**Spring Animation**

Physics-based animations are driven by force. Spring force, is one such force that guides interactivity and motion. The properties of a spring, the value, and the velocity are used in creating a spring-based animation. For more information about spring-based animations, go to [Spring Animation](https://developer.android.com/topic/libraries/support-library/preview/spring-animation.html).

Creating a spring animation:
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



**Fling Animation**

Fling animation, a type of physics-based animation, has an initial momentum and gradually slows down. For more information about fling-based animations, go to [Fling Animation](https://developer.android.com/topic/libraries/support-library/preview/fling-animation.html).

Creating a fling animation:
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



