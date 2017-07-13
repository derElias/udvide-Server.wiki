[go back to: Datamodel](https://github.com/derElias/udvide-Server/wiki/Datamodel)

### limited image size:  
images with a size over 2MB may corrupt your database

### position indication on maps scales with size of image
the red dot is not visible in large images and to big in small ones

### loginfail for editor if no target is assigned
if the a editor tries to log in without any assigned targets, the login fails.  
that happens because the value received from the backend, which should contain an array of targets, is a boolean value of false

[<div align="right">go on to:Installation-Guide](https://github.com/derElias/udvide-Server/wiki/Installation-Guide)
