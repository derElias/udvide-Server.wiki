[go back to: Map](https://github.com/derElias/udvide-Server/wiki/Class-Map)

# Summary

Class representing each administrative / editorial User of the System  
putting great effort to prevent permission leverage
## Fields
|Private static||
|---|---|
|[loggedInUser](#loggenInUser)|user|

Stores the Logged in User;  
All Actions will be done with his permissions


|Private||
|---|---|
|[deleted](#deleted)|flag - target will not show up if set|
|[passHash](#passHash)|the Password of the user|
|[isLoggedIn](#isLoggedIn)|is set if logged in - prevents permission leverage|
|[editors](#editors)|holds the targets associated as Editable|
|Protected||
|[username](#username)|the name of the user - identifier|
|[role](#role)|the role / permissionlevel of the user|
|[targetCreateLimit](#targetCreateLimit)|allow restricted users to create as many targets|

## function login()
logs in the user, restricting his access to his permissions via `$isLoggedIn` and enabling im to do actions as himself by setting him as `user::$loggedInUser`

## Other
Create, Read, Update, Delete is implemented analog to Udvide and Udvide_Entry

[<div align="right">go on to: Helper](https://github.com/derElias/udvide-Server/wiki/Class-Helper)