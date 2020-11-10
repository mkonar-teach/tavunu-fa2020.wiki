Build an app
------------
In this part of your project, you will develop an application to maintain a tribe of Tavunu. It will be a command-line application (i.e., it will use standard input and output for user interaction), and it will use the class hierarchy you completed in [[Part 2]].

When the application starts, there should be zero members in the tribe. The user should be presented with the following command options in a menu:

* **Add member**
    * Lets the user add a new member to the Tavunu tribe. Asks the user to provide all the needed information for creating a new tribe member and then adds it to the tribe.
* **Remove member**
    * Lets the user remove an existing member from the Tavunu tribe. The user must be able to easily and uniquely identify which member to remove.
* **Display tribe**
    * Displays all the members of the tribe along with a total count of tribe members and total pava held by the tribe.
* **Save tribe**
    * Saves the tribe currently in memory to a file location. Pick whatever file location and file format you want. The file location should *not* be chosen by the user.
* **Open tribe**
    * Initializes the tribe using the data saved by the Save command. If there are already tribe members in memory, it should ask the user whether they want to open the tribe and lose the tribe in memory or abort opening the tribe.
* **Quit**
    * Unconditionally exits the application. (Don't check whether the latest changes have been saved; just exit the application.)

A possible menu screen is show below.

```
[a] Add a member
[r] Remove a member
[d] Display the tribe
[s] Save the tribe
[o] Open the tribe
[q] Quit

What would you like to do? 
```

Development details
-------------------
Create a branch called `part3` in your Git repository and develop this part of the project in that branch.

You must use an `ArrayList` to store the members of the tribe. You may encapsulate the `ArrayList` in a class (named something like `Tribe`) or use it directly, whichever you prefer.

Submission
----------

When you are finished:

* Push your `part3` branch to your GitHub repository.
* Write some text for the D2L Brightspace assignment so I know you have completed this part of the project. Be sure to tell me what your GitHub user name is in that message.

Grading
-------
I will grade this part by running your program to see whether it behaves as expected and by looking at your code to make sure it is implemented as specified.
