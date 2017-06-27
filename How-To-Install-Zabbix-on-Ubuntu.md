#man https://www.percona.com/doc/percona-server/LATEST/installation/apt_repo.html

Installing Percona Server from Percona apt repository
1. Fetch the repository packages from Percona web:
> wget https://repo.percona.com/apt/percona-release_0.1-4.xenial_all.deb

2. Install the downloaded package with dpkg. To do that, run the following commands as root or with sudo:
> dpkg -i percona-release_0.1-4.xenial_all.deb

Once you install this package the Percona repositories should be added. You can check the repository setup in the /etc/apt/sources.list.d/percona-release.list

3. Remember to update the local cache:
> sudo apt-get update

4. After that you can install the server package:
> sudo apt-get install percona-server-server-5.7

#man https://www.zabbix.com/documentation/3.2/manual/installation/install_from_packages/repository_installation

Shell commands for Ubuntu 16.04 LTS (xenial):

> wget http://repo.zabbix.com/zabbix/3.2/ubuntu/pool/main/z/zabbix-release/zabbix-release_3.2-1+xenial_all.deb

> dpkg -i zabbix-release_3.2-1+xenial_all.deb

> apt-get update

Installing packages
Here is an example for Zabbix server and web frontend installation with MySQL database:

> apt-get install zabbix-server-mysql zabbix-frontend-php

Creating initial database

Create Zabbix database and user on MySQL by the following commands, where <root_password> shall be replaced with the actual root password (e.g., 

> mysql -uroot

> mysql> create database zabbix character set utf8 collate utf8_bin;

> mysql> grant all privileges on zabbix.* to zabbix@localhost identified by 'zabbix';

> mysql> quit;

Then import initial schema and data. You will be prompted to enter your newly created password.

> zcat /usr/share/doc/zabbix-server-mysql/create.sql.gz | mysql -uzabbix -p zabbix

Database configuration for Zabbix server

Edit server host, name, user and password in zabbix_server.conf as follows, where DBPassword is the password you've set creating initial database::

> vi /etc/zabbix/zabbix_server.conf

`DBHost=localhost`
`DBName=zabbix`
`DBUser=zabbix`
`DBPassword=<password>`

Starting Zabbix server process

Now you may start Zabbix server process and make it start at system boot

> service zabbix-server start

> update-rc.d zabbix-server enable

PHP configuration for Zabbix frontend

Apache configuration file for Zabbix frontend is located in /etc/zabbix/apache.conf. Some PHP settings are already configured. But it's necessary to uncomment the “date.timezone” setting and set the right timezone for you.

`php_value max_execution_time 300`
`php_value memory_limit 128M`
`php_value post_max_size 16M`
`php_value upload_max_filesize 2M`
`php_value max_input_time 300`
`php_value always_populate_raw_post_data -1`
`php_value date.timezone Europe/Riga`

After that you need to restart Apache web server:

> service apache2 restart

Installing frontend...