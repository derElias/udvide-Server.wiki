The Udvide Database contains five objects:
1. A **Map** represents a floor in a building. It contains a set of targets. <br />
Each Map entity is able to store a image which shows the positions of every marker on the floor and is identified by it's unique name.
2. A **target** describes one specific object which is identified by a marker. <br />
It is identified by a surogat key. The field deleted marks, wheter the information of the belonging maker should be visible in the mobile app. Obsolete targets are not deleted automatically, when they are marked to delete by the owner but have to be deleted explicitly by the administrator who is in charge of taking care of the building.
3. A target can be edited by an **user**.
4. An user acts as an **editor** when he works on a target.
5. Every change on a target by an user is recorded in a **transaction Log**.


![](https://github.com/derElias/udvide-Server/blob/master/ERM2.png)

for a view of the concrete implementation please have a look at the [source code](https://github.com/derElias/udvide-Server/blob/master/MySQLDBDDL.sql)