[go back to: Serverstructure](https://github.com/derElias/udvide-Server/wiki/Serverstructure)

The Udvide-Webinterface represents the highest level in the applied three tier architecture. It is located in the Application layer and gives Users the opportunity to communicate with the Content Management System in a comfortable way. <br />

Through the webinterface a building administrator is able to create and manage accounts for those user who are responsible for marked objects. This includes user authorization as well as object creation, changing and deleting.

The Webinterface is implemented in HTML combined with JavaScript.

# Use Cases
## create target
1. when the plus symbol over the list of targets is clicked the function [createTarget()](https://github.com/derElias/udvide-Server/wiki/CRUD#createtarget) is called    
2. after the targetUpdateWindow has loadet, the user fills in the input fields "name" and "content" clicks the checkbox "active", clicks ether on the select button below the field for markers, which calls [markerPreviewFile()](https://github.com/derElias/udvide-Server/wiki/frontend#markerpreviewfile) or he clicks the generate button, which calls [markerGeneration](markerGeneration()|generates a marker and displays it to the webpage)  
3. when he clicks the map area below the marker area, the function [loadMapSelect()](https://github.com/derElias/udvide-Server/wiki/loadContent#loadmapselect) is called and a new window opens, where the user can select a map by clicking the select field. This calls [triggerMapPreview()](https://github.com/derElias/udvide-Server/wiki/frontend#triggermappreview) and the selected map is shown in the designated area.  
4. When the user now clicks the save button, the function [setTempTargetMap()](https://github.com/derElias/udvide-Server/wiki/storage#settemptargetmap) is called and the user returns to the target update window, where the inputs, which he has already set before are filled in.  
5. After the user clicks the save button in the target update window, the method [sendTargetCrud()](https://github.com/derElias/udvide-Server/wiki/CRUD#sendtargetcrud) is called and he returns to the Main View 

## create user
1. when the plus symbol over the list of users is clicked the function [createUser()](https://github.com/derElias/udvide-Server/wiki/CRUD#createuser) is called
2. the user then selects the role with the dropdown menu which calls the function [editorcheck()](https://github.com/derElias/udvide-Server/wiki/loadContent#editorcheck)  
3. the user and fills in the input fields an clicks the save button which calls the function [sendUserCrud()](https://github.com/derElias/udvide-Server/wiki/CRUD#sendusercrud)

## create map
1. when the plus symbol over the list of maps is clicked the function [createMap()](https://github.com/derElias/udvide-Server/wiki/CRUD#createmap) is called and a Window for userinput is opened.
2. the fills in a name and selects a image as a map from his device by clicking the select button. This calls the function [mapPreviewFile()](https://github.com/derElias/udvide-Server/wiki/frontend#mappreviewfile)  
please note the [sizelimit 2MB](https://github.com/derElias/udvide-Server/wiki/Known-Bugs#limited-image-size) for the imagefile
3. when the user clicks the save button, the function [sendMapCRUD()](https://github.com/derElias/udvide-Server/wiki/CRUD#sendmapcrud) is called and he returns to the Map View

## assigning a target to a editor  
1. click the editor you want to assign a target to. The already assigned targets should be highlighted now.  
2. click on the target you want to assign to the editor. The target will be assigned as indicated by being also highlighted.  
3. click on another user or the same user. The highlighting will disappear  
every click on a target or a user calls [clickedEntry(i, subject, entrytype)](https://github.com/derElias/udvide-Server/wiki/CRUD#clickedentry)

[<div align="right">go on to: frontend](https://github.com/derElias/udvide-Server/wiki/frontend)