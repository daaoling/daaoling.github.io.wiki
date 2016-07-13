
* [Reset Key At RunTime](#init_0)
* [Spine 导出问题](#init_1)

<h1 id = "init_0">Reset Key At RunTime</h1>

##问题原因:

公司2d项目开发，动画外包的spine。本来在spine里面一切正常，但是导入u3d运行库的时候动画切换的时候原来的动画是好的，一旦切换了就乱帧了。

如下结果：

![pic](https://github.com/daaoling/daaoling.github.io/wiki/img/Spine/1.jpg)

看了一上午资料，发现了来自官网的解释，恍然大悟：

	If no key is set at all for a value, the animation won't change that value. In Spine the skeleton is always reset to the setup pose before an animation is applied. This means if no key is set then skeleton will have the value from the setup pose.

	At runtime, the programmer decides if the skeleton will be reset to the setup pose before applying an animation. If not, it means that if no key is set then the skeleton will keep whatever value was set last.

	For an example where this can be beneficial, an animation is used make a sword attachment visible for the weapon slot. The sword attachment will remain visible even when subsequent animations are played.

	For an example where this can be undesirable, an animation rotates the root bone and leaves it at 45 degrees. The next animation plays and doesn't key the root bone, so the root bone is still rotated 45 degrees. Even if the first animation ended with the root bone rotation at zero, the same situation could occur if the first animation ended prematurely because another animation was played.

	One solution to this is to key every value at frame 0 for every animation. This is tedious for the animator. It is also inefficient at runtime because every value will get set every time the animation is applied (usually 60 times per second). Each value that is keyed has a small cost which is usually negligible (attachment keys slightly more than others). When all values are keyed the costs add up and may be an issue if there are many skeletons being animated on-screen at once.

	It is most efficient to have the programmer reset the skeleton's bones to the setup pose before applying an animation. For attachments, the programmer could reset some or all of the slots to the setup pose when an animation changes.

看了一下 果然是这个原因

![2](https://github.com/daaoling/daaoling.github.io/wiki/img/Spine/2.png)

这根骨骼在冲锋动画初始的时候k了flip 然后在别的动画的时候没有重新K这个flip,最好程序每次动画开始重置一下

对比工程在 [Spine-Unity](https://github.com/daaoling/Spine-Unity) 下面的
	
	/ComparePorject
		/has_error
		/no_error

##解决办法:

SkeletonAnimation.cs:

	public String AnimationName {
		get {
			TrackEntry entry = state.GetCurrent(0);
			return entry == null ? null : entry.Animation.Name;
		}
		set {
			if (_animationName == value)
				return;
			_animationName = value;

            this.Reset();

			if (value == null || value.Length == 0)
				state.ClearTrack(0);
			else
				state.SetAnimation(0, value, loop);
		}
	}


<h2 id = "init_1">Spine 导出问题</h2>

*特别注意,如果外包用了Spine的高级动画功能，你这边导出的话必须要用Spine Pro才能导出，而不是Spien Essential版本*

![3](https://github.com/daaoling/daaoling.github.io/wiki/img/Spine/3.png)

![4](https://github.com/daaoling/daaoling.github.io/wiki/img/Spine/4.png)