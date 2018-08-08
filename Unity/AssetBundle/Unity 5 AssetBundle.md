# Unity 5 AssetBundle

https://forum.unity3d.com/threads/new-assetbundle-build-system-in-unity-5-0.293975/

## Build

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
    UnCompressedAssetBundle(CreateFromFile/fastest)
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

There is 2 Manifest (only editor)
    Per-AssetBundle manifest file
        CRC
        Assets
        ClassTypes => increment build
        editor only => publish 的时候这些基本不需要
    Single manifest file => ManifestAssetBundle 仅仅包含一个 AssetBundleManifest 对象 建议load进来 常驻内存
        include all the assetbundle
        include all the assetbundle dependencies

Asset => AssetBundleMaping
映射关系保存在 
    asset database
    metafile

Incremental Build
    TypeTree Change
        RunTime ClassType Change
            like upgrade to new version of unity
        Script type tree Change
            like change the public members

Generate AssetBundle Hash
只剩下做一个合理的打包策略了

缺点：
    a => b 
    c => b b 默认资源 没有设置ab
    a or c 都会包含 b

## ab Load

## LoadAsset

## best practice

https://unity3d.com/cn/learn/tutorials/topics/best-practices/guide-assetbundles-and-resources?playlist=30089

what is Assets
    guid, local file Id
    guid, file => Instance ID
        Unity 5.4 note: Unity 5.4 altered the representation of transforms in memory. Each root transform's entire child hierarchy is stored in compact, contiguous regions of memory. When instantiating new GameObjects that will be instantly reparented into another hierarchy, consider using the new GameObject.Instantiate overloads which accept a parent argument.
Build
    
    Quick start (Build Result)
    lzm4 vs lz4 (compare link)
    https://catchchallenger.first-world.info/wiki/Quick_Benchmark:_Gzip_vs_Bzip2_vs_LZMA_vs_XZ_vs_LZ4_vs_LZO
    Asset Assignment Strategies(特效/ui/角色)

    lz4 + gzip2 => smaller ab size
    decompress => lz4 load creat from file (主流商业游戏的方式)(框架的核心思想)

Load and unLoad
    
    different load type => loadfromfile
    how to manage loaded assetbundle (unload usage)
        texture => gpu => lose gpu texture => load ab

Download 
    filelist md5 compare
    www (www 多的时候 内存泄露 ／ 不支持线程 / 不支持自定义http)
    native (c or (java/oc)) / c# webrequest(best http)

    UnityWebRequest recommand



资源加载框架思路 ResMoudle

 ab = loadfromfile / async
 asset = ab loadfromassset = matiral / texutre

 ab = loadfromfile / async
 asset = ab loadfromassset = matiral / texutre

 ab = loadfromfile / async
 asset = ab loadfromassset = matiral / texutre
 
 res/streamAsset/persistpath

 so
   
   //ab / tex / sound / material
   public abstract class loader {
       public float progress
       public Async Load() {
           sync / async 
       }
       public void Dispose(){

       }
       public object asset
       public int count +1 / -1
   }
   
loader 组合 ／ 资源引用计数 ／ 路由加载 ／ 可视化调试  HideFlags.HideAndDontSave | static | normal class

ResMger

   bool off = true
    
   resource loader 

    single loader
     => local loader 
        => hot loader 
            => persist loader 
                => download loader 
  
    
    void Update()
    {
        if(loader.count < 0 && loader.auto == true){

        }   
    }
  
lua ab pack

    

res ab pack
