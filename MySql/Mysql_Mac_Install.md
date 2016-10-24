# MySql_Mac_Install

sudo mv mysql-5.7.14-osx10.11-x86_64 /usr/local/mysql
cd /usr/local
sudo chown -R mysql:mysql mysql
cd mysql


    Prior to 5.7.6, use mysql_install_db on Unix and Unix-like systems

sudo mysql/bin/mysqld --initialize --user=mysql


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

输入刚才设置的root密码来登录mysql
sudo ./mysql -u root -p 
停止mysql:
sudo ./mysqld_safe stop 

KxPyw><ui9jX