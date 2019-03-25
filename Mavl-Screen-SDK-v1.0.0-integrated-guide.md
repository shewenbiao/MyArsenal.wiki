* <a href="#1">1. Add aar file</a>
* <a href="#2">2. Add dependencies in app/build.grade</a>
* <a href="#3">3. Init SDK</a>
* <a href="#4">4. Note</a>

## <a name="1">1. Add aar file</a>

1.1 Copy mavl-screen-release-*.aar file into app/libs folder

1.2 Add mavl-screen-release-*.aar supported in build.gradle

```java
repositories {
    jcenter()
    flatDir {
        dirs './libs'
    }
}
android {
    dependencies {
        
        implementation(name: 'mavl-screen-release-*.aar, ext: 'aar')

    }
}
```

## <a name="2">2. Add dependencies in app/build.grade</a>

```java
dependencies {
   
    implementation(name: 'mavl-mopub-sdk-release-1.2.2-201903181425', ext: 'aar')
    // Add for mopub sdk
    implementation 'com.mopub.volley:mopub-volley:2.0.0'
    implementation 'com.google.firebase:firebase-core:16.0.8'
    implementation 'com.google.firebase:firebase-ads:17.2.0'
    implementation 'com.google.firebase:firebase-config:16.4.0'
    implementation("com.facebook.android:audience-network-sdk:5.1.0") {
        transitive = true
        exclude group: 'com.google.android.exoplayer', module: 'exoplayer'
        exclude group: 'com.google.android.gms', module: 'play-services-ads'
    }
    implementation 'com.google.android.exoplayer:exoplayer:2.8.2'
    implementation 'com.android.support:support-v4:27.1.1'
    implementation 'com.android.support:recyclerview-v7:27.1.1'
    implementation 'com.google.code.gson:gson:2.8.2'
    // end: Add for mopub sdk

    implementation 'me.drakeet.support:toastcompat:1.1.0'
    implementation 'org.greenrobot:eventbus:3.1.1'
    implementation 'com.facebook.android:facebook-android-sdk:4.28.0'

    //glide
    implementation 'com.github.bumptech.glide:glide:4.7.1'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.7.1'
}
```
## <a name="3">3. Init SDK</a>

It's easy to use, only called MavlScreenManager.getInstance().init(Context, MavlScreenConfig) in your Application's onCreate().
    
3.1 Using default screen
```java
MavlScreenManager.getInstance().init(this, new MavlScreenConfig.Builder()
        .setAddedTime(addedTime)
        .setBackgroundId(R.drawable.bg_screen)
        .setAdId(Constants.MOPUB_ID_SCREEN)  
        .build());
```
3.2 Custom your screen

3.2.1 Create your SreenFragment
```java
public class ScreenFragment extends ScreenBaseFragment {
  @Override
    protected ScreenAdConfig getAdConfig() {
        AdViewBinder adViewBinder =
                new AdViewBinder(R.layout.screen_native_ad_view, R.id.ad_image,
                        R.id.ad_icon, R.id.ad_title
                        , R.id.ad_desc, R.id.call_to_action, R.id.ad_choice);
        return new ScreenAdConfig(Constants.MOPUB_ID_SCREEN, adViewBinder);
    }

    @Override
    protected int getLayoutId() {
        return R.layout.fragment_screen;
    }


    @Override
    protected int getNativeAdContainerId() {
        return R.id.native_ad_container;
    }
}
```

3.2.2 Init

```java
MavlScreenManager.getInstance().init(this, new MavlScreenConfig.Builder()
        .withFragment(ScreenFragment.class.getName())
        .setAddedTime(addedTime)
        .setBackgroundId(R.drawable.bg_screen)
        .build());
```
## <a name="4">4. Note</a>
4.1 在满足不去广告(比如大部分应用里用到的!PrimeManager.isAdsRemove(this)）的条件下再去调用MavlScreenManager.getInstance().init(Context, MavlScreenConfig)

4.2 应用内付费购买后注意调用MavlScreenManager.getInstance().disableScreen(Context)去关闭锁屏功能。

4.3 在关闭锁屏功能的点击事件里调用MavlScreenManager.getInstance().disableScreen(Context)去关闭锁屏功能

4.4 在打开锁屏功能的点击事件里调用MavlScreenManager.getInstance().enableScreen(Context)去打开锁屏功能