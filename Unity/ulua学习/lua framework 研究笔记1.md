lua framework 研究笔记1


* 更新tolua#
 

warp 文件 生成路径 /Assets/ToLua/Source 移动 /Assets/Source

CustomSettings.cs

    public static string saveDir = FrameworkPath + "/Source/Generate/";

然后参考 https://github.com/topameng/tolua/wiki/%E6%9B%B4%E6%96%B0tolua%23

如果 LuaDll.cs 报错 是因为缺失了框架所需要的一些库，对比框架的LuaDll 更新即可

    [DllImport(LUADLL, CallingConvention = CallingConvention.Cdecl)]
    public static extern int luaopen_sproto_core(IntPtr L);

    [DllImport(LUADLL, CallingConvention = CallingConvention.Cdecl)]
    public static extern int luaopen_protobuf_c(IntPtr L);


* 移动下框架路径

AppConst.cs

    public static string FrameworkRoot {
            get {
                return Application.dataPath;
            }
    }

LuaConst.cs

    public static string luaDir = Application.dataPath + "/Lua";
    public static string toluaDir = Application.dataPath + "/ToLua/Lua";