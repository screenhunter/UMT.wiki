#Step 1: Create project and add in dependencies.
##1.1: Create a new *Web Application Project* in eclipse
- Name: UserManagement
- package: um
- Uncheck **Use Google Web Toolkit**
- Make sure **Generate project sample code** is checked

##1.2: Add JQuery to your project
- Download the latest version of JQuery from [here](http://jquery.com/download/)
- Create a folder **js** in the war folder of the project
- Copy both **jquery-{version}.js** and **jquery-{version}.min.js** to the js folder

##1.3: Add Bootstrap to your project
- Download the latest version of Bootstrap from [here](http://getbootstrap.com/getting-started/)
- Copy the css and fonts folders into the war folder
- Copy the contents of the Bootstrap js folder into the war js folder

##1.4: Add AngularJs to your project
- Download the latest version of AngularJs from [here](https://angularjs.org)
- Copy **angular.js** and **angular.min.js** to the js folder
- Copy **angular-route.js**, **angular-route.min.js**, **angular-sanitize.js**, and **angular-sanitize.min.js** to the js folder
 
 At the end of Step 1, your war directory should be fairly similar to:
 
![war folder contents](http://i.imgur.com/CmbdcoX.png)

View the project files at the end of this step here: [Project after Step 1 Completed](https://github.com/screenhunter/UMT/tree/eb0d06dae485cd2a1ea61ce920b335ea36aa821b)