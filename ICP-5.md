# ICP 5  
## Current location   
[Source Code](https://github.com/Gnkhakimova/CS5551/tree/master/ICP/ICP5/CS5551-Tutorial-V/CS5551_Tutorial-V/CameraMapsApplication)  
[Video ](https://youtu.be/f7a-FKVEPiI)   
### Objectives  
The purpose of this project was to display current location using Google Play Services - Google maps. Current location of the device needs to be displayed on the map using marker. `GPS_provider `was user in order to get longitude and latitude of location.  Need to set permissions to use Internet, Location etc.   
### Steps   
On the main page user can click on "Display location" button which takes the user to google maps and shows current location of the device with marker. When marker is clicked "I am here" sign is shown above marker.   
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP5/Documentation/IMG_9880.PNG?raw=true)  
Google maps with current location of the user  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP5/Documentation/IMG_9881.PNG?raw=true)  
For marker I user icon, if icon is clicked sign is displayed above it  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP5/Documentation/IMG_9882.PNG?raw=true)  
### Source Code    
Need to create Google API key to use Google maps. Which is stored in manifest. In order for application to work we need to set permissions to use camera, internet and location.    
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP5/Documentation/1.JPG?raw=true)  
Declaring variables for application   
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP5/Documentation/2.JPG?raw=true)  
`OnCreate `function sets up Location manager which will help us to get our current location.      
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP5/Documentation/3.JPG?raw=true)  
Calling GPS_provider in order to get longitude and latitude of current location using `getLastKnowLocation `  which return long and lat of the device.   
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP5/Documentation/4.JPG?raw=true)  
Adding marker on the map with current location by passing longitude and latitude from previous call and displaying popUp on marker click which the sign "I am here".   
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP5/Documentation/5.JPG?raw=true)  
 
  