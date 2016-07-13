Unity 开发的坑

#Tiled GPU perf. warning: RenderTexture color surface (0x0) was not clear or discard

http://blog.csdn.net/yuxikuo_1/article/details/44153853

http://forum.unity3d.com/threads/4-2-any-way-to-turn-off-the-tiled-gpu-perf-warning.191906/

我发现，出现这个问题是因为用来接收新像素的RT，在使用前没有清空，
解决这个警告有三种
一个在编辑里面设置，Edit  下的 Graphics Emulation下选择No Emulation
一个是RenderTexture.MarkRestoreExpected()，
最后一个是使用前清空掉

RenderTexture.ReleaseTemporary
RenderTexture.GetTemporary
GetTemporary will internally do a DiscardContents call which helps to avoid costly restore operations on the previous render texture contents.

我查了下 是没有使用 RenderTexture.GetTemporary 清空掉
 


#Shader.Find

shader 要么被材质（材质被预设）引用 or 被预设引用 or 内建的shader 不然打包不会打包进u3d

