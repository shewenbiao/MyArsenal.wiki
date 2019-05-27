来自ViewGroup中的属性clipChildren用于定义一个子元素是否被限制在其父元素中进行绘制。通常用于动画效果中绘制需要超出原有尺寸限制的元素时使用。在这种情况下，需要将该属性值设置为false以确保该元素可以超出边界。缺省值为true，也即子元素不可以超出父元素的边界。

**需要重点注意的是，属性值clipChildren需要被设置到爷爷节点上。**

### References
https://www.jianshu.com/p/4a89d80284de