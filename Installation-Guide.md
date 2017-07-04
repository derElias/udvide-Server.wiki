Please note, that the only recommended operation system is [Ubuntu Server Edition 16.04.](http://releases.ubuntu.com/16.04/). Due to it's design as a webapplication Udvide Webserver should run on other [LAMP](https://github.com/derElias/udvide-Server/wiki/Serverstructure)-Systems, too.

1. Install Apache2 Webserver in standard version <br />
`sudo apt-get -y install apache2`

2. Install MySQL Server <br />
`sudo apt-get install mysql-server mysql-client` <br />
Provide a password for the root user.

3. Install PHP 7.1 <br />
`sudo add-apt-repository ppa:ondrej/php` <br />
`sudo apt-get update` <br />
`sudo apt-get install php7.1 php7.1-mysql` <br />

4. Restart Apache2 <br />
`sudo systemctl restart apache2`

5. Check if Apache2 is available
Open browser and point it on
`http://128.0.0.1`
Apache2 Indexpage should be shown in your browser window.

6. Change Directory to Apache2 Webapplication Folder
`cd /var/www/html´

7. clone Udivde Server Repository
`git clone https://github.com/derElias/udvide-Server.git` 




