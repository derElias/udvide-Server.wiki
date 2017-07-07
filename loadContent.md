[go back to: CRUD](https://github.com/derElias/udvide-Server/wiki/CRUD)

# Summary 
this javascript file contains all methods used for loading contend into the webpage or printing objects in the form of lists

# Methods

### loadLogin()  
includes the ressource login.html into the content currently display browsertab  
### loadHeader()  
includes the ressource headerContent.html into the header of the currently displayed browsertab  
### emptyHeader()  
removes HTML-headerfile from currently display browsertab  
### loadFooter()  
includes the ressource footer.html into the header of the currently displayed browsertab  
### loadUserAndTargetTable()  
replaces content with entyTable HTML-File for an authorized user  
### printUserTable()  
displays all users in the designated element  
### printUser()  
prints information about the logged in user  
### printMapTable()  
displays all maps in the designated element  
### printMapOptions()  
lists all maps in the designated select element  
### printLoginFail()  
displays a meaningful Error Message  
### loadTargetUpdateWindow()  
replaces content with targetUpdateWindow.html  
### loadUserUpdateField()  
includes the resource createUser.html into browsertab  
### closeUserUpdateField()  
removes the resource createUser.html from browsertab  
### editorcheck()  
displays advanced option for administrators in the user creation field  
### loadMapUpdateWindow()  
replaces content with createMap.html  
### closeUpdateWindow()  
loads recent content  
### loadMapTable()  
replaces content with mapTableTempl.html  
### loadMapSelect()  
replaces contend with selectMap.html and calls printMapOptions()  
### testSuccessful()  
displays debugging message in the developer console  
### switchView()  
changes view by calling corresponding load method  

[<div align="right">go on to storage](https://github.com/derElias/udvide-Server/wiki/storage)