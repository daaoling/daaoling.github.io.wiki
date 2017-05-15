# Install On Windows

1.[download](https://www.mongodb.com/download-center#community)

2.create dbpath 
![dbpath](./mongo_dbpath.png)

3.Start MongoDB

    C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe

4.client conncet MongoDB

    C:\Program Files\MongoDB\Server\3.4\bin\mongo.exe

# install as services


1.Create directories.

Create directories for your database and log files:

    mkdir c:\data\db
    mkdir c:\data\log

2.Create a configuration file.

C:\Program Files\MongoDB\Server\3.4\mongod.cfg

    systemLog:
        destination: file
        path: c:\data\log\mongod.log
    storage:
        dbPath: c:\data\db

3.start services

![start_mongo](./start_mongodb.png)

# Center OS

https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/

Create a /etc/yum.repos.d/mongodb-org-3.4.repo file so that you can install MongoDB directly, using yum.

sudo yum install -y mongodb-org

systemctl start mongod.service

systemctl list-units --type service

<!--https://www.cyberciti.biz/faq/check-running-services-in-rhel-redhat-fedora-centoslinux/-->

