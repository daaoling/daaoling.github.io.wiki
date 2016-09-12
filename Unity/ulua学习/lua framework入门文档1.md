# lua framework 入门文档1 - mvc

* 开始一个简单的MVC
    * 动态require
    * View => LuaBehaviour
    * Controller => Delegate
    
## 开始一个简单的MVC

* 动态require

set type in customTypeList/dynamicList

    require "testBehaviour"

---

* LuaBehaviour

Main.lua

    function Main()			
        local go = UnityEngine.GameObject()
        go:AddComponent(typeof(testBehaviour))
        go.transform.name = "test"
    end

    test = {}

    function test.Start()
    logWarn("................. test.Start");
    end

![luabehaviour](./pic/luabehaviour.png)

---

* Controller => Delegate

Main.lua

    function test.register(listener)
        if listener.onClick then
            listener.onClick = listener.onClick + OnClick                      
        else
            listener.onClick = OnClick
        end  
    end

    function OnClick(go)
        logWarn("................. OnClick"..go.name);
    end

---

## 框架MVC的整合

* pureMVC

---

* 运行流程

![1](./pic/ulua时序图.png)

