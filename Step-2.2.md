#Step 2: Creating a Guest View.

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