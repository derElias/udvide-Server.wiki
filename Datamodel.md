# Entity Relationship Model

![Entity Relationship Model](https://github.com/derElias/udvide-Server/blob/master/ERM2.png)

# Tables
The Udvide Database contains five tables:
## Map
### A _map_ represents a floor in a building. Every map can contain a set of targets. <br />
* **name**: Each Map entity is able to store an image which shows the positions of every marker on the floor.
* **image**: It is identified by it's unique name.
## Target
### A _target_ describes one specific object which is identified by a marker. <br />
* **t_id**: It is identified by a surrogate key. 
* **deleted**: The field deleted marks, wheter the information of the belonging maker should be visible in the mobile app. Obsolete targets are not deleted automatically, when they are marked to delete by the owner but have to be deleted explicitly by the administrator who is in charge of taking care of the building.
* **vw_id**: Besides it's surrogate key for the intern identification, it contains another identification number which is used by the vuforia webservice to decide which marker was scanned. 
* **t_owner**: Every target is owned by an user who can be in possession of different targets.
* **content**: A target entity can include HTML-content to inform about it. 
* **xPos**: The exact postion on which a target is placed on the map is specified by the abscissa ...
* **yPos**: ... and the ordinate coordinate
* **map**: the name of the map on which a target appears is also linked to it's representation in the database.
* **markerImageJPG**: Every target entity stores an image of the marker which flags the target.
## Users
### A target can be edited by _users_ who is able to manipulate many target dependent on his authorization level in matter of his relationship to this specific target.
* **username**: Every user is identified by his unique name. The Udvide webserver interface does not accept dublicated usernames in the act of registration but add an ascending number to a doublet of an existing username. In this way we ensure that every username is one-of-a-kind.
* **deleted**: an target owner is not deleted form the database until an administrator confirms his deregistration.
* **passHash**: an user's passwort is never stored in plaintext but as a MD5 Hashvalue.
* **role**: an user can act in different roles depending on his authorization level. An user can assume the following roles: <br />
a) accountant for the building, who manages all targets of all floors (maps) in the building he is in charge for and appoint their owners. 
b) object (target) owner, who ist able to create or upload a marker and add information content for the specific object he is responsible for. 
c) end user, who utilizes the mobile application and is able to scan object markers and have a look on the corresponding information content. 
* **targetCreateLimit**: The number of targets a user can create is capped to avoid an overflow of target in a specific map.
## Editors
### An user acts as an _editor_ when he works on a target.
An user is able to manipulate many targets depending on his authorization level and every target can be created or changed by many users. 
* **username**: the unique user who is manipulating a specific target.
* **t_id**: the unique target identification number of the target which is edited.
 <br />
Both attributes are necessary to identify an editor correct. 
## Transaction Log
### Every change on a target by an user is recorded in a _transaction Log_.
* **tr_id**: A transaction log has a surrogate key to be identified.
* **t_id**: the identification number of the concernd target ist safed in the log.
* **username**: the unique name of the user, who is responsible for the modification is stored to give the administrator the opportunity to consulate him.

# Implementation
for a view of the concrete implementation please have a look at the [source code](https://github.com/derElias/udvide-Server/blob/master/MySQLDBDDL.sql)