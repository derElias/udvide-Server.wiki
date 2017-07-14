[go back to:Known-Bugs](https://github.com/derElias/udvide-Server/wiki/Known-Bugs)

Please note, that the only recommended operation system is [Ubuntu Server Edition 16.04.](http://releases.ubuntu.com/16.04/). Due to it's design as a webapplication Udvide Webserver should run on other [LAMP](https://github.com/derElias/udvide-Server/wiki/Serverstructure)-Systems, too. The installation process might be different. 

### ubuntu-setup<br />
1. Install Apache2 Webserver in standard version <br />
`sudo apt-get -y install apache2`

2. Install a MySQL Server <br />
e.g.
`sudo apt-get install mysql-server mysql-client` <br />
Provide a password for the root user.

3. Install PHP 7.1 <br />
`sudo add-apt-repository ppa:ondrej/php` <br />
`sudo apt-get update` <br />
`sudo apt-get install php7.1 php7.1-mysql` <br />

4. Restart Apache2 <br />
`sudo systemctl restart apache2`

5. Check if Apache2 is available <br />
Open browser and point it on <br />
`http://127.0.0.1` <br />
Apache2 Default Page should be shown in your browser window.

6. Optional: Install phpMyAdmin
For easier maintenance follow [these instructions](https://docs.phpmyadmin.net/en/latest/setup.html#linux-distributions) to install phpMyAdmin

7. Change Directory to Apache2 Webapplication Folder <br />
`cd /var/www/html`

8. clone Udivde Server Repository <br />
`git clone https://github.com/derElias/udvide-Server.git` <br />

9. Install composer <br />
[follow the instructions on this page: getcomposer.org](https://getcomposer.org/doc/00-intro.md)
udvide will work with either a local or a global install

10. Use Composer to install all dependencies <br />
Go to the projects root folder and execute
`composer install`
or respectively
`php composer.phar install`

11. Database setup:

11.0
You have to get or create two files:

A `localsettings.php` a php file that defines two constants like this:

    <?php
    define('HTTP_REQUEST2_PATH','HTTP/Request2.php'); // maybe not required due to composer usage
    define('THIS_IS_PRODUCTIOOOON',true);

B `keys.json` a json file holding the secret keys for your system and vuforia access similar to:

    {
      "secret": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
      "access": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
      "pepper": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
    }

You can get the secret and the access key from your vuforia account  
The pepper will be used to pepper the users passwords. you should generate one yourself.

11.1 DDL

open settings.php in your favourite text-editor and look at line 17 and 18.
Edit the second parameters to match an access to the MYSQL Database set up earlier
Example:

     define('SQL_DB_SERVER', 'localhost');
     define('SQL_DB_USERNAME', 'udvideUser');
     define('SQL_DB_PASSWORD', 'Udvide123');
     define('SQL_DB_NAME', 'udvide');
     define('SQL_DB_CHARSET', 'utf8mb4');

Do not change CHARSET or DB_NAME if you do not know what you are doing

EDIT: AFTER THIS EXECUTE THE STATEMENT IN MySQLDDL.sql on your database

11.2 DML

You can fill the System with a sample DataSet by sending a GET request to localhost/setup.php
e.g. using a browser and navigating there.
This DataSet seta up the following users (passwords):

  - root (plzHackMe),
  - BBT/Admin (iAmBad),
  - BBT/Editor (iAmBad)

To run the Black Box Tests BBT/Admin and BBT/Editor are required
root is basically required for anything.

12. DELETE setup.php for secuity reasons

13. Check if Udvide Starting Page is available <br />
Point your browser on <br />
`http://127.0.0.1`
if you see a login mask you are good.

14. First steps
The first thing you should do, if you set up using setup.php, is changing the password for the root account.
To do this,

  - log in using 'root' as username and 'plzHackMe' as password, 
  - click on the "[root] root" user (yourself)
  - type in a new password in the "password" field
  - click the little save icon

15. refresh the site and login with your new credentials.  

### windows-setup<br />

1. If you are testing or developing Install xampp bundle with PHP 7.1.4 or above <br />
For live purposes setup a Apache2 Server with PHP 7.1.4 or above and install a MySQL Database or equivalent. Also make sure to have a suitable way to maintain the database as you're required to execute one sql script directly on the database;  


2. clone Udivde Server Repository somewhere on the machine<br />
`git clone https://github.com/derElias/udvide-Server.git` <br />

3. edit the config of the Apache module (httpd.conf)</br>
set the `DocumentRoot ""` to the directory of the Udvide Server Repository</br>
eg. `DocumentRoot "C:/udvide-Server"`</br>
copy the following code into the config below the DocumentRoot and set it to your server directory:

    <Directory "what you put above - e.g. C:/udvideServer">
    Options Indexes FollowSymLinks Includes ExecCGI
    AllowOverride All
    Require all granted
    </Directory>

5. Install composer <br />
[follow the instructions on this page: getcomposer.org](https://getcomposer.org/doc/00-intro.md)
udvide will work with either a local or a global install</br>

6. Use Composer to install all dependencies <br />
Go to the projects root folder and execute<br />
`composer install`<br />
or respectively<br />
`php composer.phar install`<br />

7. follow the ubuntu-setup-guide at step 11.
