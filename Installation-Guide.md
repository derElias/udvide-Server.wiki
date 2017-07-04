Please note, that the only recommended operation system is [Ubuntu Server Edition 16.04.](http://releases.ubuntu.com/16.04/). Due to it's design as a webapplication Udvide Webserver should run on other [LAMP](https://github.com/derElias/udvide-Server/wiki/Serverstructure)-Systems, too.

1. Install Apache2 Webserver in standard version 
`sudo apt-get -y install apache2`

2. Install MySQL Server
`sudo apt-get install mysql-server mysql-client`
Provide a password for the root user.

3. Install PHP 7.1
`sudo add-apt-repository ppa:ondrej/php`
`sudo apt-get update`
`sudo apt-get install php7.1 php7.1-mysql`

4. Restart Apache2
`sudo systemctl restart apache2`