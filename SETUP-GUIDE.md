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
