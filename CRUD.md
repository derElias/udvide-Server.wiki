[go back to: main](https://github.com/derElias/udvide-Server/wiki/main)

# Summary
This file includes all functions necessary for communication about creating, updating and deleting objects to the content management system.

|Methods||
|---|---|
|[sendAjax(object, subject, verb, callbackMethod)](#sendajax)|passes changes from local storage to the backend by ajax requests|
|[createTarget()](#createtarget)|loads target update window and prepares communication to backend|
|[updateTarget(i)](#updatetarget)|refreshes target information, prepares communication and copies corresponding target in local storage|
|[deleteTarget(i)](#deletetarget)|deletes target object form local storage and sends delete request to backend|
|[createUser()](#createuser)|loads user update field and prepares communication to backend|
|[updateUser(i)](#updateuser)|refreshes user information, prepares communication and copies corresponding user in local storage|
|[deleteUser(i)](#deleteuser)|deletes user object form local storage and sends delete request to backend|
|[sendTargetCRUD()](#sendtargetcrud)|passes target changes to the backend|
|[createMap()](#createmap)|loads map update window and prepares communication to backend|
|[updateMap(i)](#updatemap)|refreshes map information, prepares communication and copies corresponding user in local storage|
|[deleteMap(i)](#deleteMap)|deletes map object form local storage and sends delete request to backend|
|[sendMapCRUD()](#sendMapCRUD)|passes map changes to the backend|
|[sendUserCRUD()](#sendusercrud)|passes user changes to the backend|
|[clickedEntry(i, subject, entrytype)](#clickeentry)| saves changes of the editor-target-relations to the local storage|
|[sendEditorUpdate()](#sendeditorupdate)| passes changes of the editor-target-relation to the backend|

# Methods
### sendAjax
`sendAjax(object, subject, verb, callbackMethod)`

|Parameters||
|---|---|
|object|currently changed object, which shall be passed|
|subject|type of the corresponding object|
|verb|concrete Command to the backend: "create", "read", "readAll", "update", "delete"|
|callbackMethod|function, which is called when the state of the request changes|

This method represents the general gateway to the backend. Most changes done by the user and saved in the local storage is communicated to the backend through this method.<br />
It prepares HTTP-Request by combining the given parameters and sends it to the file ajax.php. The callbackMethod may be used to check the success of the communication or proccess requested information.<br />
   * in case of the verb `readAll`object parameter is ignored
   * in case of the verb `update` the global variable `updateSubject` is read from the local storage and added

### createTarget
`createTarget()`
deletes local storage, sets field `verb` on `create` and calls Method `loadTargetUpdateWindow()`.

### updateTarget
`updateTarget(i)`

|Parameters||
|i|index of corresponding element in the array `targetList`|

deletes local storage, sets field `verb` on `update`, copies given target into local storage and calls Method `loadTargetUpdateWindow()`.

### deleteTarget
`deleteTarget(i)`

|Parameters||
|i|index of corresponding element in the array `targetList`|

deletes local storage, copies given element from the array 'targetList' and passes request to backend. Note, that this implies a call of the method `sendAjax`.

### createUser
`createUser()` 
checks, if a user is already created or updated presently. In this case the creation form is closed. Afterwards the local storage is deleted a another form is opened. 
Futhermore the method sets field `verb` on `create` and calls Method `loadUpdateField()`. The variable `creatingUserCurrently`is set on `true`. This value will be changed when local storrage is deleted by `emptyCRUDStorage` or the request is sended by `sendUserCRUD`.

### updateUser
`updateUser(i)`

|Parameters||
|i|index of corresponding element in the array `targetList`|

checks, if a user is already created or updated presently. In this case the creation form is closed. Afterwards the local storage is deleted a another form is opened. 
Afterwards the method deletes the local storage, sets field `verb` on `update`, copies given user into local storage and calls Method `loadUpdateField()`.The variable `creatingUserCurrently`is set on `true`. This value will be changed when local storrage is deleted by `emptyCRUDStorage` or the request is sended by `sendUserCRUD`.

### deleteUser
`deleteUser(i)`

|Parameters||
|i|index of corresponding element in the array `targetList`|

deletes local storage, copies given element from the array 'userList' and passes request to backend. Note, that this implies a call of the method `sendAjax`.

### sendTargetCRUD
`sendTargetCRUD()`

creates target object form the user input in the target update window and the local storage, where the map and the coordinates of the target are saved. In the case the verb is `update`, the corresponding element is deleted form `targetList`. Afterwards the request is passed by calling `sendAjax`. 

### createMap
`createMap()`
deletes local storage, sets field `verb` on `create` and calls Method `loadMapUpdateWindow()`.

### updatMemap
`updateMap(i)`

Parameters||
|i|index of corresponding element in the array `mapList`|

deletes local storage, sets field `verb` on `update`, copies given map into local storage and calls method `loadMapUpdateWindow()`.

### deleteMap
`deleteMap(i)`

|Parameters||
|i|index of corresponding element in the array `mapList`|

deletes local storage, copies given element from the array 'mapList' and passes request to backend. Note, that this implies a call of the method `sendAjax`.

### sendUserCRUD
`sendUserCRUD()`

creates user object form the user input in the update window. In the case the verb is `update`, the corresponding element is deleted form `userList`. Afterwards the request is passed by calling `sendAjax`. 

### sendMapCRUD
`sendMapCRUD()`

creates map object form the user input in the map update window. In the case the verb is `update`, the corresponding element is deleted form `mapList`. Afterwards the request is passed by calling `sendAjax`.  
   
### clickedEntry  
`clickedEntry(i, subject, entrytype)` 
|Parameters||
|i|index of corresponding element in the corresponding array `userList` or `targetList | 
|subject|name of the element used for reference|
|entrytype|type of the element "user" or "target"|

decides which functions to call [sendEditorUpdate()](#sendeditorupdate), [toggleAssingment(subject)](https://github.com/derElias/udvide-Server/wiki/storage#toggleassingmentsubject), [toggleMarkEntry(i), markEntries(i), unmarkEverything()](https://github.com/derElias/udvide-Server/wiki/frontend#togglemarkentryi)

[<div align="right">go on to: loadContent](https://github.com/derElias/udvide-Server/wiki/loadContent)