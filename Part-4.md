Swinging Tavuni
---------------

In this part of your project, you will develop a Swing application for _creating_, _saving_, and _showing details_ about individual tavuni. You _cannot edit_ previously created tavuni with this application, but you can view their details.

### Description

TIP: Think through how you want your app to appear and behave before you start writing code. Design before implementation.

#### Menus
Your application will have a menu bar with the following menus and menu items:

* _File_
    * _Open_
    * _New_
    * _Save As..._
    * _Quit_
* _Help_
    * _About_

The menus and menu items should have appropriate mnemonics.

##### The _File_ menu

The behavior of the _File_ menu items is described below:

* _Open_
    * Opens a tavunu previously saved with this program and displays the tavunu's properties.
    * Note that once a tavunu is created with this application, it cannot be edited with this application.
* _New_
    * Creates a new tavunu that you can provide details about and later save using _Save As ..._.
* _Save as ..._
    * Saves a tavunu created with the _New_ menu item to its own file.
    * This option should be enabled only when it is valid. It is valid when what is on the screen is a _New_ tavunu. It is invalid when what is on the screen is a tavunu that was loaded using the _Open_ menu item.
    * It should save the tavunu using object serialization.
* _Quit_
    * Terminates the app.
    * Make sure that clicking the application's "close" icon terminates the app as well.

##### The _Help_ menu

The _About_ item should show a [Swing Dialog](https://docs.oracle.com/javase/tutorial/uiswing/components/dialog.html) with info about your program, including your name.

#### The main screen

Your main screen needs to show a tavunu's name, pava (either starting or whatever is stored in an existing tavunu file), their birth year, and their social rank (avo, beele, etc.). 

These details should be editable only as needed:

* When this screen shows the properties of a new tavunu (created using the _New_ menu item), the class text should not be editable. Instead it should be **computed** from the other input data, and the computed value should be shown.
* When the screen shows the properties of an existing tavunu (opened using the _Open_ menu item) **none** of the fields should be editable. Remember, this is just an app for creating tavuni, not managing them.

All data entered by the user on this screen must be checked in a way that prevents the program from creating invalid tavuni. It should do this in a user-friendly way (i.e., it should inform the user of the invalid data in a friendly way and make it easy to fix the data).

Finally, your application must be resizable and behave well when resized.

### Process

You may either create a branch of your existing Tavunu project or create a new project and a new Git repository. 

### Submission

When you are finished:

* Push your changes to your GitHub repository.
* If you have created a new repository for this project, **invite me as a collaborator**.
* Write some text for the D2L Brightspace assignment so I know you have completed this part of the project. In that message, be sure to tell me what your GitHub user name is, whether you have created a new repository or are using your existing one, and the name of the branch you want me to look at.

### Assessment

You will be graded both on functionality (around 80%) and usability/user friendliness (around 20%).

There are no unit tests for this part of the project. Unit testing of GUI apps is tricky. If you want to write unit tests for the non-GUI classes you write for this part of the project, go ahead. I'm leaving a lot of things up to you.
