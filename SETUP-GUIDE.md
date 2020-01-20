This document explains how to install and configure the pessek chat plugin on a Linux server.
## Summary

* Installation and configuration of the ejabberd XMPP Server on Ubuntu
* Installation
* Configuration
* MySQL database creation

## Installation and configuration of the ejabberd XMPP Server in Ubuntu 18.04
In this tutorial we are using the 64 bit deb package

### Step 1: Download Ejabberd

Download the deb package from [https://www.process-one.net/en/ejabberd/downloads/](https://www.process-one.net/en/ejabberd/downloads/) OR alternatively, use wget to download

`$ wget -O ejabberd_19.09-0_amd64.deb https://www.process-one.net/downloads/downloads-action.php?file=/ejabberd/19.09/ejabberd_19.09-0_amd64.deb`

### Step 2: Check glibc version

For Ubuntu, Debian. Ejabberd requires glibc 2.13 or newer.

`$ ldd --version`

### Step 3: Install Ejabberd

Install Ejabberd using the following command:

`$ sudo dpkg -i ejabberd_19.09-0_amd64.deb`

Ejabberd will be installed in the /opt folder, so change your directory to this folder.

`$ cd /opt/`

`$ ls`

To check if installation was successful, you should have the following folders ejabberd, ejabberd-19.09

In the ejabberd directory, you should have the following folders conf, database, logs.

In the ejabberd-19.09 directory, you should have the following folders bin, doc, lib, logs.

### Step 4: Install MySQL

`$ wget http://repo.mysql.com/mysql-apt-config_0.8.12-1_all.deb `

`$ sudo dpkg -i mysql-apt-config_0.8.12-1_all.deb`

During the installation of MySQL apt config package. Select the first line as showing in below screenshot and press enter. Here you can select MySQL version (8.0 or 5.7) to install on your system. Choose version 5.7 After that Select, the last line with text Ok and press enter to complete this.

![](https://user-images.githubusercontent.com/60041160/72706616-c073ca80-3b5e-11ea-909c-84c1b6f0ff92.png)

![](https://user-images.githubusercontent.com/60041160/72706603-b94cbc80-3b5e-11ea-8d83-029d51d3c7b7.png)

Your system is ready for the MySQL installation. Run the following commands to install MySQL

`$ sudo apt install mysql-server`

### Step 5: Secure MySQL Installation

```
$ sudo mysql_secure_installation
$ sudo mysql
mysql> SELECT user,authentication_string,plugin,host FROM mysql.user;
mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
mysql> FLUSH PRIVILEGES;
mysql> exit
```

### Step 6: MySQL database creation

We will use ejabberd with MySQL as a backend for persistent storage.

```
$ mysql –u root -p
mysql> CREATE DATABASE ejabberd;
mysql> CREATE USER 'ejabberd'@'localhost' IDENTIFIED BY 'PASSWORD';
mysql> GRANT ALL PRIVILEGES ON ejabberd.* TO 'ejabberd'@'localhost' WITH GRANT OPTION;
mysql> FLUSH PRIVILEGES;
```

### Step 7: Import the MySQL schema

`$ mysql -u root -p ejabberd < /opt/ejabberd-19.09/lib/ejabberd-19.09/priv/sql/mysql.sql`

### Step 8: Ejabberd configuration

The following modules are mandatory

* ejabberd_xmlrpc
* ejabberd_http (mod_bosh, ejabberd_http_ws, ejabberd_web_admin, mod_http_api, mod_http_upload, ejabberd_oauth)
* mod_muc, mod_mam etc.**_Have a look on my configuration file, you will see all enabled modules_**

In the following configaration file, the host is **_conversejs.elgg.org_**

**_The main configuration file is ejabberd.yml located in /opt/ejabberd/conf/_**

```
$ cd /opt/ejabberd/conf/
$ sudo cp ejabberd.yml ejabberd.yml.back
$ sudo vi ejabberd.yml
```

#### Content of my configuration file

**_The ejabberd user should have access to all xmlrpc command_**
