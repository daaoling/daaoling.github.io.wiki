# NGUI相关问题总结


## UILabel怎么进行首行缩进

有人问了一个问题，UILabel怎么进行首行缩进，第一感觉是加两格空格，回答不行。


自己建了个Label测试，不行，多打几个字直接换行了。囧


百度无结果。


NGUI官网搜索，无结果，好像有说英文下是可以的，还有说右对齐的，还有说字体里面没有空格符的.......都不是我要的结果。


Google,返了几页后，发现一片文章 NGUI的坑，关键语句“最后发现需要输入全角的空格才能自动将排版缩进”，测试，果然，感谢原作者


猜测，根据NGUI搜索的一个资料，有个帖子作者回答说是字体里没有对应的空格符，我们使用的是中文动态字体，可能里面的放的是全角的空格


然而非首行缩进是半角也是可以打出空格的。。。


等有时间查下源码，这个坑先随手记一下



## [unity游戏优化之ETC压缩和 Alpha通道处理，让飞起来【NGUI篇】](http://www.xiaobao1993.com/853.html)

http://www.tasharen.com/forum/index.php?topic=6956.0

Render Queue VS Sorting Layer

http://answers.unity3d.com/questions/671540/render-queue-vs-sorting-layer.html

http://edu.manew.com/article/9