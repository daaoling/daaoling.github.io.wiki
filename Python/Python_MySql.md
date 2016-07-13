TP:FCEE652B

* [Windows安装MySQL-Python问题](#init_0)
* [QuickStart](#init_1)

<h2 id = "init_0">安装MySQL-Python(MySQLdb)问题</h2>

环境 : win7 64 bit  python 2.7 64 bit

easy_intall MySQL-Python 报错

	error: Setup script exited with error: Microsoft Visual C++ 9.0 is required (Una
	ble to find vcvarsall.bat). Get it from http://aka.ms/vcpython27

好像要下一个什么编译器，我下好以后，继续安装

	_mysql.c(42) : fatal error C1083: Cannot open include file: 'config-win.h': No such file or directory    

感觉是缺少了什么配置文件，瞬间就无语了

google之

[Windows下安装mysql-python(MySQLdb)诺干问题及解决方法](http://cyfloel0516.sinaapp.com/?p=193)

基本上我碰到的问题上面的也碰到了

其实很简单，直接用exe安装就可以了

网上搜了一下，既可以用[Pip install **.whl](http://www.lfd.uci.edu/~gohlke/pythonlibs/#mysql-python)，
也可以直接用 ([MySQL-python-1.2.5.win-amd64-py2.7 网盘共享](http://yunpan.cn/ccXguDMy2YeCa) 访问密码 2ba8) 就可以了

*注意*这里是 64bit 指的是64-bit Python environment，不是你 64 bit Operate system, 如果你是32-bit Python environment 在  64 bit Operate system上 要用这个MySQL-python-1.2.5.win32-py2.7.exe

另外还有[MySQLdb 作者发布的exe](http://www.codegood.com) 这个好像还只支持到1.2.3

结果:

![install_MSQLdb_success](https://github.com/daaoling/daaoling.github.io/wiki/img/Python/install_MSQLdb_success.png)

参考:

[my sql connector-python-version](http://dev.mysql.com/doc/connector-python/en/connector-python-versions.html)

[python pep-0249](https://www.python.org/dev/peps/pep-0249/#introduction)

<h2 id = "init_1">QuickStart</h2>

[QuickStart](http://zetcode.com/db/mysqlpython)

[MySQL-Python old wiki](http://mysql-python.sourceforge.net)

[MySQL-Python curGithub](https://github.com/farcepest/MySQLdb1)

[Python操作MySQL以及中文乱码的问题](http://blog.csdn.net/foyuan/article/details/1711100)

