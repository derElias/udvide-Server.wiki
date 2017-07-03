# Summary
`target`  
A target object is the internal representation of the marker which is used to identify a specific object in the real world. 

|Private Fields|SQL Values|
|---|---|
|[deleted](#deleted)|defines whether the marker is scannable or not|
|[owner](#owner)|the user who is responsible for the object|
|[content](#content)|the information object which is faded in|
|[xPos](#xPos)|value of the abscissa|
|[yPos](#yPos)|value of the Y-coordinate|
|[map](#map)|map of the floor on which the marker is located|

|Private Fields|Shared Values|
|---|---|
|[vw_id](#vw_id)|identification number which is used by vuforia webservice|
|[image](#image)|an image of the marker|
|[name](#name)|the title of the object|

|Private Fields|Vuforia Webservice|
|---|---|
|[active](#active)|tbd|

|Public Methods||
|---|---|
|[__construct()](#construct)|Constructor|
|[read()](#read)|tbd|
|[readAll()](#readall)|tbd|
|[create()](#create)|creates a new target|
|[update(string $subject = null)](#update)|tbd|
|[pdbupdate($subject)](#pdbupdate)|tbd|
|[pvfupdateobject()](#pvfupdateobject)|tbd|
|[delete()](#delete)|don't show this marker anymore|
|[__set(string $name, $value)](#set)|setter for a given field|
|[__get(string $name)](#get)|getter for a given field|
|[setXPos(int $xPos = null)](#setxpos)|setter for X-coordinate|
|[setYPos(int $yPos = null)](#setypos)|setter for Y-coordinate|
|[setMap(string $map = null)](#setMap)|setter for map field|
|[setImage($image = null)](#setimage)|setter for image field|
|[setName(string $name = null)](#setname)|setter for name field|
|[setActive(bool $active = null)](#setactive)|tbd|
|[getOwner()](#getowner)|getter for owner field|
|[getContent()](#getcontent)|getter for content field|
|[getXPos()](#getxpos)|getter for X-coordinate|
|[getYPos()](#getypos)|getter for Y-coordinate|
|[getMap()](#getmap)|getter for map field|
|[getImage()](#getimage)|getter for image field|
|[getImageAsRawJpg()](#getimageasrawjpg)|getter for image field with a return value as raw file|
|[getImageAsBase64Jpg()](#getimageasbase64jpg)|getter for image field with a return value as a 64base coded JPG file|
|[getImageAsDataUrlJpg()](#getimageasdataurljpg)|tbd|
|[getHeight()](#getheight)|getter for height field|
|[getWidth()](#getwidth)|getter for width field|
|[getName()](#getname)|getter for name|
|[isActive()](#isactive)|getter for active field|


# Private Fields
## SQL Values
### deleted
`$deleted`
tbd

### owner
`$owner`
tbd

### content
`$content`
tbd

### xPos
`$xPos`
tbd

### yPos
`$yPos`
tbd

### map
`$map`
tbd

## Shared Values
### vw_id
`$vw_id`
tbd

### image
`$image`
tbd

### name
`$name` 
tbd

## Vuforia Webservice
### active
`&active`
tbd

# Public Methods

### construct
`__construct()`
tbd

### read
`read()`  
tbd

|Return Value||
|---|---|
|tbd|tbd|

### readAll
`readAll()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### create
`create()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### update
`update(string $subject = null)`
tbd

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### pdbupdate
`pdbupdate($subject)`
tbd

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### pvfupdateobject
`pvfupdateobject()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### delete
`delete()`
tbd 

|Return Value||
|---|---|
|tbd|tbd|

### set
`__set(string $name, $value)`
tbd

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### get
`__get(string $name)`
tbd

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### setXPos
`setXPos(int $xPos = null)`
tbd

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### setYPos
`setYPos(int $yPos = null)`
tbd

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### setMap
`setMap(string $map = null)`
tbd 

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### setImage
`setImage($image = null)`
tbd

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### setName
'setName(string $name = null)'
tbd

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### setActive
`setActive(bool $active = null)`
tbd

|Parameters||
|---|---|
|tbd|tbd|

|Return Value||
|---|---|
|tbd|tbd|

### getOwner
`getOwner()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getContent
`getContent()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getXPos
`getXPos()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getYPos
`getYPos()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getMap
`getMap()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getImage
`getImage()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getImageAsRawJpg
`getImageAsRawJpg()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getImageAsBase64Jpg
`getImageAsBase64Jpg()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getImageAsDataUrlJpg
`getImageAsDataUrlJpg()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getHeight
`getHeight()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getWidth
`getWidth()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### getName
`getName()`
tbd

|Return Value||
|---|---|
|tbd|tbd|

### isActive
`isActive()`
tbd

|Return Value||
|---|---|
|tbd|tbd|