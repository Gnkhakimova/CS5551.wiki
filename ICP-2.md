# ICP 2 - Weather Application  
[Source Code](https://github.com/Gnkhakimova/CS5551/tree/master/ICP/ICP2/Source%20Code)  
<br/>
### Objective  
Purpose of this ICP was to create a simple Web application which will show weather for next 5 hours for selected city. User need to enter State Code and City name and click "Show Weather" button.  
<br/>  
### Steps  
1. Following screen is presented to the user when Web application is launched. It has two fields: State code and City name and a button "Show Weather"  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP2/Documentation/1.JPG?raw=true)   
  
2. User needs to enter State code and City name and click Show Weather button. Application will display weather for selected location for next 5 hours - which will have temperature, condition and Icon.     
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP2/Documentation/2.JPG?raw=true)  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP2/Documentation/3.JPG?raw=true)  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP2/Documentation/4.JPG?raw=true)  
### Source code  
_HTML_ - defines page layout, input fields, button and calls "getWeather()" function on button click:  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP2/Documentation/5.JPG?raw=true)  
   
_JS_ - I used AngularJS for making API call to "Wuderground.com" to get hourly weather. Passing State code and City name from user input in API call. Tracing response and outputting needed data, such as: weather, condition and Icon for next 5 hours.   
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP2/Documentation/6.JPG?raw=true)  
    
_CSS_ - used for styling the page, setting background image, aligning text, creating custom button and etc.  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP2/Documentation/7.JPG?raw=true)   