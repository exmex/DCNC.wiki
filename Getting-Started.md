# Index

1. [Requirements](#Requirements)
1. [Download Repository](#Download-Repository)
2. [Setting up MySQL](#Setting-up-MySQL)
3. [Configuring DCNC](#Configuring-DCNC)
4. [Starting DCNC](#Starting-DCNC)
5. [Connecting to DCNC](#Connecting-to-DCNC)

# Requirements

* MySQL >= 5.6
* DCNC Hook & Injector or RiceLauncher

# Download Repository

1. Download the repository [here](https://github.com/exmex/DCNC/archive/master.zip)
2. Extract the .zip file in C: (You could also extract it somewhere else, but then you've to modify the paths in this guide.)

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

# Starting-DCNC
1. Congratulations on making this far. Now you're ready to start the server. At the time of writing this guide there is no specified order in which you have to start the servers. It is however recommended to start the server **BEFORE** the client because in testing the client couldn't sometimes connect to the server when starting the client first.

# Connecting-to-DCNC

1. amPerl was so kind to release a injector with launcher called `RiceLauncher` this is the recommended method of running the client since DCNC Hook & Injector is still in early developmentphase. Please seek it out yourself.