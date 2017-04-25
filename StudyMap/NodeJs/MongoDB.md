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

# Quick Start