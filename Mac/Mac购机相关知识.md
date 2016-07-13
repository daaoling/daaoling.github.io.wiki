http://www.zhihu.com/question/33887923

* [Mac购机相关知识](#init_0)
* [Mac使用相关](#init_1)
	* [disable “xxx” want to use “xxx” keychain](#init_1_1)


<h2 id = "init_0"> Mac购机相关知识 </h2>

* [为什么淘宝上 iPad Air 港版价格比香港实体店还要低？利润在哪 ?](http://www.zhihu.com/question/21990032)
* [如何在网上以更低价格买到靠谱的苹果产品？](http://www.zhihu.com/question/22851133)
* [关于 Macbook 保修开始时间的普及](http://www.appletuan.com/t/9425)



<h2 id = "init_1_1">disable “xxx” want to use “xxx” keychain</h2>

###problems like blow:

	like com.apple.icloudhelper.xpc wants to use the "login"keychain

* Go to Finder.

* On the Finder menu, click on "Go", then on "Go to Folder". A box should come up. 

* On the box, type in "~/Library/Keychains/" and click on "Go". It should lead you to the Keychains folder where you will find three items: (1) a folder with a name mixed with letters and numbers, (2) login.keychain, and (3) metadata.keychain. 

* Delete the folder with a name mixed with letters and numbers.

* Restart your computer. Check to see if the problem has been solved.

###reference:

[zhihu](http://www.zhihu.com/question/21883195)

[ow-to-disable-login](http://forums.macrumors.com/threads/how-to-disable-login.1713369	)