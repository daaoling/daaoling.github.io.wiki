
下载 git clone https://github.com/fairygui/FairyGUI-unity.git
当前版本1.7 

--- 

根据unity 版本打开 Examples.Unity4

本人比较喜欢源码阅读，工程里的都是dll

删除plugins下的dll
删除FairyGUI/Resources下的shader 
用 Source 替换

注意 plugins 下面还有一个dotween的dll这个别删了

导入后报错
Assets/Source/Scripts/Core/Text/CopyPastePatch.cs(12,22): 
error CS0101: The namespace `FairyGUI' already contains a definition for `CopyPastePatch'

查看工程里面有两个相同的 CopyPastePatch.cs 是为了移动平台适配的dll 在pc平台激活复制粘贴功能

	/// <summary>
	/// 当使用DLL形式的插件时，因为DLL默认是为移动平台编译的，所以不支持复制粘贴。
	/// 将这个脚本放到工程里，并在游戏启动时调用CopyPastePatch.Apply()，可以在PC平台激活复制粘贴功能
	/// </summary>
	public class CopyPastePatch
	{

    }

删除一个即可

--- 

## github 上clone下来有问题

点击FairyGUI/Scenes场景

运行 Example 02 - Bag.unity 场景报错 Exception: FairyGUI: invalid package 'UI/Bag@'?
这个问题我也很奇怪，好像是解析xml报错了，我是从github clone 下来的，

然后我只好百度云下载 http://www.fairygui.com/download
FairyGUI-u4-1_5_3.unitypackage 下载

然后删掉工程里面的所有内容，重新导入就好了

然后你就看看example/Scenes 先玩玩farigui吧

*注意如果你这个时候重新导入源码 会出现丢失的问题, 所以不论是开发还是更新的时候还是就直接用那个unitypackage就完了*


## 2016-11-21 关于更新fairgui那点事

如果你需要例子，下载最新 FairyGUI-u4-1_5_3.unitypackage

注意更新的话会有一点问题，因为 如果你的工程里面原来有ngui的话 例子里用到uipanel ngui的uipanel 和 FairyGUI的uipanel 两者会引发编译冲突