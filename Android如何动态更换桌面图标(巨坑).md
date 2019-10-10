参考**References 1**的**activity-alias**方式，经实践在9.0手机上，应用不会出现在recent列表里，目前测试的9.0手机有华为mate20, google nexus手机

**解决方法：** 采用**activity**方式，具体实现可以参考AppLocker项目.另外需要注意的是这几个activity不能加上            `android:excludeFromRecents="true"`属性，否则会导致应用不会出现在recents列表里


## References
1. https://blog.csdn.net/pangjl1982/article/details/83308512