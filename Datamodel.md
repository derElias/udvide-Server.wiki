The Udvide Database contains five objects:
1. A **Map** represents a floor in a building. Every map can contain a set of targets. <br />
* Each Map entity is able to store an image which shows the positions of every marker on the floor.
* It is identified by it's unique name.
2. A **target** describes one specific object which is identified by a marker. <br />
* It is identified by a surrogate key. 
* The field deleted marks, wheter the information of the belonging maker should be visible in the mobile app. Obsolete targets are not deleted automatically, when they are marked to delete by the owner but have to be deleted explicitly by the administrator who is in charge of taking care of the building.
* Besides it's surrogate key for the intern identification, it contains another identification number which is used by the vuforia webservice to decide which marker was scanned and which information object has to be sent to the mobile application.
3. A target can be edited by an **user**.
4. An user acts as an **editor** when he works on a target.
5. Every change on a target by an user is recorded in a **transaction Log**.


![](https://github.com/derElias/udvide-Server/blob/master/ERM2.png)

for a view of the concrete implementation please have a look at the [source code](https://github.com/derElias/udvide-Server/blob/master/MySQLDBDDL.sql)