# Summary
`Udvide`  
abstract class. extends udvide_entity and implements Json_Serializable  

Represents the main actors from the CMS: targets, users, maps  
Objects inheriting from this will be [Serializable](#jsonSerialize), and can be constructed [from a JSON string](#fromjson), an [Associative Array](#fromarray) or be [loaded from a Database](#fromdb) by calling their magic methods [__get]() and [__set]() via the method [set()]() from [udvide_entity]()

|public methods|||
|---|---|---|
|readAll|abstract|read a list of all datasets assoc. with that instance|
|create|abstract|the instance sends its data to the Databases|
|delete|abstract|the instance can be marked as deleted|
|[set](#set)|implemented|Takes an array to set each instance field to the respective $value via __set|
|__set|abstract|tries to call the respective setter|
|__get|abstract|tries to call the respective getter|

# Implemented Methods

### set
`udvide_entity->set($array)`


|Parameters||
|---|---|
|array|the assoc. Array representing the instances fields|

|Returns||
|---|---|
|static|instance|
