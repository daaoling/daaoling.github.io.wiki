windows server 2008  / mysql 5.7.20 x64


mysqld --initialize-insecure --user=mysql

初始化数据库失败，弹出提示：<font color="red">无法启动此程序，因为计算机丢失MSVCR120.dll......</font>

mysql5.7需要Microsoft Visual C++ 2013
mysql要运行需要这个组件的库


reference:
    http://www.jianshu.com/p/8301aa52658d