Here is what to do for Part 1 of this project.

### Create a repository
[Fork](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/fork-a-repo) (not clone!) this Github repository into your own account. Then clone your forked version onto your local machine.

After that, create a Java project in your IDE using the `src` folder where you cloned the repository as the project's source folder.

### Develop some code
Complete the definition of the Tavunu class so it represents tavuni (that's plural for tavunu) according to the specifications below and the JUnit4 test file [[here|Initial JUnit 4 tests for Tavuni class]].

A Tavunu instance should have a name of the tuvunu, the amount of pava the tavunu holds, and their year of birth.

A Tavunu instance should also have the following methods:
* `setName(name)`: gives the tavunu a new name. All tavunu names begin with the letters 'T' or 'D'. If the desired new name does not meet this criterion, the method does not change the name and returns `false`. Otherwise it changes the tavunu's name and returns `true`.
* `getName()`: returns the tavunu's name.
* `spendPava(amount)`: decreases the amount of pava held by the tavunu. If the amount is zero or less the method does not change the pava and returns false. Otherwise it subtracts the amount from the tavunu's pava and returns true.
* `receivePava(amount)`: increases the amount of pava held by the tavunu. If the amount is zero or less it does not change the pava and it returns false. Otherwise it adds the amount to the tavunu's pava and returns true.
* `getPava()`: returns the amount of pava held by this tavunu.
* Accessor and mutator for the year of their birth. Negative values are OK --- they correspond to BCE dates.
* An appropriate `toString()` method.
* No-argument (default) and parameterized constructors.

Also, create a command-line application that lets the user add _up to_ ten tavuni to a tribe. (In other words, let the user create a tribe of zero to ten tavuni.) Something along the lines of:

    Let's create your tribe.
    Do you want to add a tavunu to your tribe? [y/n]: y

As each tavunu is added, the program should ask for all the details needed to create a tavunu. If the user enters invalid data, the program should not continue until valid data are entered. Something like:

    What is this tavunu's name? Malvae
    That's not a valid name. It must start with T or D.
    What is this tavunu's name? dalvae
    That's not a valid name. It must start with T or D.
    What is this tavunu's name? Dalvae
    How many pava does Dalvae hold? 42
    ... etc. ...
    Add another tavunu to your tribe? [y/n]: y

As you are developing the code, commit your changes at least **two times**. 

Submission
----------
When you are finished:
* Push your local changes to GitHub.
* Add [me](https://github.com/mkonar-teach) as a collaborator.
* Send me some text on the D2L Brightspace assignment so I know you have completed this part of the project.

Grading
-------
For this part of the project, it is equally important that you:
* Set up Git and GitHub correctly (as directed here).
* Add all the needed code to complete the class definition.
