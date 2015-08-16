#Step 2: Creating a Guest View.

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
    - Error data is then reset.
    - Success messages are indicated by the "Saving...." message.
    - For debugging purposes, the data that will be sent to the server is shown in the console.
    - Then the main function of subscribe is included. It is a HTTP request sent to the server. It is a **POST** request because it will modify the server data if it is successful.
        - The POST URL is **/guest/subscribeuser**. It is important to note this URL since we will need to write the servlet listening to it server-side.
        - The form data is included in the request.
        - The first function, **success**, uses the data and status returned from the servers as parameters. If data is returned, then the subscription was successful. If not, then an error is expected.
        - The second function, **error**, is called if an error appears. It displays the error to the user. If the error is identified as a bad request from the user, then a detailed error message is shown to be received from the server.
        - You can see that the command to change the current window address is commented out. After we will test the server side of the application, we can move on and start to create the user portal.

####2.3.1.5 Testing your front-end
Before we start to work on the backend, we need should test the front-end. We don't expect it to run fully, but its a great time to test the error situations.
- Test your application as localhost
    - During testing, try to provide invalid values for **email** and **password** and check that the correct error messages are shown and that the **SUBMIT** button is not active.
    - If you try to submit data to the server, an error should be returned, since the servlet has not been written yet.
- Deploy your application to GAE
- Test the deployed application
    - Try the tests for various devices and sizes.
    - Check and make sure that the errors are clearly shown.

Test!your!application!as!local!host!
2. Upload!your!application!
3. Test!your!deployed!application!
4. In!the!testing!try!to!provide!invalid!values!for!email!and!password!and!check!that!
the!correct!error!messages!are!shown!and!that!the!SUBMIT!button!is!not!active.!!
5. Also,!try!to!submit!the!data!to!the!server.!As!the!servlet!is!not!written!an!error!will!
be!returned.!!
6. Try!the!tests!for!various!devices,!small!size,!medium!size!and!large!size.!
7. Check!to!see!that!the!error!is!clearly!shown,!like!below:!