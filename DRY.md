## DRY (Don’t Repeat Yourself)

The main goal of DRY is to reduce the number of code repetitions. This improves the quality of the code and makes it easier for everyone to add other functions or make changes to it later.

Many developers copy, paste and duplicate fragments of their own code, in general there is nothing wrong with this, but putting such copied code into production is unacceptable.

DRY reminds us that every repeatable behavior in code should be isolated (e.g., separated into a function) for reuse.  When you have exactly the same two pieces of code in your code base, that is not good, because it often leads to errors, not to mention the fact that it increases the size of the program.

### Why use it?
As soon as you start repeating yourself you create new abstractions. Following the DRY programming principle allows you to achieve high maintainability of the project, ease of making changes and high quality testing.

If the code is not duplicated, to change the logic, it is enough to make corrections in one place and it is easier to test one function instead of a set of dozens of the same type. 
Reusing functions derived from complex algorithms reduces development and testing time for new functions.

## Advantages:

- Easier maintenance
- Improves readability
- Promotes cohesion
- Facilitates scalability

## Disadvantages:

- Possible complexity
- Possible abstraction overhead
- Higher initial cost