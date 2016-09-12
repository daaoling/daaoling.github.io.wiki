# lua framework 入门文档2

* LuaManager 工具模块讲解
    * LuaLooper => timer
    * lua event dispatch

## LuaManager 模块讲解

* LuaLooper

![luaLoop](./pic/luaLoop.png)

useage: 

可以用来做定时器

    function Main()			
        print "now delay start"
        local timer = Timer.New(delay,0.3,false,true)
        timer:Start()
    end

    function delay()
        print "now delay finish"
    end

 * lua event dispatch