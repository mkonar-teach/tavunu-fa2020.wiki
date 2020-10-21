The tavunu hierarchy
--------------------
In Part 1, we learned that tavunu society is hierarchic and non-gendered. In addition, this week we are learning that there are complex rules regarding who can be considered a parent to a tavunu. The details of those rules don't concern us at the moment, but the relationship between the social classes and birth do.

The social class to which a tavunu belongs is set at birth and cannot change over the life of the tavunu. The class they are born into is based on the amount of pava they are given at birth. This pava can be given to the newborn by their parent(s) or be pava that was solicited by or given to their parents for the newborn.

The primary strata in tavunu society are described below along with some relevant details.

* A tavunu born with up to 20 pava is considered **avo**.
* A tavunu born with 21 to 80 pava is considered **beele**.
* A tavunu born with 81 or more pava is considered **crode**.

In addition, if a crode is born in an even numbered year, they are considered an _exalted_ crode and get some extra opportunities.

Finally, a community store of pava ensures every tavunu is born with a minimum of 10 pava. If the parent(s) are not able to provide 10 or more pava to the newborn, the balance is given to the newborn from the community store.

Develop some code
-----------------
Create a branch called `part2` in your Git repository.

Inside this branch, create a class hierarchy for tavuni starting with `Tavunu` from Part 1. The classes `Avo`, `Beele`, and `Crode` derive directly from Tanunu. In addition, create a class `CrodeExalted` for crodes born in an even year.

You may need to change access specifiers in the `Tavunu` definition from private to protected to make this work. Also make `Tavunu` an abstract class. (Note that after making it abstract, you will no longer be able to test it.)

Modify the `toString` methods for all the derived classes so they state which class the tavunu belongs to and how much pava they have:

    Trast born in 1985 is an Avo with 20 pava.
    Dghaga born in 2011 is a Beele with 42 pava.
    Tala born in 2001 is a Crode with 10101 pava.
    Dease born in 1990 is an Exalted Crode with 121 pava.

You will need to override the parameterized constructor for all the new classes. In these overridden constructors, if the amount of pava doesn't meet the standards for that class, the constructor should throw `IllegalArgumentException`, with the message:

    invalid pava amount

In addition the `Crode` and `CrodeExalted` constructors and `setBirthYear` methods should throw `IllegalArgumentException` if the years are not right, with the message:

    invalid year

In other words, if you tried any of of these:

```java
new Crode("Trast", 1987, 42);           // "invalid pava amount"
new CrodeExalted("Trast", 1987, 100);   // "invalid year"

myCrode.setBirthYear(1988);             // "invalid year"
myExaltedCrode.setBirthYear(1987);      // "invalid year"
```

an `IllegalArgumentException` would be thrown.

The derived classes should _not_ have no-argument constructors.

Unit tests
----------
The following are all JUnit 4 testing files.

* [[Part 2 TavunuTest.java]] (This file has been modified compared to Part 1. See below.)
* [[Part 2 AvoTest.java]]
* [[Part 2 BeeleTest.java]]
* [[Part 2 CrodeTest.java]]
* [[Part 2 CrodeExaltedTest.java]]

Tips
----
* Develop classes one at a time, adding each class' unit test as you move along.
* The `CrodeExalted` class shows you the kind of constructor hell you can get into with Java. Try to write the constructor in a way that you think makes sense, and then watch it not work. Here's my suggestion:
    
    ```java
    public CrodeExalted(String name, int birthYear, int pava) {
        // pass 1 as birthYear to Crode ctor so name and pava are configured
        super(name, 1, pava);

        // then check birthYear parameter to see if we have a valid CrodeExalted
        ...
    }
    ```
    This is kinda kludgey, but it works. There are other ways to solve this, but I think this is the least inelegant.
* Save making `Tavunu` abstract for last. Once you make it abstract, the unit test `TavunuTest.java` file from Part 1 won't work. You can either delete it or you can use the version [[here|Part 2 JUnit 4 tests]]. It derives a concrete class from the abstract `Tavuni` and then tests that.

Submission
----------

When you are finished:

* Push your `part2` branch to your GitHub repository.
* Write some text for the D2L Brightspace assignment so I know you have completed this part of the project. Be sure to tell me what your GitHub user name is in that message.
