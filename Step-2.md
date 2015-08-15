#Step 2: Creating a Guest View.

##2.1: Configuring the Project Template

###2.1.1: The guest.html file
- In the war folder, create a new folder named **guest** (This folder will group all files for a guest.
- Create a file named **guest.html** in the guest folder
- In the html file, define the type of file, html, and language, en.
- Add an empty head, and a body with a hello world message.

Thus, the html should look similar to:

![guest.html contents](http://i.imgur.com/pVBn1le.png)

Executing the project should give the following guest page:

![display page](http://i.imgur.com/NIwXOd2.png)

###2.1.2: Add header information about your guest view
- Add meta information about the site to the head of the guest page:

![meta information](http://i.imgur.com/P7hjt0I.png)
- Add a title to the page after the meta information. For this tutorial, we will give it the title **UMS - User Management System - Guest View**
- Executing the project now shows the title as the tab name:

![tab name](http://i.imgur.com/i8RpZ9r.png)

###2.1.3: Add Bootstrap and AngularJS to your guest.html file
- Add the jQuery and Bootstrap libraries to the head:
![libraries](http://i.imgur.com/TxvNzhe.png)
    - Note that though we added both the development and production libraries, we opted to use the development libraries here. In production, you may even link to public repositories for the libraries.
- To test the Bootstrap library, change the Hello World message to a quote with some Bootstrap styling:

![bootstrap test](http://i.imgur.com/An3DKcd.png)
- To add AngularJS, we first modify the html tag by including the attribute **data-ng-app** (an AngularJS directive) to indicate that this file should be used as a template.

![html JS directive](http://i.imgur.com/tAeyyKG.png)

- Then in the head, after the Bootstrap library, add the AngularJS library.

![angularJS library](http://i.imgur.com/lJC5EMC.png)

- Add a small AngularJS test at the beginning of the body to check that it is running properly.

![angularJS test](http://i.imgur.com/MPP1Vnp.png)

- The Bootstrap **well** followed by the class **well-lg** creates the effect of an accent box with margins
    - The row class just groups everything together. It would be useful if there was multi-column content.
    - The lead class in the paragraph emphasizes the text as the leading content in the well
    - The {{}} indicates an AngularJS expression that needs to be evaluated and replaced in the file during execution.
- Thus, executing the project gives:

![AngularJS test](http://i.imgur.com/Y8VWvfy.png)

Note that if AngularJS was not running properly, the **3** would appear as **{{1+2}}**

##2.2: Single page navigation with a main menu
The goal of this part is to create a single page with various sections with the main menu always present on the screen and navigation control. No functionality or text will be entered, but it is a simple example of using Bootstrap to create a fast prototype of a site

First create a guest.css file, which will store our layout and other style changes
- Create a new CSS file named **guest.css** in the war/js folder.
- In this file, add to the **body** tag to have **relative position**.
    - This is required by the Bootstrap **scroll spy** feature, which will be explained later.   
- Create a new class called **menu-link** that applies a 70px padding to the top of the element
    - This is necessary because we will use a overlapping menu at the top of the page, and when an element is selected from the menu, it must be shown under the menu. The menu is around 50px, and we added 20px to allow some spacing.

At this point, the guest.css looks like this:

![guest.css screenshot](http://i.imgur.com/1iQsc6O.png)

- Now, in **guest.html** we must be sure to link to this new file. The links to our defined css and js files must be after the libraries are loaded, at the end of the head tag:

![stylesheet addition to guest.html](http://i.imgur.com/BA255yu.png)

- Add the attributes of the scroll spy to the **guest.html** main body:
![body tag with scroll spy attributes](http://i.imgur.com/0q1uUDI.png)
    - The attribute **data-spy** will enable the Bootstrap spy mechanism on the body, with the strategy for “scroll”.
    - The attribute **data-target** will indicate which is the navigation element that will be updated based on the relative position in the body. 
    - A scroll spy mechanism is automatic selecting the menu item in the menu as one will scroll the element to which it is attached (in our case the body).

- Now we can add a navigation container for the menu:
![navigation container](http://i.imgur.com/HvNWfuk.png)
    - Make sure to remove all the old contents of the body except for the citation.
    - The nav element is a Bootstrap element indicating a navigation section.
    - The navbar and navbar-default class is the default for a navigation bar like a horizontal menu.
    - The navbar-fixed-top is indicating that the menu will remain all the time at the top of the screen. When you scroll the text will scroll under the menu but the menu will stay on top.
    - The navbar-inverse is changing the colors of the menu in inverse colors compared with the page. This way the menu will contrast.
    - The id name of the menu, guest-main-menu must be the same with the name indicated in the spy scroll target attribute.
    - We will format the menu in a container (leaving on larger devices a border around the text)
- The menu will have 4 parts:
    - At the left the brand name (application name)
    - Then the navigation for content
    - At the right the navigation for user login and subscribe
    - The navigation toggle button

###2.2.1: The navigation toggle button
- The navigation toggle button is used for devices with a small screen. When the screen is small the menu will be hide and the toggle button shown. Clicking on the button the menu will appear or disappear. If the screen is large the toggle button is not shown:
![navigation toggle](http://i.imgur.com/lCllNAK.png)
    - The navigation toggle button and the brand are part of the navigation bar header, shown by the **navbar-header** class. 
    - The button is displayed as a toggle button for the navigation bar, collapsing the content, by the classes **navbar-toggle collapsed**
    - The type of toggle is marked by the attribute **data-toggle**, in our case, **collapse**
    - The part of the menu that is collapsed or expanded when the button is pressed is marked by the **data-target** attribute, in our case is the id: **guest-main-menu-collapsable**.  
    - The next element is for screen readers to describe the button,  being marked with the class **sr-only**

###2.2.2: The brand icon and name
- Also part of the menu header are the brand (application) icon and name:
![brand icon](http://i.imgur.com/sTLsC75.png)
    - It is always good to have a brand image (icon). You can do one fast and then replace with another one. In our case we used a blue smiley face.  
    - We place the image in the folder **war/img** and named it **UMNlogo.png:**
    - The image may be clicked and the effect is to go to the beginning of the document. Both the image and the name are marked as a brand with the class **navbar-brand**.
    - The text name of the brand is linked with the home element in the body, we will see that it is at the top of the body after the menu.
    - This is what the brand part of the header looks like:

![brand part of header](http://i.imgur.com/aNmjrml.png)

###2.2.3: The collapsible menu parts
- The remaining two parts of the menu are grouped in the collapsible part of the menu.
![Collapsible menu](http://i.imgur.com/MRzI6op.png)
    - The design of the collapsible part is indicated by the classes: #collapse navbar-collapse#
    - The id of the element must match the target id of the toggle button above: #guest-main-menu-collapsible#
    - The menu groups and their items are indicated by ul, li elements.  For this design all references must be inside the page.
    - To align menu items toward the right you must include the class: #navbar-right# for those items, as it is the case for login and subscribe above.

###2.2.4: Sample content for testing
This concludes the creation of the menu, so lets test it with some sample data
- Add sample content as follows:
![sample menu content](http://i.imgur.com/kccLcMe.png)
    - Each link from the menu is marked with the class **menu-link** that we created in the CSS file. This is adding some top padding so when selected the element will not be covered by the title.
    - The first element is a large well, indicated by class: **well well-lg**.
    - This generates a nice background to this element:
![home background](http://i.imgur.com/A5jjSNJ.png)
    - No other functionality is added at this point
    - At the end of the document we kept the citation and added a copyright notice.

Thus now we have a working navigation bar. You can test the following features:
- Clicking on the main menu items should navigate to the different parts of the page.
- Scrolling on the page will highlight the current item on the menu bar
- Using a small browser should result in the navigation items compressing into a 3 bar icon:
![3 bar example](http://i.imgur.com/XdQqt5S.png)

##2.3: Subscription with Application Account

###2.3.1: Frontend Development
The next objective in our application is to create a subscription form for an application account.

####2.3.1.1: Secure communication and welcome file
When working with user information we must be sure that the information is protected on the way from the client to server and back. To do so, we must work with a secure communication protocol. To enable a secure communication with our application we will need to set the security constraints for our server.
- Open the file **web.xml** in the folder **web/WEB-INF**. At the end of the file, add the security constraint (you may have to select the source option in the bottom left corner):
![security constraint](http://i.imgur.com/KVZF1JU.png)
    - The pattern is indicating the entire application path. If you want only part of your application to be confidential you can group the secure part under a given folder and keep part of the application public. 
    - The transport for the entire application must be **CONFIDENTIAL**
- We should also change the default welcome page to **guest.html**. This is accomplished by editing the **welcome-file** property in the **web.xml** file:
![welcome-file property](http://i.imgur.com/NUM9LUR.png)
- In the local web server, the communication will not be encrypted. You will access the page as an HTTP page: [http://localhost:8888/guest/guest.html](http://localhost:8888/guest/guest.html)
- Deploy the application on GAE.
    - You will have to create a project at [https://console.developers.google.com/](https://console.developers.google.com/). For this tutorial, we selected a project ID of **user-management-tutorial**. You will have to select a different ID for your personal projects.
    - In the **appengine-web.xml**, modify the **application** attribute to contain your project ID from the google project console:
![Google Project ID](http://i.imgur.com/0QaIxhj.png)
![application attribute](http://i.imgur.com/0D4XQ2D.png)
- In any web browser, whether it be on your phone or your computer, you should now be able to view the site at its link: https://1-dot-{PROJECT ID HERE}.appspot.com
![deployed application](http://i.imgur.com/TlAJJZS.png)

####2.3.1.2: Angular Application (module) and controller
First we need to add an AngularJS application (main module) and a controller for the operations related to the subscription
- Create a new javascript file **guest-app.js** in the war/guest folder
    - Be sure to link to this javascript file:
- Create the module **guestApp**
![guestApp module](http://i.imgur.com/ihQoOwY.png)
    - The **DEBUG** global variable is used to determine if log messages are shown. This is a useful technique to allow fast deployment. When the code is deployed or runs correctly, the DEBUG is made false
    - The created module **guestApp** is stored in a global variable as many other AngularJS elements will be created in it.
- Create the controller **SubscribeController** to manage the subscriptions:
![SubscribeController](http://i.imgur.com/oolXAMf.png)
    - The **$http** service is allowing the controller to exchange information with the server using http communication
    - The **$scope** service is allowing the ht,l template to be transformed in the user view. In it we will access the current instantiation of the template. Through it we can access the values entered by the user.
    - The **$window** service will allow us to access the main browsing window and for instance to change the current page viewed.

####2.3.1.3: The subscription form in AngularJS
Next we will describe how the template will use the newly created application module and controller.
- To indicate that AngularJS module will control the entire file, the html element in **guest.html** will be annotated with the attribute **data-ng-app**:
![annotated html element](http://i.imgur.com/z4j1y1a.png)
- We will change the design for the subscription menu link, by creating a section title that will be followed by the subscription form. The subscription form was created with a small well:
![subscription menu link](http://i.imgur.com/xA21jhf.png)
    - The menu link class is outside the well in order for the padding space to be white above the title.
- At this point, the menu link title should look like this:
![subscription view](http://i.imgur.com/zljNfC3.png)
- After the title, inside the subscribe menu link we will include he form that will display the interaction for subscription:
![subscription form div](http://i.imgur.com/uyecvSW.png)
    - The name of the form, **subscribeForm**, will identify the form in the template and must be distinct. I added the type of element as a suffix to be sure I will select the form name when needed. I added the name of the part as a prefix subscribe, to identify the menu-link in which we are. These prefix/suffix conventions will be used for other names as well.
    - Attribute **novalidate** will disable the form validation methods.
    - Attribute **role** is indicating the role of the element (in our case the default role as a form).
    - AngularJS attribute: **data-ng-controller** is specifying the controller for this form. In our case is **SubscribeController**. Also it is introducing an alias for the controller that will be used in the form: **subscribeCtrl**. The alias is handy because the name of the controller might be verbose.
    - AngularJS attribute: **data-ng-submit** is indicating the function of the controller that will be called when the form is submitted. This must be an existing function in the controller definition. We will describe this function below in the next section.
- Next we will create the design for the email input. Initially the input field will look like this:
    - If an error is made, it will prompt the user in 2 different ways:
    - If it is valid:
    - If it is autocompleted or filled in some other way:
- To implement this functionality:
    - Along with this, add these classes to the **guest.css** file
    - All the email-related elements are grouped together in an **form-group**. This will cause the elements to be shown together when they are displayed
    - First we will have a label line on which we will show both the label name but also hints, warnings and errors. This is a compact way to offer dynamic feedback to the user. Be sure you keep the messages short, otherwise they will scroll on small screens.
    - The label has an attribute **for** that must specify which input element the label is associated with. Be sure to use the same name: **subscribeUserEmailInput**.
    - On the same line with the label, we have a hint. The **hint-text** class was created in the css file to show the text in gray.
         - The hint text here is "(required)" in italics.
    - The AngularJS magic is in the **data-ng-show** attribute that will specify whether the hint is shown or not. In our case, it is shown:
        - If the user has not started to enter a email address in the input field of the form. This is handled by the line **!subscribeForm.subscribeUserEmailInput.$dirty**. The **$dirty** attribute of an input field is true as soon as the user started to type in the field.
        - If the entry in the field is invalid based on the validation tests for that input field. This is indicated by the attribute **$invalid**.
        - Note that these two checks are automatically called by the AngularJS framework as the user types in the input field. Then, the **ng-show** expression is dynamically recomputed. If the value of the expression is true, the text is shown. If it's false, then the text is hidden.
    - Also, on the label line, an error message is displayed if one is dynamically detected. The error is shown in red, as defined in the **error-text** css class.
    - The condition to show an error is for the user to start typing in the input field (i.e. is dirty) and the field is invalid. Moreover, if the error is caused by an improper email format (**$error.email**) the message "This is not an email address" is shown. If the email is empty, the message "Email is required" is shown. You can see how easy is to create a pretty sophisticated error system, just using default fields.
    - Finally, the input field itself.
        - It has the type **email**.
        - It has the class **form-control**.
        - The name of the input field is used in several places, so you must be sure it is named without ambiguity. Thus, we gave it the name: **subscribeUserEmailInput**.
        - The attribute **placeholder** represents the text that will be shown before the user starts typing.
        - The attribute **data-ng-model** links the user view and the model. The value represents the name of the variable in the model that will store the value of the input field. The variable and the input field are synchronized; modifying one modifies the other.
        - The attribute **required** reflects that the value for this input is required.
    - In order to create the coloring effects on the input field, we created 2 CSS styles in the **guest.css**.
- Similar to the email form group, we create a form group for the password:
- Next is the submit button.
    - The class **btn-xs** means it is a small button.
    - The class **btn-success** represents a green button.
    - The attribute **data-ng-disabled** specifies when the button is disabled. It will disable:
        - If a subscribing command was sent to the server and it is waiting for a response.
        - If the form is invalid
    - The text of the button starts with an icon and continues with the name "Subscribe".
- Next there are 2 text fields that will display depending on the result of the subscription. One will show if an error appears, the other if the subscription was successful.
    - The class **alert-danger** shows a red box with the error message.
    - The class **alert-success** shows a green box with a success message.
    - The message is computed based on the controller variables: **errorMessage**, **errorDetails**, **successMessage**, and **successDetails**. They must be set in the controller. If the variables are null, nothing is shown.
- This concludes the template modifications. Now all that is left is the controller itself.

####2.3.1.4: Angular Application (module) and controller
Next we create the AngularJS controller, which controls the form we previously created.
- In **guest-app.js**, add the following code in the controller:
    - The name of the controller must be the same name used in **guest.html**. Be careful to make sure to remain consistent, since the system is case-sensitive as well.
    - The controller uses 3 services; all must be specified in the controller definition, as indicated. Be sure to include the list of services and the controller execution function arguments in the same order.
    - In practice, it is good to save the controller in a global variable. This comes in handy when referring to the controller in delayed functions. Also, it is useful to use this variable instead of **this** for accessing the attributes since it results in clearer code.
    - We initialize the messages (both **error** and **success**) to **null** and **subscribe** to **false** since the server subscribe process has not yet started.
    - I also added some debug messages to better understand what is happening. This is useful when debugging javascript in the web browser, as the browser console can display messages (indicating where the error may occur, if one is thrown).
    - The next two functions are initializing the controller success and error attributes with some provided values. Also, when such initialization occurs, it is clear that the system is not currently in the process of subscribing to the server.
- The next function is called when the form is submitted. Again, be careful to match the name of the function to the one used in the template (**guest.html**).
    - When the form is submitted, the **subscribing** flag is set to **true**.
    - The data from the form is extracted in the **data** variable. In the form, the model variable named **subscribedUser** has two attributes: **email** and **password**. **data** will have the same structure. This is the structure that we will send to the server using JSON.