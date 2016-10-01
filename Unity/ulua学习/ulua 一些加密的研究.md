#ulua 一些加密的研究


苹果要求老的app需要在6月份后支持64位，新的app从2.1开始就必须支持64bit。
由于我们用了luajit，而luajit2.0.x版本只支持32bit。在2.1版本开始支持64bit了，但目前只是alpha版本

可能陷阱
1: 目前luajit 2.1只是alpha版本，有没有大的bug不清楚

2:在arm64平台下的luajit的bytecode与早前的bytecode有区别无法直接在mac下编译后在arm64平台使用。
它使用了最新的lj_gc64与lj_fr2。所以直接在macos下编译的lua代码不能在ios上运行。需要上传源代码在ios下编译

http://blog.csdn.net/dragoncheng/article/details/43482109

luajit: win, Android 使用luajit 2.0.4stable

luavm: mac使用luac编译, iOS 使用luac (luavm) 

luajit_ios: ios可以选择使用luajit2.1beta编译字节码

http://blog.csdn.net/michaelpengcn/article/details/50844068


AppConst.cs

    public const bool LuaByteMode = false;                     //Lua字节码模式-默认关闭 

如果使用编码方式的话要注意 ios 底层库是用luajit2.1的

pc: build_win32.sh build_win64.h (mingw + luajit2.0.4) 
android: build_arm.sh build_x86.sh (mingw + luajit2.0.4) 
mac: build_osx.sh (xcode + luac5.1.5 luajit can't run in unity5) 
ios: build_ios.sh (xcode + luajit2.1 beta) 