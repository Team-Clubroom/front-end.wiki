# Frontend Naming Conventions
## JavaScript Coding Conventions

| Object Name        | Notation      | Abbreviation | Underscores |
|--------------------|---------------|--------------|-------------|
| Function name      | PascalCase    | Yes          | No          |
| Function arguments | camelCase     | Yes          | No          |
| Local variables    | camelCase     | Yes          | No          |
| Private Variables  | _camelCase    | Yes          | Yes         |
| Constants name     | BLOCK_CAPITAL | Yes          | Yes         |
| Field name         | camelCase     | Yes          | No          |


#### Naming Conventions

Use PascalCasing for function names:

```javascript
function HelloWorld()	
{
}
```

Use camelCasing for function arguments and local variables: 

```javascript
function Hello(isShow)	
{
}

const firstName = "John";
const lastName = "Doe";

const price = 19.90;
const discount = 0.10;

const fullPrice = price * 100 / discount;
```

*Note: Don't start names with a $ sign. It will put you in conflict with many JavaScript library names.*

#### Spaces Around Operators

Always put spaces around operators ( = + / * ), and after commas:

Examples:
```javascript
const x = y + z;
const values = ["Volvo", "Saab", "Fiat"];
```

#### Code Indentation

Always use 4 spaces or 1 tab for indentation of code blocks:

Functions:

```javascript
function ToCelsius(fahrenheit) {
    return (5/9) * (fahrenheit-32);
}
```

#### Statement Rules

*General rules for simple statements: Always end simple statement with a semicolon.*

Examples:

```javascript	
const values = ["Volvo", "Saab", "Fiat"];

const person = {
    firstName: "John",
    lastName: "Doe",
    age: 50,
    eyeColor: "blue"
};
```

#### General rules for complex (compound) statements:

1. Put the opening bracket at the end of the first line.
2. Use one space before the opening bracket.
3. Put the closing bracket on a new line, without leading spaces.
4. Do not end complex statement with a semicolon.

Functions:

```javascript
function ToCelsius(fahrenheit) {
    return (5/9) * (fahrenheit-32);
}
```

Loops:

```javascript
for (i = 0; i < 5; i++) {
    x += i;
}
```

Conditionals:

```javascript
if (time < 20) {
    greeting = "Good day";
} else {
    greeting = "Good evening";
}
```


#### Object Rules

General rules for object definitions:

1. Place the opening bracket on the same line as the object name.
2. Use colon plus one space between each property and its value.
3. Use quotes around string values, not around numeric values.
4. Do not add a comma after the last property-value pair.
5. Place the closing bracket, on a new line, without leading spaces.
6. Always end an object definition with a semicolon.

Example:

```javascript
const person = {
    firstName: "John",
    lastName: "Doe",
    age: 50,
    eyeColor: "blue"
};
```

Short objects can be written compressed, on one line, like this:

```javascript
const person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};
```

#### Line Length < 80

For readability, avoid lines longer than 80 characters. If a JavaScript statement does not fit on one line, the best place to break it, is after an operator or a comma.

Example:

```javascript
document.getElementById("demo").innerHTML = "Hello World.";
```

#### Loading JavaScript in HTML

Use simple syntax for loading external scripts (the type attribute is not necessary):

```html	
<script src="myscript.js">
```

#### Accessing HTML Elements

A consequence of using "untidy" HTML styles, might result in JavaScript errors. These two JavaScript statements will produce different results:

```javascript
let obj = getElementById("Demo")
let obj = getElementById("demo")
```

#### File Extensions

1. HTML files should have a .html extension (not .htm); 
2. CSS files should have a .css extension;
3. Typescript files should have a .ts extension.
4. Typescript + React files should have a .tsx extension.

#Backend


