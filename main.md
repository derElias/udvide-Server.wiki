[go back to: frontend](https://github.com/derElias/udvide-Server/wiki/frontend)

# Summary
a javascript file containing the methods which are executed when loading the Webpage and necessary for login

# Methods

### main
calls loadLogin() and loadFooter  
### sendLoginData()  
sets username and passHash in local storage and sends a Ajax request with login data and the callbackmehtod login()  
### login()  
interprets the response from the Ajax request and calls initialRead() when login was sucessfull  
### onEnterLogin(e)  
calls sendLoginData() when enter key is pressed  
### logout()  
calls loadLogin(), emptyHeader()and emptyStorage()

[<div align="right">go on to: CRUD](https://github.com/derElias/udvide-Server/wiki/CRUD)