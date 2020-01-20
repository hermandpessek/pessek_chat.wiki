<p>This document explains how to install and configure the pessek chat plugin on a Linux server.</p>

<h2>Summary</h2>
<ul>
    <li>Installation and configuration of the ejabberd XMPP Server on Ubuntu </li>
    <li>Installation</li>
    <li>Configuration</li>
    <li>MySQL database creation</li>
</ul>

<h2>Installation and configuration of the ejabberd XMPP Server in Ubuntu 18.04</h2>
<p>In this tutorial we are using the 64 bit deb package</p>

<h3>Step 1: Download Ejabberd</h3>
<p>Download the deb package from <a href="https://www.process-one.net/en/ejabberd/downloads/" target="_blank" > https://www.process-one.net/en/ejabberd/downloads/</a>
OR alternatively, use wget to download</p2>

<pre>
<code>
$ wget -O ejabberd_19.09-0_amd64.deb https://www.process-one.net/downloads/downloads-action.php?file=/ejabberd/19.09/ejabberd_19.09-0_amd64.deb
</code>
</pre>

<h3>Step 2: Check glibc version </h3>
For Ubuntu, Debian. Ejabberd requires glibc 2.13 or newer.
<pre>
<code>
$ ldd --version
</code>
</pre>
<h3>Step 3: Install Ejabberd</h3>
Install Ejabberd using the following command:
<pre>
<code>
$ sudo dpkg -i ejabberd_19.09-0_amd64.deb
</code>
</pre>
<p>Ejabberd will be installed in the /opt folder, so change your directory to this folder.</p>
<pre>
<code>
$ cd /opt/
$ ls
</code>
</pre>
<p>To check if installation was successful, you should have the following folders ejabberd, ejabberd-19.09</p>
<p>In the ejabberd directory, you should have the following folders conf, database, logs.</p>
<p>In the ejabberd-19.09 directory, you should have the following folders bin, doc, lib, logs.</p>
<h3>Step 4: Install MySQL</h3>
<pre>
<code>
$ wget http://repo.mysql.com/mysql-apt-config_0.8.12-1_all.deb 
$ sudo dpkg -i mysql-apt-config_0.8.12-1_all.deb
</code>
</pre>
<p>
During the installation of MySQL apt config package. Select the first line as showing in below screenshot and press enter. Here you can select MySQL version (8.0 or 5.7) to install on your system. Choose version 5.7 After that Select, the last line with text Ok and press enter to complete this.</p>
<p>
<img src="https://user-images.githubusercontent.com/60041160/72706616-c073ca80-3b5e-11ea-909c-84c1b6f0ff92.png">
</p>
<p>
<img src="https://user-images.githubusercontent.com/60041160/72706603-b94cbc80-3b5e-11ea-8d83-029d51d3c7b7.png">
</p>
<p>Your system is ready for the MySQL installation. Run the following commands to install MySQL</p>
<pre>
<code>
$ sudo apt install mysql-server
</code>
</pre>
<h3>Step 5: Secure MySQL Installation</h3>
<pre>
<code>
$ sudo mysql_secure_installation
$ sudo mysql
mysql> SELECT user,authentication_string,plugin,host FROM mysql.user;
mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
mysql> FLUSH PRIVILEGES;
mysql> exit
</code>
</pre>
<h3>Step 6: MySQL database creation</h3>
<p>We will use ejabberd with MySQL as a backend for persistent storage.</p>
<pre>
<code>
$ mysql –u root -p
mysql> CREATE DATABASE ejabberd;
mysql> CREATE USER 'ejabberd'@'localhost' IDENTIFIED BY 'PASSWORD';
mysql> GRANT ALL PRIVILEGES ON ejabberd.* TO 'ejabberd'@'localhost' WITH GRANT OPTION;
mysql> FLUSH PRIVILEGES;
</code>
</pre>
<h3>Step 7: Import the MySQL schema</h3>
<pre>
<code>
$ mysql -u root -p ejabberd < /opt/ejabberd-19.09/lib/ejabberd-19.09/priv/sql/mysql.sql
</code>
</pre>
<h3>Step 8: Ejabberd configuration</h3>
<p>The following modules are mandatory</p>
<ul>
    <li>ejabberd_xmlrpc</li>mod_muc
    <li>ejabberd_http (mod_bosh, ejabberd_http_ws, ejabberd_web_admin, mod_http_api, mod_http_upload, ejabberd_oauth)</li>
    <li>mod_muc, mod_mam etc. <b><i>Have a look on my configuration file, you will see all enabled modules</i></b></li>
</ul>
<p>In the following configaration file, the host is <b><i>conversejs.elgg.org</i></b></p>
<p><b><i>The main configuration file is ejabberd.yml located in /opt/ejabberd/conf/</i></b></p>
<pre>
<code>
$ cd /opt/ejabberd/conf/
$ sudo cp ejabberd.yml ejabberd.yml.back
$ sudo vi ejabberd.yml
</code>
</pre>
<h4>Content of my configuration file</h4>
<b><i>The ejabberd user should have access to all xmlrpc command</i></b></p>
```yaml
###
###'           ejabberd configuration file
###
### The parameters used in this configuration file are explained at
###
###       https://docs.ejabberd.im/
###
### The configuration file is written in YAML.
### *******************************************************
### *******           !!! WARNING !!!               *******
### *******     YAML IS INDENTATION SENSITIVE       *******
### ******* MAKE SURE YOU INDENT SECTIONS CORRECTLY *******
### *******************************************************
### Refer to http://en.wikipedia.org/wiki/YAML for the brief description.
###

hosts:
  - "conversejs.elgg.org"

loglevel: 4
log_rotate_size: 10485760
log_rotate_date: ""
log_rotate_count: 1
log_rate_limit: 100

certfiles:
  - "/opt/ejabberd/conf/server.pem"
##  - "/etc/letsencrypt/live/localhost/fullchain.pem"
##  - "/etc/letsencrypt/live/localhost/privkey.pem"

ca_file: "/opt/ejabberd/conf/cacert.pem"

commands_admin_access: xmlrpc_access

host_config:
  "conversejs.elgg.org":
     auth_method: sql
     sql_type: mysql
     sql_server: "localhost"
     sql_database: "ejabberd"
     sql_username: "ejabberd"
     sql_password: "ejabberd"
     sql_port: 3306
