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
$ wget -O ejabberd_19.09.1-0_amd64.deb https://www.process-one.net/downloads/downloads-action.php?file=/ejabberd/19.09.1/ejabberd_19.09.1-0_amd64.deb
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
$ sudo dpkg -i ejabberd_19.09.1-0_amd64.deb
</code>
</pre>
<p>Ejabberd will be installed in the /opt folder, so change your directory to this folder.</p>
<pre>
<code>
$ cd /opt/
$ ls
</code>
</pre>
<p>To check if installation was successful, you should have the following folders ejabberd, ejabberd-19.09.1</p>
<p>In the ejabberd directory, you should have the following folders conf, database, logs.</p>
<p>In the ejabberd-19.09.1 directory, you should have the following folders bin, doc, lib, logs.</p>
<h3>Step 4: Install MySQL</h3>
<pre>
<code>
$ sudo apt-get install mysql-server-5.7
</code>
</pre>
<h3>Step 5: Secure MySQL Installation</h3>
<pre>
<code>
$ sudo mysql_secure_installation
</code>
</pre>
