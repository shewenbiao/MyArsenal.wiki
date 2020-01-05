# 应用内订阅

* <a href="#1">1. 基本介绍</a>
* <a href="#2">2. 集成</a>
* <a href="#3">3. 测试应用内购买结算</a>
* <a href="#4">4. 遇到的问题</a>

## <a name="1">1. 基本介绍</a>
https://developer.android.com/google/play/billing/billing_subscriptions

## <a name="2">2. 集成</a>
### 2.1. Use the Google Play Billing Library
https://developer.android.com/google/play/billing/billing_library_overview

### 2.2. In-app Billing API
https://developer.android.com/google/play/billing/api

## <a name="3">3. 测试应用内购买结算</a>
https://developer.android.com/google/play/billing/billing_testing

注意：测试帐户必须位于测试人员的Android设备上。 如果设备有多个帐户，则会使用下载该应用的帐户进行购买。 如果没有任何帐户下载了该应用，则使用第一个帐户进行购买。 用户可以通过展开购买对话框来确认正在进行购买的帐户。 

所以如果你的测试设备上有多个账号（有测试账号和非测试账号）， 要用测试账号去下载应用进行购买测试，或者保证你的测试账号是第一个账号。否则在测试过程中你会出现购买失败的情况。


## <a name="4">4. 遇到的问题</a>

### 4.1 测试购买遇到的问题

**4.1.1 问题一：**

![biiling_error_DF-AA-20](https://github.com/shewenbiao/MyArsenal/blob/master/billing_error1.png)

**原因：** 

该问题是因为没有在测试渠道（Alpha或Bata)上发布测试应用。 如果没发布的话，在play后台商品id那会有激活提示(应用发布后，系统会将您的应用内商品标记为已激活。），意思就是说只有发布后，商品才会激活。 

**解决思路：** 

出现该问题的时候， 首先猜想可能是后台订阅配置的问题， 因为提示我从服务端获取信息错误，为了验证猜想，调用订阅api去获取商品详情信息，给我返回的商品的详情信息是空的， 进一步验证了我的猜想; 于是让运营人员查看一下后台订阅配置是不是哪里配置不对或者有什么开关没开， 就看到了上面说到的商品id激活的提示。 然后又google查了下错误原因以及查看[官方测试文档](https://developer.android.com/google/play/billing/billing_testing)，还真是必须在测试渠道发布测试应用。

**参考**

https://stackoverflow.com/questions/47768655/error-while-retrieving-information-from-server-df-aa-20

https://stackoverflow.com/questions/47777955/in-app-purchase-error-while-retrieving-information-from-server-df-aa-20/47794496

**4.1.2 问题二：**

![billing_error_purchase](https://github.com/shewenbiao/MyArsenal/blob/master/billing_error2.png)

该问题是发生在测试版本已经在测试渠道发布十几个小时后（前一天晚上七点多发布，第二天早上九点四十多测试）

**原因（仅猜测）：** 

1. 测试应用在测试渠道上还没发布成功

2. 测试应用在测试渠道发布后可能需要较长时间才可供测试人员使用。

关于第二个猜测的原因， 是因为官方测试文档中有提到：

`Publish your app to a closed or open testing track in Google Play. After you publish an app to a testing track it can take a few hours for the app to be available for testers.`

就是说测试应用在测试渠道发布后，可能需要几个小时才可供测试人员使用， 但是又没指明多少个小时，所以这个时间有可能长有可能短。

**解决思路：** 

1. 首先猜测的是没发布成功，运营人员发给我测试应用的play链接,打开该链接提示我无法使用该应用，此应用的测试版本尚未发布

2. 过了十来分钟，又去打开应用的play链接，这时能正常访问， 然后去测了下购买，能正常购买了。

3. 突然就能用了， 很蒙圈

**需要注意的是**：

如果运营把你的账号加到了测试渠道的测试群组里， 也需要让运营把应用在测试渠道的链接发你，打开链接会让你确认是否成为测试人员，只有确认成为测试人员后才可以成功测试，否则也是一直失败。

**参考**

https://stackoverflow.com/questions/13117081/the-item-you-requested-is-not-available-for-purchase

**4.1.3 问题三：**

![subscription_problem3](https://github.com/shewenbiao/MyArsenal/blob/master/subscription_problem3_2020-01-05%20%E4%B8%8B%E5%8D%8811.24.05.png)

**原因：** 用来购买的账号不是测试账号并且应用版本号高于线上版本


 