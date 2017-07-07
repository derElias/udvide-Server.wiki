[go back to: Connection to Vuforia Webservice](https://github.com/derElias/udvide-Server/wiki/Class-access_vfc)

# Description 
This component of the project offers means to the backend to communicate with the database. Please note that this part is also necessary in the case that the Udvide-Websever and the database is located on the same server.

The database connection is implemted in the scripting language PHP (PHP: Hypertext Preprocessor). This decision was made because of PHP's strong support for SQL databases.

The access to the MySQL-database is done via prepared statements. In this way, SQL-Injections can be avoided and a increase of processing speed can be put into effect in the case an entity is requested many times. So Udvide-Webserver benefits form both a rise in security and performance. 

[<div align="right">go on to: Class-Access_DB](https://github.com/derElias/udvide-Server/wiki/Class-Access_DB)