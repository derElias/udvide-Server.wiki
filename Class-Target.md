[go back to: Udvide](https://github.com/derElias/udvide-Server/wiki/abstract-class-Udvide)

# Summary
A target object is the internal representation of the target which is used to identify a specific object in the real world. 

|Private Fields|SQL Values|
|---|---|
|[deleted](#deleted)|flag - target will not show up if set|
|[owner](#owner)|the user who is responsible for the object|
|[content](#content)|the field for the AR-content|
|[xPos](#xPos)|value of the abscissa|
|[yPos](#yPos)|value of the Y-coordinate|
|[map](#map)|map of the floor on which the marker is located|
||**Shared Values**|
|[vw_id](#vw_id)|identification number which is used by vuforia webservice|
|[image](#image)|an image of the marker|
|[name](#name)|the title of the object|
||**Vuforia Webservice**|
|[active](#active)|defines wheather the marker is scanable|
||**VWS generated**|
|[vwgen_upload_date](#vwgenerated)|The "YYYY-MM-DD" formated Uploaddate|
|[vwgen_tracking_rating](#vwgenerated)|0-5 5 best rating|
|[vwgen_total_recos](#vwgenerated)|sum of all recognitions - might be higher than actual reach|
|[vwgen_current_month_recos](#vwgenerated)|recognitions this month - for statistics|
|[vwgen_previous_month_recos](#vwgenerated)|recognitions last month - for statistics|

|Public Methods||
|---|---|
|[__construct()](#construct)|Constructor|
|[read()](#read)|reads the entity from Datasources (req. username to be set)|
|[readAll()](#readall)|reads all targets from all DataSources|
|[create()](#create)|creates a new target|
|[update(string $subject = null)](#update)|overwrites set values of given subject with current values|
|[delete()](#delete)|don't show this marker anymore|
|[__set(string $name, $value)](#set)|magic method redirect access to setters|
|[__get(string $name)](#get)|magic method redirect access to getters|
|[setXPos(int $xPos = null)](#setxpos)|setter for X-coordinate|
|[setYPos(int $yPos = null)](#setypos)|setter for Y-coordinate|
|[setMap(string $map = null)](#setMap)|setter for map field|
|[setImage($image = null)](#setimage)|setter for marker image as GD-resource, JPG-string or dataURI|
|[setName(string $name = null)](#setname)|setter for name field|
|[setActive(bool $active = null)](#setactive)|(de-)activate marker recognition|
|[getOwner()](#getowner)|getter for owner string|
|[getContent()](#getcontent)|getter for content string|
|[getXPos()](#getxpos)|getter for X-coordinate int|
|[getYPos()](#getypos)|getter for Y-coordinate int|
|[getMap()](#getmap)|getter for map string|
|[getImage()](#getimage)|getter for image resource|
|[getImageAsRawJpg()](#getimageasrawjpg)|getter for image field as raw JPG string|
|[getImageAsBase64Jpg()](#getimageasbase64jpg)|getter for image field as base64 encoded JPG string|
|[getImageAsDataUrlJpg()](#getimageasdataurljpg)|return image url-encoded|
|[getHeight()](#getheight)|getter for marker height int|
|[getWidth()](#getwidth)|getter for marker width int|
|[getName()](#getname)|getter for name string|
|[isActive()](#isactive)|getter for activeflag boolean|

### vwGenerated

These Values are included in Reads, but not used yet

[<div align="right">go on to: Map](https://github.com/derElias/udvide-Server/wiki/Class-Map)