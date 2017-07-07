[go back to: Class-dbaccessPDOUdv](https://github.com/derElias/udvide-Server/wiki/Class-dbaccessPDOUdv)
# Summary
`Udvide`  
abstract class. extends udvide_entity and implements Json_Serializable  

Represents the main actors from the CMS: targets, users, maps  
Objects inheriting from this will be [Serializable](#jsonSerialize), and can be constructed [from a JSON string](#fromjson), an [Associative Array](#fromarray) or be [loaded from a Database](#fromdb) by calling their magic methods [__get]() and [__set]() via the method [set()]() from [udvide_entity]()

|public methods|||
|---|---|---|
|[fromDB(string $name = '')](#fromdb)|implemented|creates an Instance from Database|
|[fromArray(array $array = null)](#fromarray)|implemented|creates an Instance from an array|
|[fromJSON(string $json = '')](#fromjson)|implemented|creates an Instance from a JSON string|
|[read()](#read)|abstract|the instance has to have a method to get its data from the Databases|
|[update(string $subject = null)](#update)|abstract|the instance has to have a method to manipulate its data in the databases|
|[setName(string $name)](#setname)|abstract|the instance has to have a method to define its Identificator|
|[jsonSerialize()](#jsonSerialize)|implemented|transforms the instance to a serializable Array|


# Public Static Methods

### fromDB
`fromDB(string $name = '')`
creates an instance from a DB-row based on its Identifier (name/username), where the column-names are analog to the field names and uses set() to fill a new instance with the result.
Its basically a constructor of the static class.

|Parameters||
|---|---|
|name|the identifier of the Database Entry|

|Returns||
|---|---|
|static|instance|

### fromArray
`fromArray(array $array = null)`
creates an instance from an associative Array, where the keys are analog to the field names and uses set() to fill a new instance with the result. ($key=>$value ==> $this->key = $value)
Its basically a constructor of the static class.

|Parameters||
|---|---|
|array|an assoc. Array|

|Returns||
|---|---|
|static|instance|

### fromJson
`fromJSON(string $json = '')`
creates an instance from an JSON string, where the keys are analog to the field names and uses set() to fill a new instance with the result.
Its basically a constructor of the static class.

|Parameters||
|---|---|
|string|JSON conform string|

|Returns||
|---|---|
|static|instance|

# Public Methods
### jsonSerialize
implemented from Json_Serializable
`jsonSerialize()`
Converts all protected and public fields of an instance to an Array, while converting any GD resources to DataURI JPGs

|Returns||
|---|---|
|array|assoc. Array serializable|

[<div align="right">go on to: Class-Target](https://github.com/derElias/udvide-Server/wiki/Class-Target)