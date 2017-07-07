### limited image size:  
images with a size over 2MB may corrupt your database

### position indication on maps scales with size of image
the red dot is not visible in large images and to big in small ones

### loginfail for editor if no target is assigned
if the a editor trys to log in without any assigned targets, the login fails.  
thats becouse the value received from the backend, which should contain a array of targets, is a boolean value of false