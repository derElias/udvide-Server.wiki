# Summary
`udvide_entity`  
abstract class

Represents the all actors from the CMS: Udvide and Connection classes like Editor  

Instances of this class can be initialized by calling their magic methods [__get]() and [__set]() via the method [set()]()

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
