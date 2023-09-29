# Single-Line Comments
`Single-line comments` are generally used to comment a part of the line or full line of code. Single-line comments in JavaScript start with `//`, whereas in Python single-line comments start with `#`. The interpreter will ignore everything to the right of this control sequence until the end of the line.

Here, we are using a single-line comment to describe what the next line of code is doing.

If a single-line comment appears at the end of a line of code, it's called an `inline comment`. These are generally used to add quick annotations.

### Javascript Single-Line:
```Javascript
// Print "Hello World" in the console
console.log("Hello World");
```
```Javascript
let c = a + b; // Assign sum of a, b to c
```
### Python Single-Line:
```Python
c = a + b #Assign sum of a, b to c
```
```Python
#This is a comment
print("Hello, World!")
```

# Block-Level Comments
If we'd like to add a note that is spread across multiple lines, we can opt for `multi-line comments` or `block-level comments`. Block comments can be accomplished a variety of ways. In Javascript block comments can use `//` on every line you want to use in your comment, or you can add `/*` before your comment and `*/` after your comment. In Python it is similar in that you can add `#` before each line, or you can add `"""` to the beginning and end of the full comment.

Here, a multi-line comment is used to describe tic-tac-toe. Generally, multi-line comments are used to introduce and explain a section of code, where a single line/sentence isn't enough.

### Javascript Block:
```Javascript
/* The following program contains source code for a game called Tic-tac-toe.
It is a paper-and-pencil game for two players, X and O, who take turns marking the spaces in a 3×3 grid. 
The player who succeeds in placing three of their marks in a horizontal, vertical, or diagonal row is the winner
*/
```
Another type of multi-line comment can oftentimes be seen as well:
```Javascript
/**
* The following program contains source code for a game called Tic-tac-toe.
* It is a paper-and-pencil game for two players, X and O, who take turns marking the
* spaces in a 3×3 grid. 
* The player who succeeds in placing three of their marks in a horizontal, vertical, or 
* diagonal row is the winner
*/
```
Oftentimes, these comments can include information about the proceeding code, such as the parameters of a function or even the author of the code:
```Javascript
/**
* Function that greets a user
* @author   John
* @param    {String} name    Name of the user
* @return   {String}         Greeting message
*/
function greetUser(name) {
    return `Greetings, ${name}!`;
}
```
These comments are referred to as DocStrings, as they're essentially strings (comments) that constitute the documentation of your code.

These types of comments are really useful for other developers in your team, as you can clarify what the expected input is, what the output is, as well as who to contact if need be.

An added benefit is that you can generate documentation based on these DocStrings.

### Python Block:
```Python
#This is a comment
#written in
#more than just one line
print("Hello, World!")
```
```Python
"""
This is a comment
written in
more than just one line
"""
print("Hello, World!")
```