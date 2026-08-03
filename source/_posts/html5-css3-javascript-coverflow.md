---
title: "Html5+CSS 3实现Cover Flow 动画特效(支持chrome、safari浏览器)"
date: 2011-04-12 00:00:00
tags: [css3, html5, cover flow, 动画]
---

> **更新：已经加入了javascript，现支持图片之间进行动态切换，大家enjoy吧！**
>
> 下面将要给大家演示的这个东西，算是这几天的一个小小的成果吧，不过目前仅仅是静态的实现，还没有对其加上javascript 等控制。但是这个动画相比传统动画有一个很大的优点就是，动画的内容组成是可以是DIV，因此里面包含的内容可以是canvas 或者图片，甚至可能视频，等等，目前我还没有测试。理论上可以放进DIV 的东西都可以放到动画里面去。

[![](/images/2011/04/s_conew1.jpg "s_conew1")](/images/2011/04/s_conew1.jpg)

这个动画其实最关键的部分就是使用了一个最新的CSS  3 属性 animation，目前仅有webkit核心的浏览器支持这个特效。

而在本动画中涉及的有：（动画的声明）

> -webkit-animation-name:junv;                    //动画名称
>
> -webkit-animation-duration:4s;                 //动画循环时间，单位为秒
>
> -webkit-animation-iteration-count:infinite;              //动画播放次数，infinite 表示 无线循环   也可以饿确定的数字

注意：这里的” // ” 并不是CSS 的注释，这里这样写，只是为了方便。下面一样，不再重复说明。

> @-webkit-keyframes’junv’{
>
> from{
>
> }
>
> to{
>
> }
>
> }

上面的是动画的默认形式，

> @-webkit-keyframes’junv’{
>
> 

```
  from{           //设置动画起始状态的CSS

  top:15px;

  left:-160px;

  -webkit-transform:   rotate(7deg) scale(0.4,0.75) skew(12deg,8deg);

  }

  40%{

  //这是动画过程中 CSS ，  百分之多少，大家可以可以根据自己需要任意设置，数量也不限，设置得越多，对动画的人为控制也越多。

  top:62px;

  left:230px;

  -webkit-transform:  rotate(0deg) scale(1,1) skew(0deg,0deg);         //设置设置对象的形态， rotate 是旋转，跟的 单位度数，可为负数

  //scale 是放缩，分别对 x,y方向放缩倍数

  //skew 是旋转，即x轴方向旋转多少，y轴旋转多少 ，单位为度

  }

  70%{

  top:62px;

  left:230px;

  -webkit-transform:  rotate(0deg) scale(1,1) skew(0deg,0deg);

  }

  100%{

  top:12px;

  left:580px;

  -webkit-transform:  rotate(-7deg) scale(0.4,0.75) skew(-12deg,-8deg);

  }

  }
```

这是具体在这个页面里面的代码。

下面稍微解释一下，我之所以设置40%，和70%状态一样，为为了，让整个动画，可以在中间位置停留更长的时间。

其他的东西先不多说了，我要回寝室睡觉了，大家有什么不懂的，或者想讨论的留言吧。！

> ## 示例（demo）：[点我进入](http://toozhao.com/coverflow/ "cover flow")
