# ICP 3   
## Objectives  
Used two controllers for the following ICP.  
### Task 1
The purpose of this task is to create a web application which will get meal name which will be entered by user and output how many calories are there and serving weight by making API call to `Nutritionix`.  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP3/Documentation/1.JPG?raw=true)  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP3/Documentation/2.JPG?raw=true)      
### Task 2  
In following task we need to perform text to speech using `Watson API` which converts text to Audio. User can enter text which needs to be spoke out entered text or read output from task 1.    
 ![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP3/Documentation/3.JPG?raw=true)
## Steps  
I have a web page with two animations: one for each task.  
* First animation has input field and search button. User input food name and clicks to search button, application will perform API call to get calories and serving weight, which will be outputted as a text and also will be read by Watson speech to text API.    
* Second animation also has input field and speak out button, user can input text which he wants to hear and application will read it using Watson text to speech API.   
## Source Code  
_HTML_  
Used simple bootsrap theme from colorlib.com and modified UI to fit application requirements. Animation change every second and also can be controller by slider which is provided on right hand side - two dots. First animation read input text from the user and on button click calls `getCalories()` function using `ng-click`. 
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP3/Documentation/7.JPG?raw=true)  
Second animation also has input field and a button which get input text and performs text to speech by calling Watson API. On button click `speakOut()`   function is called using `ng-click`.   
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP3/Documentation/8.JPG?raw=true)
_JS_  
Using AngularJS create one app called `food` and two controllers: `foodctrl `and `watsonctrl`. Watson controller is a parent of food controller which will help us to call a function `speakOut` from parent controller to perform text to speech on returned result from NutritionIX API.  
_Parent, child controllers_   
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP3/Documentation/6.JPG?raw=true)  
_First controller_     
Following controller called NutritionIX API to get calories and serving weight of food. Performing GET request using AngularJS and passing food name. Then parsing response and outputting required result: calories and serving weight of meal. Also calling `speckOut `function from second controller to read result.  
![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP3/Documentation/4.JPG?raw=true)  
_Second Controller_        
This controller calls Watson API to perform text to speech which gets input text and speaks it out. Passing out: username, password and text which needs to be read.     
 ![](https://github.com/Gnkhakimova/CS5551/blob/master/ICP/ICP3/Documentation/5.JPG?raw=true)  
## Video  
Presented ICP in class. 