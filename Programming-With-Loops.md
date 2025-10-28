One way to implement the principle of "Don't Repeat Yourself" (DRY) is to find places in your code where you repeat the same lines over and over again and to replace that repetition with a loop.

In programming, a "loop" is a type of statement that repeats a block of code. Java has several different kinds of code. While they all do the same thing—repeat code—they differ in how they decide whether to keep repeating or not.

## The For Loop
For loops work best when you have an exact number of times that your code should repeat. Here's an example:
```
for (int loopCount = 0; loopCount < 10; loopCount++) {
    // code that you put here will repeat
}
```

You'll notice that within the parentheses of the for loop are three separate statements, with semicolons separating them:
* The first statement creates a variable and sets its value. The standard way to use this variable is to keep a count of how many times the loop has repeated so far. Because this statement is both a variable declaration and initialization, it needs to start with a variable type (int) and then include a starting value.
* The second statement is a condition that decides if the loop should repeat another time. Whatever this expression is should return a boolean value.
  * A **true** value will cause the loop to repeat.
  * A **false** value will end the loop.