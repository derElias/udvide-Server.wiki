Please note, that the only recommended operation system is [Ubuntu Server Edition 16.04.](http://releases.ubuntu.com/16.04/). Due to it's design as a webapplication Udvide Webserver should run on other [LAMP](https://github.com/derElias/udvide-Server/wiki/Serverstructure)-Systems, too. The installation process might be different. 

1. Install Apache2 Webserver in standard version <br />
`sudo apt-get -y install apache2`

2. Install MySQL Server <br />
`sudo apt-get install mysql-server mysql-client` <br />
Provide a password for the root user.

3. Install PHP 7.1 <br />
`sudo add-apt-repository ppa:ondrej/php` <br />
`sudo apt-get update` <br />
`sudo apt-get install php7.1 php7.1-mysql` <br />

4. Install PHP-Pear <br />
`apt-get install php-pear`

5. Install HTTP Request 2 <br />
`pear install HTTP_Request2`

6. Restart Apache2 <br />
`sudo systemctl restart apache2`

7. Check if Apache2 is available <br />
Open browser and point it on <br />
`http://128.0.0.1` <br />
Apache2 Default Page should be shown in your browser window.

8. Change Directory to Apache2 Webapplication Folder <br />
`cd /var/www/html`

9. clone Udivde Server Repository <br />
`git clone https://github.com/derElias/udvide-Server.git` <br />
Apache2 index.php is replaced and redirects now to Udvides Starting Page

10. Check if Udvide Starting Page is available <br />
Point your browser on <br />
`http://128.0.0.1`