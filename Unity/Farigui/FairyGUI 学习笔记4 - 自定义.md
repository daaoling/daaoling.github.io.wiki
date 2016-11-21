# FairGUI 学习笔记4 - 自定义

呼应前文，PackageItem 的 资源引用，GObject 的显示架构，FairyGUI还提供了强大的自定义功能

## GLoader 资源加载的自定义

看官方的例子就是 这个控件的应用场景是
有些资源你可能并不是打算从Package加载，
比如Icon之类的东西，你可能打算自己打一个Icon ab 包，然后 load from ab

使用起来也很简单，注册一个你自己视线的MyGLoader即可

    UIObjectFactory.SetLoaderExtension(typeof(MGLoader)) 

但是我个人觉得有点无语，一般icon 肯定是ui的一个通用图集，直接搞在一个通用的package不是更好？

而且全局只支持一个，总感觉有点鸡肋

## Component 实例化的自定义

这个控件很有意思

    UIObjectFactory.SetPackageItemExtension(UIPackage.GetItemURL("Particles", "CoolComponent"), typeof(CoolComponent));

# GoWrapper 强行插入的自定义

这个控件充分展示了这个 FairGUI 的优雅了

    Object prefab = Resources.Load("Flame");
    GameObject go = (GameObject)Object.Instantiate(prefab);
    _mainView.GetChild("holder").asGraph.SetNativeObject(new GoWrapper(go));


