#Sublime Text

* [Install Package Control](#init_0)
* [Config](#init_1)

<h2 id = "init_0">Install Package Control</h2>

##Simple

The simplest method of installation is through the Sublime Text console. The console is accessed via the ctrl+` shortcut or the View > Show Console menu. Once open, paste the appropriate Python code for your version of Sublime Text into the console

Sublime Text 3:
		
	import urllib.request,os,hashlib; h = '2915d1851351e5ee549c20394736b442' + '8bc59f460fa1548d1514676163dafc88'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)

Sublime Text 2:

	import urllib2,os,hashlib; h = '2915d1851351e5ee549c20394736b442' + '8bc59f460fa1548d1514676163dafc88'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); os.makedirs( ipp ) if not os.path.exists(ipp) else None; urllib2.install_opener( urllib2.build_opener( urllib2.ProxyHandler()) ); by = urllib2.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); open( os.path.join( ipp, pf), 'wb' ).write(by) if dh == h else None; print('Error validating download (got %s instead of %s), please try manual install' % (dh, h) if dh != h else 'Please restart Sublime Text to finish installation')

<h2 id = "init_1">Config</h2>

	[
		{ "keys": ["super+shift+s"], "command": "save_all" }
	]


http://dengo.org/archives/970
http://www.zhihu.com/question/24896283
http://blog.csdn.net/cywosp/article/details/31791881

shift+up : 向上逐行选择
command+shift+up:
shift+down : 向下逐行选择
command+shift+down
shift+left : 向左逐字符选择
shift+right : 向右逐字符选择

command+shift+enter : create pre line
command+enter : create next line

command+up : to the begin of file
command+down : to the end of file

[Reference](https://packagecontrol.io/installation)

ctrl+shift+1 当前页面转移到某个分栏
ctrl+1 光标移到某个分栏
alt+shift+1 分栏

ctrl+w 关一个分栏
ctrl+n 开一个分栏



蒜苗肉丝6元
干锅包心菜4元