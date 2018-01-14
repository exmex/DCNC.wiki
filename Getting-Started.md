# Index

1. [Requirements](#requirements)
2. [Download Repository](#download-repository)
3. [Building DCNC](#building-dcnc)
4. [Setting up MySQL](#setting-up-mysql)
5. [Configuring DCNC](#configuring-dcnc)
6. [Starting DCNC](#starting-dcnc)
7. [Connecting to DCNC](#connecting-to-dcnc)

# Requirements

* [Visual Studio 2015](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15) or higher (C#)
* [MySQL](https://dev.mysql.com/downloads/mysql/) >= 5.6 (**DCNC was not tested against MariaDB**)
* [DCNC Hook](https://github.com/exmex/DCNC-Tools/tree/master/Injector/Hook) & [Injector](https://github.com/exmex/DCNC-Tools/tree/master/Injector/Launcher) or RiceLauncher

# Download Repository

1. Download the repository [here](https://github.com/exmex/DCNC/archive/master.zip)
2. Extract the .zip file in C: (You could also extract it somewhere else, but then you've to modify the paths in this guide.)

# Building DCNC

1. Open src/NeoCity.sln with Visual Studio 2015
2. Change from `Debug` to `Release`
3. Click Build -> Build Solution (Or CTRL+SHIFT+B)

# Setting up MySQL

1. Download and install MySQL Community Server ([x86](https://downloads.mysql.com/archives/get/file/mysql-5.6.13-win32.zip) or [x64](https://downloads.mysql.com/archives/get/file/mysql-5.6.13-winx64.zip))
2. Open a cmd window (Win+R and type in ```cmd```)
3. Execute the following command
* (Replace `123456` with the password you specified in the installation at step [Setting up MySQL](#Setting-up-MySQL))
```
mysql -uroot -p123456 -e create schema `DCNC`
```

4. Import the Database tables by executing the following command
* (Replace `123456` with the password you specified in the installation at step [Setting up MySQL](#Setting-up-MySQL))
```
mysql -uroot -p123456 <> C:\DCNC\sql\DCMM.sql
```

# Configuring DCNC

1. Go into the `system` directory and create a folder called `user`
2. In the user folder create another folder called `conf`
3. Create a file called `database.conf` inside the newly created conf folder.

Your directory structure should look like this:
```
- system
-- conf
-- user
--- conf
---- database.conf
```

4. Inside database.conf configure your password. (Replace `123456` with the password you specified in the installation at step [Setting up MySQL](#Setting-up-MySQL))
* Note: You can override any configuration file this way. It is however noted that you **should NOT** just edit the files inside `system/conf/` because they'll be overwritten when you update DCNC. Always create the same file inside your `user` directory. (Without the include line)

```
host     : 127.0.0.1
port     : 3306
user     : root
pass     : 123456
database : DCNC
```

# Starting DCNC
1. Congratulations on making it this far. Now you're ready to start the server. At the time of writing this guide there is no specified order in which you have to start the servers. It is however recommended to start the server **BEFORE** the client because in testing the client couldn't sometimes connect to the server when starting the client first.

# Connecting to DCNC

1. amPerl was so kind to release an injector with launcher called `RiceLauncher` this is the recommended method of running the client since DCNC Hook & Injector is still in early developmentphase. Please seek it out yourself.