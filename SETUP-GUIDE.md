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
<pre>
<code>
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

listen:
  -
    port: 5222
    ip: "::"
    module: ejabberd_c2s
    max_stanza_size: 262144
    shaper: c2s_shaper
    access: c2s
    starttls_required: true
  -
    port: 4560
    ip: "::"
    module: ejabberd_xmlrpc
    access_commands:
      xmlrpc_access:
        command: all
        option: []
  -
    port: 5269
    ip: "::"
    module: ejabberd_s2s_in
    max_stanza_size: 524288
  -
    port: 5443
    ip: "::"
    module: ejabberd_http
    tls: true
    request_handlers:
      "/admin": ejabberd_web_admin
      "/api": mod_http_api
      "/bosh": mod_bosh
      "/captcha": ejabberd_captcha
      "/upload": mod_http_upload
      "/ws": ejabberd_http_ws
      "/oauth": ejabberd_oauth
  -
    port: 5280
    ip: "::"
    module: ejabberd_http
    request_handlers:
      "/admin": ejabberd_web_admin
      "/bosh": mod_bosh
      "/ws": ejabberd_http_ws
  -
    port: 1883
    ip: "::"
    module: mod_mqtt
    backlog: 1000

s2s_use_starttls: optional

acl:
  local:
    user_regexp: ""
  loopback:
    ip:
      - 127.0.0.0/8
      - ::1/128
      - ::FFFF:127.0.0.1/128
  admin:
    user:
      - "admin@conversejs.elgg.org"
  xmlrpc_access:
    user:
      - "admin@conversejs.elgg.org"

access_rules:
  local:
    allow: local
  xmlrpc_access:
    allow: xmlrpc_access
  c2s:
    deny: blocked
    allow: all
  announce:
    allow: admin
  configure:
    allow: admin
  muc_create:
    allow: local
  pubsub_createnode:
    allow: local
  trusted_network:
    allow: loopback

api_permissions:
  "console commands":
    from:
      - ejabberd_ctl
    who: all
    what: "*"
  "admin access":
    who:
      access:
        allow:
          acl: loopback
          acl: admin
      oauth:
        scope: "ejabberd:admin"
        access:
          allow:
            acl: loopback
            acl: admin
    what:
      - "*"
      - "!stop"
      - "!start"
  "public commands":
    who:
      ip: 127.0.0.1/8
    what:
      - status
      - connected_users_number

shaper:
  normal: 1000
  fast: 50000

shaper_rules:
  max_user_sessions: 10
  max_user_offline_messages:
    5000: admin
    100: all
  c2s_shaper:
    none: admin
    normal: all
  s2s_shaper: fast

max_fsm_queue: 10000

acme:
   contact: "mailto:admin@conversejs.elgg.org"
   ca_url: "https://acme-v01.api.letsencrypt.org"

modules:
  mod_adhoc: {}
  mod_admin_extra: {}
  mod_announce:
    access: announce
  mod_avatar: {}
  mod_blocking: {}
  mod_bosh: {}
  mod_caps: {}
  mod_carboncopy: {}
  mod_client_state:
    queue_chat_states: true
    queue_pep: false
    queue_presence: true
  mod_configure: {}
  mod_disco: {}
  mod_fail2ban: {}
  mod_http_api: {}
  mod_http_upload:
    file_mode: "0644"
    dir_mode: "0744"
    docroot: /home/pessek/Documents/ejabberd/upload
    rm_on_unregister: true
    get_url: https://@HOST@:5443/upload
    put_url: https://@HOST@:5443/upload
    access: local
    max_size: 25000000
    custom_headers: 
      "Access-Control-Allow-Origin": "*"
      "Access-Control-Allow-Methods": "HEAD, PATCH, DELETE, PUT, GET, POST, DELETE, OPTIONS"
      "Access-Control-Allow-Headers": "Content-Type, Origin, X-Requested-With, Accept"
  mod_last:
    db_type: sql
    use_cache: true
  mod_mam:
    ## Mnesia is limited to 2GB, better to use an SQL backend
    ## For small servers SQLite is a good fit and is very easy
    ## to configure. Uncomment this when you have SQL configured:
    ## db_type: sql
    assume_mam_usage: true
    default: always
    use_cache: true
    db_type: sql
    compress_xml: true
  mod_mqtt: {}
  mod_muc:
    access:
      - allow
    access_admin:
      - allow: admin
    access_create: muc_create
    access_persistent: muc_create
    db_type: sql
    access_mam:
      - allow
    default_room_options:
      allow_subscription: true  # enable MucSub
      mam: true
      allow_private_messages: true
      allow_private_messages_from_visitors: moderators
      allow_query_users: true
      allow_user_invites: true
      allow_visitor_nickchange: true
      allow_visitor_status: true
      anonymous: true
      members_by_default: true
      members_only: true
      moderated: false
      password_protected: false
      captcha_protected: true
      persistent: true
      presence_broadcast: [moderator, participant, visitor]
      public: false
      public_list: false
  mod_muc_admin: {}
  mod_offline:
    db_type: sql
    store_empty_body: true
    access_max_user_messages: max_user_offline_messages
  mod_ping:
    send_pings: true
    ping_interval: 60
    ping_ack_timeout: 32
  mod_privacy:
    db_type: sql
    use_cache: true
  mod_private:
    db_type: sql
    use_cache: true
  mod_proxy65:
    access: local
    max_connections: 5
  mod_pubsub:
    access_createnode: pubsub_createnode
    plugins:
      - flat
      - pep
    ##force_node_config:
      ## Avoid buggy clients to make their bookmarks public
      ##storage:bookmarks:
      ##  access_model: open
     ## access_model: whitelist
  mod_push:
    db_type: sql
    use_cache: true
    include_sender: true
    include_body: true
  mod_push_keepalive:
    resume_timeout: 259200
    wake_on_start: false
    wake_on_timeout: true
  mod_register:
    ## Only accept registration requests from the "trusted"
    ## network (see access_rules section above).
    ## Think twice before enabling registration from any
    ## address. See the Jabber SPAM Manifesto for details:
    ## https://github.com/ge0rg/jabber-spam-fighting-manifesto
    ip_access: trusted_network
  mod_roster:
    versioning: true
    db_type: sql
    use_cache: true
    store_current_id: true
  mod_s2s_dialback: {}
  mod_shared_roster:
    db_type: sql
  mod_stream_mgmt:
    resend_on_timeout: if_offline
  mod_vcard:
    db_type: sql
    use_cache: true
    matches: 30
    allow_return_all: true
  mod_vcard_xupdate: {}
  mod_version:
    show_os: false
  mod_time: {}
  mod_stats: {}

### Local Variables:
### mode: yaml
### End:
### vim: set filetype=yaml tabstop=8
</code>
</pre>