# Unity 5 AssetBundle

youtube的教程

unity best practice
http://blog.shuiguzi.com/2016/12/15/Assets_Objects_serialization/

知乎的经验
http://catchchallenger.first-world.info/wiki/Quick_Benchmark:_Gzip_vs_Bzip2_vs_LZMA_vs_XZ_vs_LZ4_vs_LZO
https://zhuanlan.zhihu.com/p/25655986

https://blogs.unity3d.com/cn/category/technology/
http://unitytaiwan.blogspot.com/

https://zhuanlan.zhihu.com/p/21949663



build option

始终启动
    CollectDependencies
        Always enable
    DeterministicAssetBundle
        Always enable
    CompleteAssets 
        Deprecated
没修改 
    DisableWriteTypeTree
        4.0 之前不同版本 mobile assetbundle不兼容(默认disable)
        5.0 mobile默认兼容（enable）我觉得还不如不兼容 谁知道又出啥bug
        Not Change
    UnCompressedAssetBundle
        Not Change

新增
    AppendHashToAssetBundleName
        get different name when bundle change
        easy to detect if you want to upload to cdn
    IngoreTypeTreeChanges
        ingore the type tree change
        not compatible with disabletypetree
        disabletypetree 意味着你的assetbundle里面 没有typetree 
        意味着你的runtime 和 assetbundle 必须完全match

unity 处理依赖关系/增量打包

There is 2 Manifest 
    Per-AssetBundle manifest file
        CRC
        Assets
        ClassTypes => increment build
        editor only => publish 的时候这些基本不需要
    Single manifest file => ManifestAssetBundle 仅仅包含一个 AssetBundleManifest 对象 建议load进来 常驻内存
        include all the assetbundle
        include all the assetbundle dependencies


load
    www.assetbundle
        assetbundlestream decompressbuff
    createfromfile
        5.1 support load compress


Asset => AssetBundleMaping
映射关系保存在 
    asset database
    metafile

BuildAssetBundle

AssetBundleBuild

Build

    path.ab
    path.ab.manifest
    asset1.ab
    asset1.ab.manifest


Incremental Build
    TypeTree Change
        RunTime ClassType Change
            like upgrade to new version of unity
        Script type tree Change
            like change the public members
Generate AssetBundle Hash


阿唐的打包
AssetGraph
KSFrameWork ab的加载


https://www.youtube.com/watch?v=gVUgF2ZHveo&t=24s
https://www.youtube.com/watch?v=OU2Yl7iGkwg

https://forum.unity3d.com/threads/new-assetbundle-build-system-in-unity-5-0.293975/
https://forum.unity3d.com/threads/the-assetbundle-manager-tutorial-q-a.354400/#post-2325204

http://forum.china.unity3d.com/thread-16824-1-2.html