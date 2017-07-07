# Summary
represents the local 


|Fields||
|---|---|
|username|unique identifier of the logged-in user|
|passHash|password of the logged-in user|
|permissions|authorization level defined by an integer value|
|view|current window defined by an integer value|
|userList|array which includes all known users|
|mapList|array which includes all known maps|
|targetList|array which includes all known targets|
|image|field used for temporary storage|
|map|unique identifier of a map object|
|xPos|field use for temporary storage of the x-Coordinate of target on a map|
|yPos|field use for temporary storage of the y-Coordinate of target on a map|
|verb|temporary storage for the command of an Ajax-request|
|updateSubject|temporary storage of the unique identifier for an Ajax request|
|cretingUsserCurrently|temporary storage to avoid dislay error in the case of creating more than one user at the same time|
|subjectPermissions|temporary storage of user authorization|
|subjectType|temporary storage for user-target-relation|
|initial|temporary storage for the first reading process of incomming data|
|tempTarget|temporary storage for a target object|
|tempUser|temporary storage for an user object|
|tempMap|temporary storage for a map object|


# Methods

### initialRead



sends first Ajax request


|Parameters||
|---|---|
|||