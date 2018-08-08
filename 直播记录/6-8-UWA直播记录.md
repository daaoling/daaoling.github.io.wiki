音频资源

音质允许的情况下使用MP3

# LoadType 

    Decompress On Load => Audio files will be decompressed as soon as they are loaded
    Compressed In Memory =>  Keep sounds compressed in memory and decompress while playing
    Streaming => Decode sounds on the fly. This method uses a minimal amount of memory to buffer compressed data that is incrementally read from the disk and decoded on the fly 

# Compression Format

    PCM 没怎么压缩
    ADPCM
    Vorbis (ogg)
    
    override for android 
        Mp3

![1](./AudioCompare.png)

# Quality

数值越大 文件越大 音质越好 有些团队设置成1 也没啥问题

![2](./Audio2.png)

![3](./Audio3.png)

![4](./Audio4.png)

![5](./Audio5.png)

# 总结

音频一般考虑几点：音质、文件大小、内存占用大小、加载耗时、播放延迟。
U3D音频资源的若干参数共同决定了这些东西，其实官方文档都有：

    1，文件（压缩）格式\压缩质量\采样频率决定了音质和文件大小，一般原则是音质能接受就尽量压。
    2，压缩格式同样也影响到解压速度（加载耗时\播放延迟），具体看官网文档说明，我们现在是简单的都用Vorbis，追求高压缩率。
    3，加载\播放方式决定了时延和内存占用，一般对于大的背景音乐用streaming，也就是读一段文件解压一段播一段，时延\IO\CPU占用较高，内存占用最小；对于小的不太频繁对时延要求不高的音频用Compressed In Memory，也就是全部加载进内存，但是不解压，播放的时候解一段播一段，内存占用比streaming高，时延比其小；频繁播放的小音效，用Decompress on load，全部加载进内存并且解压，内存占用最大（vobris可以是未解压的10倍），几乎无CPU消耗，时延最小，这里也可以用某种压缩比小但解压飞快的格式+Compressed In Memory，比如ADPCM.