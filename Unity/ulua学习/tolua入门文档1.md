# tolua 入门文档1

tolua# is a Unity lua static binder solution.
the first solution that analyzes code by reflection and generates wrapper classes.

官方地址 https://github.com/topameng/tolua



* 原理简介
* 库结构介绍 和 cs to lua 的封装
* 来个栗子!
* 新增一个的类
* 开发时 Wrap 类的 GenLuaBinder 具体流程


## 原理简介

lua + luavm/lajit + LuaInterface

c# to lua

    P/Invokes

    [DllImport(LUADLL, CallingConvention = CallingConvention.Cdecl)]
    public static extern int lua_gettop(IntPtr luaState);

lua to c#

    c# class warp => register to lua  => then lua => call

some tip

    [MonoPInvokeCallbackAttribute(typeof(LuaCSFunction))]
	static int UnityEngine_AudioClip_PCMSetPositionCallback(IntPtr L)
    {

    }

Why ? MonoPInvokeCallbackAttribute

    Limited Generics Support
    Unlike traditional Mono/.NET, code on the iPhone is statically compiled ahead of time instead of being compiled on demand by a JIT compiler.

    Mono's Full AOT technology has a few limitations with respect to generics, these are caused because not every possible generic instantiation can be determined up front at compile time. This is not a problem for regular .NET or Mono runtimes as the code is always compiled at runtime using the Just in Time compiler. But this poses a challenge for a static compiler like Xamarin.iOS.

    Some of the common problems that developers run into, include:


[参考](https://developer.xamarin.com/guides/ios/advanced_topics/limitations/)

---

## 库结构介绍

![2](./pic/to_lua_结构介绍.png)

Assets/LuaFramework/Editor
            
     Editor/Packager.cs 打包资源/打包lua

     Editor/CustomSettings.cs
            
            //Wrap 类 导出的路径
            public static string saveDir = FrameworkPath + "/ToLua/Source/Generate/";

Assets/LuaFramework/ToLua
            
    Source/LuaConst.cs
            
            public static string luaDir = Application.dataPath + "/LuaFramework/Lua";
            public static string toluaDir = Application.dataPath + "/LuaFramework/ToLua/Lua";

    Editor/ToLuaMenu.cs
            
            [MenuItem("Lua/Generate All", false, 5)]
            static void GenLuaAll()
            {
                if (EditorApplication.isCompiling)
                {
                    EditorUtility.DisplayDialog("警告", "请等待编辑器完成编译再执行此功能", "确定");
                    return;
                }

                beAutoGen = true;
                // Lua/Gen Lua Delegates
                GenLuaDelegates();
                    
                    //pseudo code
                    for delegate in CustomSettings.customDelegateLis
                        CustomSettings.saveDir + "DelegateFactory.cs"

                AssetDatabase.Refresh();

                //Lua/Gen Lua Wrap Files
                GenerateClassWraps();

                    //pseudo code
                    for type in CustomSettings.customTypeList;
                        Begin Generate lua Wrap for class UnityEngine.Component
                        CustomSettings.saveDir + "UnityEngine_ComponentWrap.cs"
                        
                
                //Lua/Gen LuaBinder File
                GenLuaBinder();
                    
                    CustomSettings.saveDir + "LuaBinder.cs"

                beAutoGen = false;
            }


---

## 来个栗子!

AppConst.cs

    public class AppConst {
        public const bool DebugMode = true;                        //调试模式-用于内部测试
        ///true 把本地代码加载入 lua search path

        /// <summary>
        /// 如果开启更新模式，前提必须启动框架自带服务器端。
        /// 否则就需要自己将StreamingAssets里面的所有内容
        /// 复制到自己的Webserver上面，并修改下面的WebUrl。
        /// </summary>
        public const bool UpdateMode = false;                      //更新模式-默认关闭 

        public const bool LuaBundleMode = false;                   //Lua代码AssetBundle模式-默认关闭 
        ///true => 从加载路径中读取
    }

Game.lua
    
    --初始化完成，发送链接服务器信息--
    function Game.OnInitOK()

        local go = GameObject("test")
        go:AddComponent(typeof(UnityEngine.ParticleSystem))
        go.transform.name = "test"
    
    end

详情请参考 tolua example

---

## 新增一个类

CustomSettings.cs

    public static BindType[] customTypeList =
    {   
        _GT(typeof(LineRenderer)),	  
    };

Game.lua
    
    --初始化完成，发送链接服务器信息--
    function Game.OnInitOK()

        local go = GameObject("test")
        go:AddComponent(typeof(UnityEngine.ParticleSystem))
        go.transform.name = "test"
    
    end

---

## 开发时 Wrap 类的 GenLuaBinder 具体流程

![3](./pic/to_lua_工作流程.png)

ToLuaMenu.cs

    [MenuItem("Lua/Gen LuaBinder File", false, 4)]
    static void GenLuaBinder()
    {
        ToLuaTree<string> tree = InitTree();        
        List<DelegateType> dtList = new List<DelegateType>();

        
        List<DelegateType> list = new List<DelegateType>();

        ************ list 加入 CustomSettings.customDelegateList 的 event
        list.AddRange(CustomSettings.customDelegateList);
        HashSet<Type> set = GetCustomTypeDelegates();

        foreach (Type t in set)
        {
            if (null == list.Find((p) => { return p.type == t; }))
            {
                DelegateType dt = new DelegateType(t);                                
                AddSpaceNameToTree(tree, root, ToLuaExport.GetNameSpace(t, out libname));
                ************ list 加入 GetCustomType 定义的 event
                list.Add(dt);
            }
        }

        ************ rigister warp or delegate in
        ************ public static void Bind(LuaState L)
        GenRegisterInfo(null, sb, list, dtList);

        Action<ToLuaNode<string>> begin = (node) =>
        {
            if (node.value == null)
            {
                return;
            }

            sb.AppendFormat("\t\tL.BeginModule(\"{0}\");\r\n", node.value);
            string space = GetSpaceNameFromTree(node);

            ************ rigister warp or delegate in
            ************ public static void Bind(LuaState L)
            GenRegisterInfo(space, sb, list, dtList);
        };

        Action<ToLuaNode<string>> end = (node) =>
        {
            if (node.value != null)
            {
                sb.AppendLineEx("\t\tL.EndModule();");
            }
        };

        tree.DepthFirstTraversal(begin, end, tree.GetRoot());        
        sb.AppendLineEx("\t\tL.EndModule();");

        ********* dynamicList preload
        ********* public static void Bind(LuaState L)
        if (CustomSettings.dynamicList.Count > 0)
        {
            sb.AppendLineEx("\t\tL.BeginPreLoad();");            

            for (int i = 0; i < CustomSettings.dynamicList.Count; i++)
            {
                Type t1 = CustomSettings.dynamicList[i];
                BindType bt = backupList.Find((p) => { return p.type == t1; });
                sb.AppendFormat("\t\tL.AddPreLoad(\"{0}\", LuaOpen_{1}, typeof({0}));\r\n", bt.name, bt.wrapName);
            }

            sb.AppendLineEx("\t\tL.EndPreLoad();");
        }

        

        for (int i = 0; i < dtList.Count; i++)
        {
            ///event 回调 => DelegateFactory.CreateDelegate
            ///create function
            ToLuaExport.GenEventFunction(dtList[i].type, sb);
        }

        if (CustomSettings.dynamicList.Count > 0)
        {
            ///dynamicList preload
            ///create function
            for (int i = 0; i < CustomSettings.dynamicList.Count; i++)
            {
                Type t = CustomSettings.dynamicList[i];
                BindType bt = backupList.Find((p) => { return p.type == t; });
                GenPreLoadFunction(bt, sb);
            }            
        }
    }



