# MySql_Mac_Install

tar zxvf mysql-5.7.15-osx10.11-x86_64.tar.gz 
sudo mv mysql-5.7.14-osx10.11-x86_64 /usr/local # 移动到/user/local 目录下并且新建mysql目录

cd /usr/local
sudo chown -R mysql:mysql mysql
cd mysql


    Prior to 5.7.6, use mysql_install_db on Unix and Unix-like systems

sudo bin/mysqld --initialize --user=mysql
sudo bin/mysqld --initialize-insecure --user=mysql

        On Unix and Unix-like systems, it is important to make sure that the database directories
    and files are owned by the mysql login account so that the server has read and write access to them when you run it later. 
        To ensure this, run mysqld as root and include the --user option as shown here:

        http://dev.mysql.com/doc/refman/5.7/en/data-directory-initialization-mysqld.html

sudo chown -R root .
sudo chown -R mysql data
然后cd bin用:
cd /bin
修改root密码，默认为空，显然不太安全，然后根据提示酌情配置，因为是开发环境不用那么严格限制:
sudo ./mysql_secure_installation 

启动mysql:
sudo ./mysqld_safe 

输入刚才显示的root密码来登录mysql 
修改密码
sudo ./mysql -u root -p
mysql> USE mysql;
mysql> mysql> UPDATE user SET authentication_string=PASSWORD("NEWPASSWORD") WHERE User='root';
mysql> FLUSH PRIVILEGES;
mysql> quit

http://stackoverflow.com/questions/6474775/setting-the-mysql-root-user-password-on-os-x

关闭mysql

sudo ./mysqladmin -u root -p shutdown





http://m.blog.itpub.net/26390465/viewspace-1836692/

所有平台通用的重置root密码的方法
https://dev.mysql.com/doc/refman/5.5/en/resetting-permissions.html