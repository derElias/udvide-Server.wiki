[go back to: loadContent](https://github.com/derElias/udvide-Server/wiki/loadContent)

# Summary
represents the local storage contains the most important methods necessary for managing it


|Fields||
|---|---|
|resourcePackage|field used to store HTML files and other resources|
|username|unique identifier of the logged-in user|
|passHash|password of the logged-in user|
|permissions|authorisation level defined by an integer value|
|view|current window defined by an integer value|
|userList|array which includes all known users|
|mapList|array which includes all known maps|
|targetList|array which includes all known targets|
|image|field used for temporary storage|
|map|unique identifier of a map object|
|xPos|field used for temporary storage of the x-Coordinate of target on a map|
|yPos|field used for temporary storage of the y-Coordinate of target on a map|
|verb|temporary storage for the command of an Ajax-request|
|updateSubject|temporary storage of the unique identifier for an Ajax request|
|cretingUsserCurrently|temporary storage to avoid display error in the case of creating more than one user at the same time|
|subjectPermissions|temporary storage of user authorisation|
|subjectType|temporary storage for user-target-relation|
|initial|temporary storage for the first reading process of incoming data|
|tempTarget|temporary storage for a target object|
|tempUser|temporary storage for an user object|
|tempMap|temporary storage for a map object|

# Methods  
### initialRead()   
sends first Ajax request and calls loadHeader() and loadUserAndTargetTable()   
### setMapList(printMethode)   
sends Ajax request to get all maps, saves the values into the local storage and calls the given function  
### setUserList(printMethode)  
sends Ajax request to get all users, saves the values into the local storage and calls the given function  
### setTargetList(printMethode)   
sends Ajax request to get all targets, saves the values into the local storage and calls the given function  
### toggleAssingment(subject)    
toggles the relation of a target to an editor on and of and saves the value into the local storage  
### setTempTargetMap()  
copies the values of the values in the corresponding input fields into the local storage  
###  setPosition(event)    
sets position of a target on a map and saves the values into the storage  
### emptyCRUDStorage()    
deletes all storage fields necessary for creating, updating, reading and deleting objects   
### emptyStorage()  
deletes all storage fields  

[<div align="right">go on to: Markergeneration](https://github.com/derElias/udvide-Server/wiki/Markergeneration)