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
|---|
|[vw_id](#vw_id)|identification number which is used by vuforia webservice|
|[image](#image)|an image of the marker|
|[name](#name)|the title of the object|

|Private Fields|Vuforia Webservice|
|---|---|
|[active](#active)|defines is a correspondable request will be answered from vuforia|

|Public Methods||
|---|---|
|[__construct()](#construct)|Constructor|
|[read()](#read)|reads specified fields|
|[readAll()](#readall)|reads all fields of the target object|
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
