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
|[delete()](#delete)|tbd|
|[__set(string $name, $value)](#set)|tbd|
|[__get(string $name)](#get)|tbd|
|[setXPos(int $xPos = null)](#setxpos)|tbd|
|[setYPos(int $yPos = null)](#setypos)|tbd|
|[setMap(string $map = null)](#setMap)|tbd|
|[setImage($image = null)](#setimage)|tbd|
|[setName(string $name = null)](#setname)|tbd|
|[setActive(bool $active = null)](#setactive)|tbd|
|[getOwner()](#getowner)|tbd|
|[getContent()](#getcontent)|tbd|
|[getXPos()](#getxpos)|tbd|
|[getYPos()](#getypos)|tbd|
|[getMap()](#getmap)|tbd|
|[getImage()](#getimage)|tbd|
|[getImageAsRawJpg()](#getimageasrawjpg)|tbd|
|[getImageAsBase64Jpg()](#getimageasbase64jpg)|tbd|
|[getImageAsDataUrlJpg()](#getimageasdataurljpg)|tbd|
|[getHeight()](#getheight)|tbd|
|[getWidth()](#getwidth)|tbd|
|[getName()](#getname)|tbd|
|[isActive()](#isactive)|tbd|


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