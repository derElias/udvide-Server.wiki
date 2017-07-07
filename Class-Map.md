[go back to: Target](https://github.com/derElias/udvide-Server/wiki/Class-Target)

# Summary
`Map`  
represents a Map with a JPG image and a name  
"permanent storage": SQL Database + VWS

|Private Fields||
|---|---|
|[name](#name)|unique identifier of a map object|
|[image](#image)|GD Resource|

|public methods||
|---|---|
|[read()](#read)|fills instance with database values|
|[readAll()](#readall)|returns assoc. array of all Maps|
|[create()](#create)|sends the data to permanent storage (DB + VWS)|
|[update(string $subject = null)](#update)|updates the permanent storage|
|[delete()](#delete)|marks the data as deleted|
|[__set(string $name, $value)](#set)|magic method redirect access to setters|
|[__get(string $name)](#get)|magic method redirect access to getters|
|[setName(string $name = null)](#setname)|fluent setter|
|[setImage($image = null)](#setimage)|fluent setter|
|[getName()](#getter)|getter|
|[getImage()](#getter)|getter|
|[getImageAsRawJpg()](#getterWithTypeConversion)|getter with type conversion|
|[getImageAsBase64Jpg()](#getterWithTypeConversion)|getter with type conversion|
|[getImageAsDataUrlJpg()](#getterWithTypeConversion)|getter with type conversion|
|[getHeight()](#propertyGetter)|get property|
|[getWidth()](#propertyGetter)|get property|

# Private Fields
### name
`$name`
string name; identifier for each instance

### image
`$image`
a GD resource; stores map image

# Public Methods

### read
`read()`
sync from permanent Storage based on Identifier

|Returns||
|---|---|
|map|this|

### readall
`static readAll()`
returns an associative array of all Maps

|Returns||
|---|---|
|Array|assoc. Array|

### create
`create()`
create permanent Storage dataset from instance

|Returns||
|---|---|
|map|$this|

### update
`update(string $subject = null)`
sync permanent Storage from instance

|Parameters||
|---|---|
|string|subject representing the dataset to overwrite/supplement|

|Returns||
|---|---|
|map|$this|

### delete
`delete()`
marks all permanent stored Data as Deleted

### set
`__set(string $name, $value)`
magic method redirects field access to setter

|Parameters||
|---|---|
|string|$name|
|mixed|$value|

|Returns||
|---|---|
|map|$this|

### get
`__get(string $name)`
magic method redirects field access to setter

|Parameters||
|---|---|
|string|$name|

|Returns||
|---|---|
|mixed|value of field|

### setName
`setName(string $name = null)`
fluent setter for name

|Parameters||
|---|---|
|string|name to be set|

|Returns||
|---|---|
|map|$this|

### setImage
`setImage($image = null)`
fluent Setter for Image
Accepts GD Resource, JPG string, base64 JPG string and DataURI encoded JPG string

|Parameters||
|---|---|
|resource/string|image to be set|

|Returns||
|---|---|
|map|$this|

### getter
usual Getter for Name and Image

### getterWithTypeConversion
`ImageAsRawJpg()`, `getImageAsBase64Jpg()`, `getImageAsDataUrlJpg()`
get the respective Property in the respective Format

|Returns||
|---|---|
|string|image conversion|

### propertyGetter
`getHeight()`,`getWidth()`
get the respective calculated Property  
(height and width of $this->image)

|Returns||
|---|---|
|int|value|

[<div align="right">go on to: Class-User](https://github.com/derElias/udvide-Server/wiki/Class-User)