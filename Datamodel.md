The Udvide Database contains five entities:
1. A **Map** represents a floor in a building. It contains a set of targets. <br />
Each Map entity is able to store a image which shows the positions of every marker on the floor.
2. A **target** describes one specific object which is identified by a marker.
3. A target can be edited by an **user**.
4. An user acts as an **editor** when he works on a target.
5. Every change on a target by an user is recorded in a **transaction Log**.


![](https://github.com/derElias/udvide-Server/blob/master/ERM2.png)

for a view of the concrete implementation please have a look at the [source code](https://github.com/derElias/udvide-Server/blob/master/MySQLDBDDL.sql)