#Ngui打包的一点思考

ngui 自带的图集 优化空间不好 考虑用tp打包 

### 2016-3-29

tp打包两种 

一种是默认用sheet 但是很坑
 怎么说 导出的sprite 只能用2d sprite 难不成我每一个 2d sprite都弄一个材质 ？？？！
 而且我后期要alpha通道剥离的  这个不是更完蛋 总不能每一张图片都剥离一下吧？肯定是图集剥离开来哇
 ugui 貌似也有这问题   所以我后期打算用fairgui

一种就是就是 json 然后用Ngui的图集 去解析 还行

 但是每次打包的图集  用算法出来有可能旋转 有可能不旋转 这不完蛋了！！！ 或者不要旋转 但是还是不如用Ngui原生的呢
 
 最后就是解析 不论旋转不旋转 你都自己处理显示的时候


最后导出json 修改下ngui的代码 自己处理图集的旋转 注意导出json 只能用maxRect算法

///最后做成这样子

NGUIJson.cs

        // Read the rotation value
127     bool rotated = (bool)table["rotated"];
        newSprite.rotated = rotated;
        
        newSprite.x = frameX;
        newSprite.y = frameY;
        newSprite.width = frameW;
        newSprite.height = frameH;

        if (newSprite.rotated)
        {
            newSprite.width = frameH;
            newSprite.height = frameW;
        }

UISprite.cs

	protected override void OnInit ()
	{
		if (!mFillCenter)
		{
			mFillCenter = true;
			centerType = AdvancedType.Invisible;
#if UNITY_EDITOR
			NGUITools.SetDirty(this);
#endif
		}
		base.OnInit();

        iniQua = cachedTransform.localRotation;
		//cachedTransform.localRotation = Quaternion.identity;
	}
    Quaternion iniQua;

    
	/// <summary>
	/// Update the UV coordinates.
	/// </summary>

	protected override void OnUpdate ()
	{
		if (cachedTransform.localRotation != iniQua && mSprite!=null && mSprite.rotated) 
		{
			//Debug.Log("change qua");
			iniQua = cachedTransform.localRotation;
			iniQua *= Quaternion.Euler(Vector3.forward * 90.0f);
			cachedTransform.localRotation = iniQua;
		}

		base.OnUpdate();
		
		if (mChanged || !mSpriteSet)
		{
			mSpriteSet = true;			
            mSprite = null;
			mChanged = true;
		}
	}

### 2016-3-30

最后还是不行 因为如果编辑到运行 再从运行到编辑 你编辑变为90 再到编辑变为180了就 最后还是放弃用ngui原生的图集打包算了

### 2016-7-14

其实没有这么复杂，如果有旋转的话
我这边直接在fill的时候判断一下，进行顶点的变换就好了，

不过这一块涉及到矩阵，呵呵，有点麻烦了吧

UISprite.cs

    public override void SimpleFill(BetterList<Vector3> verts, BetterList<Vector2> uvs, BetterList<Color32> cols)
    {
        Vector4 v = drawingDimensions;
        Vector4 u = drawingUVs;
        Color32 c = drawingColor;
		
        if (mSprite == null) mSprite = atlas.GetSprite(spriteName);
        if (mSprite != null && mSprite.rotated)
        {
            verts.Add(new Vector3(-1.0f * v.y, v.x));
            verts.Add(new Vector3(-1.0f * v.w, v.x));
            verts.Add(new Vector3(-1.0f * v.w, v.z));
            verts.Add(new Vector3(-1.0f * v.y, v.z));
        }
		//1  2
		//0  3
        else
        {
            verts.Add(new Vector3(v.x, v.y));
            verts.Add(new Vector3(v.x, v.w));
            verts.Add(new Vector3(v.z, v.w));
            verts.Add(new Vector3(v.z, v.y));
        }
        

        uvs.Add(new Vector2(u.x, u.y));
        uvs.Add(new Vector2(u.x, u.w));
        uvs.Add(new Vector2(u.z, u.w));
        uvs.Add(new Vector2(u.z, u.y));

        cols.Add(c);
        cols.Add(c);
        cols.Add(c);
        cols.Add(c);
    }






