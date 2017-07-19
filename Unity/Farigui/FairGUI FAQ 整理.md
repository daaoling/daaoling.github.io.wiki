#FairGUI FAQ 

就是没事自己折腾的时候的一些问题整理 不定时更新 管挖不管埋

* 自己的问题
* 别人的问题
* 貌似是谷主的坑

## 编辑器


1.FairGUI 目前支持动画导入，请问一般都推荐支持什么格式的？
另外参考demo里面用的是.jta格式的，这种格式支持是最完美的吗？

    【传说】谷主<support@fairygui.com>  17:59:08
    就是序列帧动画。完不完美我不知道。。。UI上常用的就是序列帧，也最容易制作。

2016.11.2 更新

    好吧，挺2逼的，实际上导入序列帧之后，会生成一个 **.jta **.xml 文件来表示moveclip控件..
    而不是 **.jta导入的,新手嘛，可以理解的喽

2. 控制器删除页 引发的Bug

原来有个3，美术直接删掉3, panel 导出5了

![讨论1](./讨论1.png)

谷主说没啥办法，自己注意了

2.Exception: FairyGUI: invalid package 'UI/Bag@'?

    这个问题我也很奇怪，好像是解析xml报错了，我是从github clone 下来的，
    然后我只好百度云下载 FairyGUI-u4-1_5_3.unitypackage
    然后重新导入就好了

3.编辑器更新到2.4.5版本 1、增加了生成代码的功能  这个功能干啥用的?


## 别人的问题

1.GUI.Repaint 的绘制问题

![GUI.Repaint](./pic/GUI.Repaint.png)

2.FariGUI输入法的一个问题

![FariGUI输入法的一个问题](./pic/FariGUI输入法的一个问题.png)


3.关于图集打包的一点讨论

![关于图集打包的一点讨论1](./pic/关于图集打包的一点讨论1.png)
![关于图集打包的一点讨论2](./pic/关于图集打包的一点讨论2.png)

4.fairgui tool 冒泡 tip 的讨论

![fairgui tool tip的讨论1](./pic/tip的讨论1.png)

![fairgui tool tip的讨论2](./pic/tip的讨论2.png)

![fairgui tool tip的讨论3](./pic/tip的讨论3.png)

<<<<<<< HEAD
5.input_dll的相关问题

![input_dll_1](./pic/input_dll_1.png)
![input_dll_2](./pic/input_dll_2.png)
![input_dll_3](./pic/input_dll_3.png)
=======
5.pop menu 讨论

![popMenu的讨论1](./pic/popMenu的讨论1.png)

![popMenu的讨论2](./pic/popMenu的讨论2.png)

![popMenu的讨论3](./pic/popMenu的讨论3.png)

![popMenu的讨论4](./pic/popMenu的讨论4.png)

6.事件派发的要求

![事件派发的要求](./pic/事件派发的要求.png)

![事件派发的要求2](./pic/事件派发的要求2.png)
>>>>>>> d5ca2163e80a771423246c22eaefc49b9c90b748

## 貌似是坑

![坑1](./pic/坑1.png)

![坑2](./pic/坑2.png)

![编辑器相关bug](./pic/编辑器相关bug.png)

---


fgui 一个动效只能打一个图集


