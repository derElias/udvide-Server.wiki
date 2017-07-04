Please note, that the only recommended operation system is [Ubuntu Server Edition 16.04.](http://releases.ubuntu.com/16.04/). Due to it's design as a webapplication Udvide Webserver should run on other [LAMP](https://github.com/derElias/udvide-Server/wiki/Serverstructure)-Systems, too.

1. Install Apache2 Webserver in standard version 
`sudo apt-get -y install apache2`

2. Install MySQL Server
    sudo apt-get install mysql-server mysql-client
Provide a password for the root user.

3. Install PHP 7.0
`sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install php7.1 php7.1-mysql`


Install Mysql server in ubuntu 16.04

From the command line run the following command

    sudo apt-get install mysql-server mysql-client

You will be asked to provide a password for the Mysql root user

New password for the MySQL "root" user:
Repeat password for the MySQL "root" user:

Install php7 in ubuntu 16.04 server

Run the following commands in ubuntu 16.04 server command prompt this will install mysql supported module for php7

    sudo apt-get -y install php7.0 php7.0-mysql

If you want some other modules for php7 you can use the following command to search

    sudo apt-cache search php7.0

Now you need to restart apache2 server using the following command

    sudo systemctl restart apache2