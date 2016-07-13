* [Mac 安装破解](http://game.ceeger.com/forum/read.php?tid=13124)
* [全系列Unity3D 4.x.x - 5.x.x 破解Win&Mac!最新Unity3D 5.3.1p1 & 4.7.0 !](http://www.ceeger.com/forum/read.php?tid=23396&page=1)

* [关于unity3d手动激活的方法](http://tieba.baidu.com/p/2947607266)

# Unity 持续集成

* [Unity自动打包工具](http://blog.csdn.net/ynnmnm/article/details/36774715) 

# Unity IOS

[unity3D 搞定任意ios插件](http://www.cnblogs.com/U-tansuo/archive/2012/11/22/unity_ios-plugin.html)

[Unity3d iOS 内购详细流程总汇](http://blog.sina.com.cn/s/blog_4a2183a60101lc8a.html)

[Unity编译至Xcode工程后自动添加文件和库的方法](http://www.onevcat.com/2012/12/xuporter/?utm_source=tuicool&utm_medium=referral)

[C# 基础知识系列]
http://www.cnblogs.com/zhili/category/421637.html



u5 bug collect：

1.Screen position out of view frustum (screen pos 506.000000, 331.000000) (Camera rect 0 0 600 450) ？

[solved-screen-position-out-of-view-frustum](http://forum.unity3d.com/threads/solved-screen-position-out-of-view-frustum.60851/)



# 实用脚本


# 粒子特效池实现

public class mTest11 : MonoBehaviour {

    public ParticleSystem[] childParticleSystems;


    void OnEnable()
    {
        childParticleSystems = GetComponentsInChildren<ParticleSystem>();
    }

    void OnGUI()
    {
        if (GUI.Button(new Rect(10, 10, 150, 100), "I am a button")) Restart();
    }

    void Restart()
    {
        for (int i = 0; childParticleSystems != null && i < childParticleSystems.Length; i++)
        {
            childParticleSystems[i].Simulate(0f, false, true);
            childParticleSystems[i].Stop();
            childParticleSystems[i].Clear();
            childParticleSystems[i].Play();
        }
    }
}

http://pierrechamberlain.ca/blog/2012/10/using-object-pooling-design-particle-system/
http://answers.unity3d.com/questions/257222/recycling-particle-emitter-leaves-particles-in-2-l.html



Anti-Cheat Toolki