[go back to: colors](https://github.com/derElias/udvide-Server/wiki/colors.js)

**Test:** wrong password login  <br />
**Steps:**     
1.) type in a valid username  
2.) type in a invalid password  
**Expected Result:**  "Login Fehlgeschlagen!!!" gets displayed   
**Observation:** "Login Fehlgeschlagen!!!" gets displayed   
  
**Test:** right password login for admin <br />
**Steps:**   
1.) type in a valid username for a administrator
2.) type in a valid password for a administrator  
**Expected Result:**  Main View gets displayed  
**Observation:** Main View gets displayed    
  
**Test:** right password login for editor  
**Steps:**    
1.) type in a valid username for a editor  
2.) type in a valid password for a editor  
**Expected Result:**    
Editor View gets displayed  
Only the logged in User gets displayed without update or delete Button  
the assigned targets get displayed without the delete Button  
**Observation:**   
Editor View gets displayed  
Only the logged in User gets displayed without update or delete Button  
the assigned targets still get displayed with a working delete Button  
[only works if targets are assigned](https://github.com/derElias/udvide-Server/wiki/Known-Bugs#loginfail-for-editor-if-no-target-is-assigned) 
  
**Test:** creating a new user**creating a new user  
**Steps:**   
1.) login as a admin  
2.) click on the plus symbol over the list of users  
3.) fill out the fields of the now shown updatefield  
4.) click the save button  
**Expected Result:**  
The updatefield closes and the new user is displayed at the top of the list of users.  
When logged out or when the page is reloaded and the user logged in again, the created user is still displayed at the top of the list.
**Observation**  
The updatefield closes and the new user is displayed at the top of the list of users.  
When logged out or when the page is reloaded and the user logged in again, the created user is still displayed at the top of the list.


**Test:** updating a user**updating a user  
**Steps:**     
1.) login as a admin  
2.) click on the update symbol of one of the users in the List  
3.) fill out the fields of the now shown updatefield  
4.) click the save button  
**Expected Result:**    
The updatefield closes and the new user is displayed at the top of the list of users  
the old user disappears from the list of users.  
When logged out or when the page is reloaded and the user logged in again, the created user is still displayed at the top of the list.  
**Observation**  
The updatefield closes and the new user is displayed at the top of the list of users.  
When logged out or when the page is reloaded and the user logged in again, the created user is still displayed at the top of the list.

**Test:** creating a new map  
**Steps:**      
1.) login as a admin   
2.) click on "Switch to Map-View"  
3.) click on the plus symbol over the list of maps  
4.) fill out the fields in the now shown updatewindow   
5.) click the save button  
**Expected Result:**   
The updatewindow closes and the new map is displayed at the top of the list of maps.  
When logged out or when the page is reloaded and the user logged in again, the created map is still displayed at the top of the list.  
**Observation**  
The updatewindow closes and the new map is displayed at the top of the list of maps.  
When logged out or when the page is reloaded and the user logged in again, the created map is still displayed at the top of the list.   
[Doesn´t work with images over 2MB](https://github.com/derElias/udvide-Server/wiki/Known-Bugs#limited-image-size)  

**Test:** updating a map  
**Steps:**   
1.) login as a admin  
2.) click on "Switch to Map-View"  
3.) click on one of the update symbols of one of the maps  
4.) fill out the fields in the now shown updatewindow  
5.) click the save button   
**Expected Result:**  
The updatewindow closes and the new map is displayed at the top of the list of maps.  
When logged out or when the page is reloaded and the user logged in again, the created map is still displayed at the top of the list.  
**Observation**  
The updatewindow closes and the new map is displayed at the top of the list of maps.  
When logged out or when the page is reloaded and the user logged in again, the created map is still displayed at the top of the list.   
[Doesn´t work with images over 2MB](https://github.com/derElias/udvide-Server/wiki/Known-Bugs#limited-image-size)  

**Test:** creating a new target as a admin  
**Steps:**   
1.) login as a admin  
2.) click on the plus symbol over the list of targets  
3.) click on der button with the markersymbol to generate a marker  
4.) click on the rectangle under the marker to select a map
5.) fill out the rest of the input fields
6.) click on the save button  
**Expected Result:**   
The updatewindow closes and the new target is displayed at the top of the list of targets.  
When logged out or when the page is reloaded and the user logged in again, the created target is still displayed at the top of the list.   
**Observation**  
The updatewindow closes and the new target is displayed at the top of the list of targets.  
When logged out or when the page is reloaded and the user logged in again, the created map is still displayed at the top of the list.   
[Doesn´t work with images over 2MB](https://github.com/derElias/udvide-Server/wiki/Known-Bugs#limited-image-size)
  
**Test:** updating a target as a admin   
**Steps:**   
1.) login as a admin   
2.) click on the update symbol of one of the targets in the list   
3.) click on der button with the markersymbol to generate a marker    
4.) click on the rectangle under the marker to select a map   
5.) fill out the rest of the input fields   
6.) click on the save button   
**Expected Result:**   
The updatewindow closes and the new target is displayed at the top of the list of targets.   
When logged out or when the page is reloaded and the user logged in again, the created target is still displayed at the   top of the list.  
**Observation**  
The updatewindow closes and the new target is displayed at the top of the list of targets.  
When logged out or when the page is reloaded and the user logged in again, the created map is still displayed at the top of the list.   
[Doesn´t work with images over 2MB](https://github.com/derElias/udvide-Server/wiki/Known-Bugs#limited-image-size)  
  
**Test:** creating a new target as a editor  
**Steps:**   
1.) login as a editor  
2.) click on the plus symbol over the list of targets  
3.) click on der button with the markersymbol to generate a marker  
4.) click on the recktangle under the marker to select a map
5.) fill out the rest of the input fields
6.) click on the save button  
**Expected Result:**   
The updatewindow closes and the new target is displayed at the top of the list of targets.  
When logged out or when the page is reloaded and the user logged in again, the created target is still displayed at the top of the list.  
  
**Test:** updating a target as a editor  
**Steps:**   
1.) login as a editor  
2.) click on the update symbol of one of the targets in the list   
3.) click on der button with the markersymbol to generate a marker    
4.) click on the rectangle under the marker to select a map   
5.) fill out the rest of the input fields   
6.) click on the save button   
**Expected Result:**   
The updatewindow closes and the new target is displayed at the top of the list of targets.   
When logged out or when the page is reloaded and the user logged in again, the created target is still displayed at the   top of the list.  
  
**Test:** canging/selecting a Map  
**Steps:**   
1.) login  
2.) click on the update symbol of one of the targets in the list      
3.) click on the rectangle under the marker to select a map   
4.) click on the dropdown menu an select a map  
5.) ckick on the map to set a position for the marker  
6.) click on the save button    
**Expected Result:**     
The select window closes and the map is shown in the updatewindow of the target.  With the position of the marker indicatet by a red dot
**Observation**
The select window closes and the map is shown in the updatewindow of the target.  But the red dot which indicates the position [scales with the size of the image](https://github.com/derElias/udvide-Server/wiki/Known-Bugs#position-indication-on-maps-scales-with-size-of-image)
  
**Test:** assigning targets to Editors  
**Steps:**   
1.) login  
2.) click the Editor you want to assign a target  
3.) click on the target you want to assign to him or unassign form him  
4.) ckick on another user or the same user  
5.) login as the editor  
**Expected Result:**     
The Editor is now assigned to the target and able to see it in the editor view  
**Observation**  
The Editor is now assigned to the target and able to see it in the editor view  

[<div align="right">go on to: Class-access_vfc](https://github.com/derElias/udvide-Server/wiki/Class-access_vfc)