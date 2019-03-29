# Android单元测试
最开始建议先学习Junit & Mockito。这两款框架是java领域应用非常普及，使用简单，网上文章非常多，官网的说明也很清晰。junit运行在jvm上，所以只能测试纯java，若要测试依赖android库的代码，可以用mockito隔离依赖。

> [Junit官网](https://junit.org/junit5/)

> [Mockito官网](https://site.mockito.org)

之后学习AndroidJUnitRunner，Google官方的android单元测试框架之一，使用跟Junit是一样的，只不过需要运行在android真机或模拟器环境。由于mockito只在jvm环境生效，而android是运行在Dalvik或ART，所以AndroidJUnitRunner不能使用mockito。

然后可以尝试Robolectric & Espresso。Robolectric运行在jvm上，但是框架本身引入了android依赖库，所以可以做android单元测试，运行速度比运行在真机or模拟器快。但Robolectric也有局限性，例如不支持加载so，测试代码也有点别扭。当然，robolectric可以配合junit、mockito使用。Espresso也是Google官方的android单元测试框架之一，强大就不用说了，测试代码非常简洁。Espresso本身运行在真机上，因此android任何代码都能运行，不像junit&mockito那样隔离依赖。缺点也是显而易见，由于运行在真机，不能避免“慢”。

> [Robolectric官网](http://robolectric.org)

> [Android-testing-support-library官网](https://google.github.io/android-testing-support-library/)

其实espresso应该是几款框架中最简单的，但笔者还是建议先学习junit&mockito。因为新手很可能会因为espresso的强大、简单，而忽略了junit做单元测试带来的巨大意义。例如，“快速定位bug”、“提高代码质量”，espresso慢，有违“快速”；用espresso不用修改工程任何代码，这不利于提高代码质量。

* <a href="https://github.com/shewenbiao/MyArsenal/wiki/Junit">Junit</a>
* <a href="https://github.com/shewenbiao/MyArsenal/wiki/Mockito">Mockito</a>
* <a href="https://github.com/shewenbiao/MyArsenal/wiki/AndroidJUnitRunner">AndroidJUnitRunner</a>
* <a href="https://github.com/shewenbiao/MyArsenal/wiki/Robolectric">Robolectric</a>
* <a href="https://github.com/shewenbiao/MyArsenal/wiki/Espresso">Espresso</a>
* <a href="https://github.com/shewenbiao/MyArsenal/wiki/Powermockito">Powermockito</a>