
#1.授权

	grant all on *.* to 'root'@'%'; 
  (5.7.20 error ERROR 1133 (42000): Can't find any matching row in the user table)

MySQL does not support wildcards in user names. To refer to an anonymous user, specify an account with an empty user name with the GRANT statement:

	GRANT ALL ON test.* TO ''@'localhost';

In this case, any user who connects from the local host with the correct password for the anonymous user will be permitted access, with the privileges associated with the anonymous-user account.


mysql> grant all privileges on *.* to 'root'@'%' identified by '123456' with gra
nt option;
Query OK, 0 rows affected (0.01 sec)

mysql> flush privileges;

参考:

[GRANT Syntax](http://dev.mysql.com/doc/refman/5.7/en/grant.html#grant-privileges)

[The MySQL Access Privilege System](http://dev.mysql.com/doc/refman/5.7/en/privilege-system.html)

#2.bind-address

[--bind-address=addr](https://dev.mysql.com/doc/refman/5.7/en/server-options.html)

if the address is 0.0.0.0, the server accepts TCP/IP connections on all server host IPv4 interfaces

#3.最后 关闭自己的防火墙



SET PASSWORD syntax for MySQL 5.7.6 and higher:

SET PASSWORD [FOR user] = password_option

password_option: {
    PASSWORD('auth_string')
  | 'auth_string'
}
SET PASSWORD syntax before MySQL 5.7.6:

SET PASSWORD [FOR user] = password_option

password_option: {
    PASSWORD('auth_string')
  | OLD_PASSWORD('auth_string')
  | 'hash_string