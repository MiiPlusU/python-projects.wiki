## Variable Rules
https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer
ways to declare a variable
var, let, const
var in block scope (ie if statement) will be moved to function scope??
let and const are new ways of declaring a variable, var is old
alert('whatever') makes a popup alert appear

Declaring a variable twice triggers an error
`let message = "This";

// repeated 'let' leads to an error
let message = "That"; // SyntaxError: 'message' has already been declared`

Javascript you can reassign variables
being unable to reassign variables confers some benefits ie parallel computations

[Variable naming](https://javascript.info/variables#variable-naming)
There are two limitations on variable names in JavaScript:

1. The name must contain only letters, digits, or the symbols $ and _.
2. The first character must not be a digit.

Examples of valid names:
`let userName;
let test123;`

camelCase is convention

surprisingly these count as valid variable names
`let $ = 1; // declared a variable with the name "$"`
`let _ = 2; // and now a variable with the name "_"`
`alert($ + _); // 3`

Incorrect variable names
`let 1a; // cannot start with a digit`

`let my-name; // hyphens '-' aren't allowed in the name`
Case matters
Variables named apple and APPLE are two different variables.

Non-Latin letters are allowed, but not recommended
It is possible to use any language, including Cyrillic letters, Chinese logograms and so on, like this:

`let имя = '...';`
`let 我 = '...';`
Technically, there is no error here. Such names are allowed, but there is an international convention to use English in variable names. Even if we’re writing a small script, it may have a long life ahead. People from other countries may need to read it sometime.

Reserved words: let, class, return, and function

**An assignment without use strict**
**Normally, we need to define a variable before using it. But in the old times, it was technically possible to create a variable by a mere assignment of the value without using let. This still works now if we don’t put use strict in our scripts to maintain compatibility with old scripts.**

**`// note: no "use strict" in this example`**

**`num = 5; // the variable "num" is created if it didn't exist`**

**`alert(num); // 5`**
**This is a bad practice and would cause an error in strict mode:**

**`"use strict";`**

**`num = 5; // error: num is not defined`**

constants cannot be reassigned or changed ever
convention is capital-named constants are only used as aliases for “hard-coded” values, calculated values are the usual camel case
`const COLOR_RED = "#F00";`
`const COLOR_GREEN = "#0F0";`
`const COLOR_BLUE = "#00F";`
`const COLOR_ORANGE = "#FF7F00";`

`// ...when we need to pick a color`
`let color = COLOR_ORANGE;`
`alert(color); // #FF7F00`

**TIP**
**Reuse or create?**
**And the last note. There are some lazy programmers who, instead of declaring new variables, tend to reuse existing ones.**

**As a result, their variables are like boxes into which people throw different things without changing their stickers. What’s inside the box now? Who knows? We need to come closer and check.**

**Such programmers save a little bit on variable declaration but lose ten times more on debugging.**

**An extra variable is good, not evil.**

**Modern JavaScript minifiers and browsers optimize code well enough, so it won’t create performance issues. Using different variables for different values can even help the engine optimize your code.**

## JavaScript Arithmetic (W3 School)
https://www.w3schools.com/js/js_arithmetic.asp
The numbers (in an arithmetic operation) are called operands.
The operation (to be performed between the two operands) is defined by an operator.
Operator precedence describes the order in which operations are performed in an arithmetic expression.

## JavaScript Numbers(W3 School)
### Precision
https://www.w3schools.com/js/js_arithmetic.asp
Unlike many other programming languages, JavaScript does not define different types of numbers, like integers, short, long, floating-point etc.
JavaScript numbers are always stored as **double precision floating point numbers**, following the international IEEE 754 standard
This format stores numbers in 64 bits, where the number (the fraction/mantissa) is stored in bits 0 to 51, the exponent in bits 52 to 62, and the sign in bit 63:
Integers (numbers without a period or exponent notation) are accurate up to 15 digits.
`let x = 999999999999999;   // x will be 999999999999999
let y = 9999999999999999;  // y will be 10000000000000000`
The maximum number of decimals is 17.

### Adding Numbers and Strings
add (+) 2 strings, you get a combined string
add number an string, you get string concatenation
`let x = 10;
let y = "20";
let z = x + y; //you get 1020`
The JavaScript interpreter works from left to right.
`let x = 10;
let y = 20;
let z = "30";
let result = x + y + z; //this would equal 3030`

JavaScript will try to convert strings to numbers in all numeric operations:
`let x = "100";
let y = "10";
let z = x / y; //gives you 10`
But this will not work:
`let x = "100";
let y = "10";
let z = x + y; /gives you 10010 because of string concatenation`

### NaN - Not a Number
NaN is a JavaScript reserved word indicating that a number is not a legal number.
Trying to do arithmetic with a non-numeric string will result in NaN (Not a Number):
`let x = 100 / "Apple";`
However, if the string is numeric, the result will be a number:
`let x = 100 / "10";`

You can use the global JavaScript function isNaN() to find out if a value is a not a number:
`let x = 100 / "Apple";`
`isNaN(x);`

Watch out for NaN. If you use NaN in a mathematical operation, the result will also be NaN:
`let x = NaN;`
`let y = 5;`
`let z = x + y;`

Or the result might be a concatenation like NaN5:
`let x = NaN;
let y = "5";
let z = x + y;`

NaN is a number: typeof NaN returns number:

### Infinity
Infinity (or -Infinity) is the value JavaScript will return if you calculate a number outside the largest possible number.
`let myNumber = 2;
// Execute until Infinity
while (myNumber != Infinity) {
  myNumber = myNumber * myNumber;
}`

Division by 0 (zero) also generates Infinity:
`let x =  2 / 0;`
`let y = -2 / 0;`

Infinity is a number: typeof Infinity returns number.
`typeof Infinity;`

### Hexadecimal
JavaScript interprets numeric constants as hexadecimal if they are preceded by 0x.
`let x = 0xFF;`

**Never write a number with a leading zero (like 07).**
**Some JavaScript versions interpret numbers as octal if they are written with a leading zero.**
By default, JavaScript displays numbers as base 10 decimals.
But you can use the toString() method to output numbers from base 2 to base 36.
**Hexadecimal is base 16. Decimal is base 10. Octal is base 8. Binary is base 2.**
let myNumber = 32;
`myNumber.toString(32);` 
`myNumber.toString(16);`
`myNumber.toString(12);`
`myNumber.toString(10);`
`myNumber.toString(8);`
`myNumber.toString(2);`

`Hexatrigesimal (base 36): w`
`Duotrigesimal (base 32): 10`
`Hexadecimal (base 16): 20`
`Duodecimal (base 12): 28`
`Decimal (base 10): 32`
`Octal (base 8): 40`
`Binary (base 2): 100000`

### JavaScript Numbers as Objects
Normally JavaScript numbers are primitive values created from literals:
`let x = 123;`
But numbers can also be defined as objects with the keyword new:
`let y = new Number(123);`
one is typeof number one is typeof object
**Do not create Number objects.**
**The new keyword complicates the code and slows down execution speed.**
**Number Objects can produce unexpected results:**
**Comparing two JavaScript objects always returns false.**

== compares two values after converting them to a common type
=== compares two values without converting them to a common type, This means the values must be of the same type and have the same value for the comparison to return true. Here are some examples:
![image](https://github.com/MiiPlusU/Coding-Projects/assets/77511111/28b06df3-fd47-40d4-9131-c177ccfdc507)

## Basic math in JavaScript — numbers and operators

### Types of Numbers
Decimal is base 10 meaning it uses 0-9 in each digit
Binary the lowest language of computers uses 0s and 1s
Octal is base 8, uses 0-7
Hexadecimal is base 16, uses 0-9 and then a-f in each digit
**Javascript has one data type for integers and decimals, and its called Number, meaning you handle them exactly the same way**
typeof is an operator, and its used like: 
`typeof myInt; //returns number
typeof myFloat; //returns number
`
### Useful Number Methods
the Number object is an instance that represents all standard numbers used in javascript
`const lotsOfDecimal = 1.766584958675746364;
lotsOfDecimal;
const twoDecimalPlaces = lotsOfDecimal.toFixed(2);
twoDecimalPlaces;
`
Sometimes a number is stored as a string such as in a form, to typecast string to a number you do
`let myNumber = "74";
myNumber = Number(myNumber) + 3;
`

### Operators
Arithmetic operators are the same as in Python
`+-%*/**`
sometimes exponents are expressed like this
`Math.pow(7, 3)`
operator precedence follows pemdas, use parenthesis to override operator precedence
`(num2 + num1) / (8 + 2);`

Decrement and Increment operators are the same as in Python
postfix form places the increment and decrement operators after, It maintains the value after the increment
prefix form place them before, it also maintains the value before the increment/decrement
`i++ i--`
ex 1:
`
let counter = 1;
let a = ++counter; // (*)

alert(a); // 2
`
ex 2:
`
let counter = 1;
let a = counter++; // (*) changed ++counter to counter++

alert(a); // 1
`
The operators ++/-- can be used inside expressions as well. Their precedence is higher than most other arithmetical operations.
ex 1:
`let counter = 1;
alert( 2 * ++counter ); // 4
`
ex 2:
`
let counter = 1;
alert( 2 * counter++ ); // 2, because counter++ returns the "old" value
`

Assignment operators are the same as in Python
`+= -= *= /=`

Comparison Operator (True and False)
`=== !== < > <= >=`

strictly equal and non strictly equal checks values and data types
**RECOMMEND STICKING WITH STRICTLIES**
`== !=` are not strict and will only check if values are the same

use case:
* Display the correct text label on a button depending on whether a feature is turned on or off
* Display a game over message if a game is over or a victory message if the game has been won
* Display the correct seasonal greeting depending on what holiday season it is
* Zoom a map in or out depending on what zoom level is selected

a control that swaps between two states is generally referred to as a toggle

### Bitwise operators
Bitwise operators treat arguments as 32-bit integer numbers and work on the level of their binary representation.
These operators are not JavaScript-specific. They are supported in most programming languages.
* AND ( & )
* OR ( | )
* XOR ( ^ )
* NOT ( ~ )
* LEFT SHIFT ( << )
* RIGHT SHIFT ( >> )
* ZERO-FILL RIGHT SHIFT ( >>> )

### Comma
all expressions evaluated but only the final one's result is returned
ie:
`
let a = (1 + 2, 3 + 4);

alert( a ); // 7 (the result of 3 + 4)
`
complex use case where it can be applied:
`// three operations in one line
for (a = 1, b = 3, c = a * b; a < 10; a++) {
 ...
}`
tricks like these used in many JavaScript frameworks, but don't often improve readability, so think before using

### Random tips:
to prompt the user
`
let a = prompt("First number?", 1);
let b = prompt("Second number?", 2);

alert(a + b); // 12
`
to convert to a number:
`let a = +prompt("First number?", 1);`
or
'let a = Number(prompt("First number?", 1));'

## Data Types
https://javascript.info/types
Dynamically typed means variables are not bound to a data type, meaning you can assign a variable one data type and then reassign it another one later
`// no error
let message = "hello";
message = 123456;
`
Special numeric values (still number type): Infinity, -Infinity and NaN
`alert( 1 / 0 ); // Infinity
alert( Infinity ); // Infinity
alert( "not a number" / 2 ); // NaN, such division is erroneous`
In JavaScript, the “number” type cannot safely represent integer values larger than (2^53-1) (that’s 9007199254740991), or less than -(2^53-1) for negatives.

### BigInt
A BigInt value is created by appending n to the end of an integer
use case: 
* for cryptography or microsecond-precision timestamps
* for numbers beyond this range ±(2^53-1)
`// the "n" at the end means it's a BigInt
const bigInt = 1234567890123456789012345678901234567890n;`

### Strings
* Double quotes: "Hello"
* Single quotes: 'Hello'
* Backticks: `Hello`
**Backticks are the ones that allow you to embed things like variables and expressions**
`let name = "John";

// embed a variable
alert( `Hello, ${name}!` ); // Hello, John!

// embed an expression
alert( `the result is ${1 + 2}` ); // the result is 3`

### Booleans
Same as in python, written with lowercase though
`true`
`false`

### Null
In JavaScript, null is not a “reference to a non-existing object” or a “null pointer” like in some other languages.
means nothing, empty, or unknown value and it forms its own type
`let age = null;`

### Undefined
undefined type means value not defined and it is its own type
`let age;

alert(age); // shows "undefined"`
Technically, it is possible to explicitly assign undefined to a variable:
`let age = 100;
// change the value to undefined
age = undefined;
alert(age); // "undefined"`
…But we don’t recommend doing that. Normally, one uses null to assign an “empty” or “unknown” value to a variable, while undefined is reserved as a default initial value for unassigned things.

### Objects
Objects are a type
As opposed to primitives which contain 1 type of data, objects can contain a collection of different types
symbol type is used to create unique identifiers for objects

### typeof
`typeof null // "object"  (2)`
should be its own type but outputs object due to an identified error from back in the day, this error was kept for compatibility 
`typeof alert // "function"  (3)`
functions actually belong to the object type in javascript, another earlier identified error kept for compatibility
functions themselves are not a type in javascript
**To put it clear: typeof is an operator, not a function. The parentheses here aren’t a part of typeof. It’s the kind of parentheses used for mathematical grouping.**
typeof x is more commonn

## Handling text — strings in JavaScript
Errors": 
* * If the browser doesn't recognize the unquoted text, then an error is raised (e.g., "missing; before statement")
* * If the browser can detect where a string starts but not its end (owing to the missing second quote), it reports an "unterminated string literal" error
strings using backticks are a special kind of string called ****template literal****, you can embed JavaScript into it and declare it over multiple lines (scroll up for example)

### Concatenation using "+" and template literals
ex 1:
``const greeting = "Hello";
const name = "Chris";
console.log(greeting + ", " + name); // "Hello, Chris"``
ex 2:
``const greeting = "Hello";
const name = "Chris";
console.log(`${greeting}, ${name}`); // "Hello, Chris"
``

### including expressions in strings
ex:
``const song = "Fight the Youth";
const score = 9;
const highestScore = 10;
const output = `I like the song ${song}. I gave it a score of ${
  (score / highestScore) * 100
}%.`;
console.log(output); // "I like the song Fight the Youth. I gave it a score of 90%."
``

### Multiline Strings
template literals respect line breaks in source code so this works:
``const newline = `One day you finally knew
what you had to do, and began,`;
console.log(newline);

/*
One day you finally knew
what you had to do, and began,
*/
``
normal strings you have to use the line break character (\n):
``const newline = "One day you finally knew\nwhat you had to do, and began,";
console.log(newline);

/*
One day you finally knew
what you had to do, and began,
*/
``

### Including Quotes in strings
ex 1 mix and match:
``const goodQuotes1 = 'She said "I think so!"';
const goodQuotes2 = `She said "I'm not going in there!"`;
``
ex 2 escape character (\) treats the character as text:
``const bigmouth = 'I\'ve got no right to take my place…';
console.log(bigmouth);
``

### Numbers vs. strings (Typecasting)
Typecast string to a num:
``const myString = "123";
const myNum = Number(myString);
console.log(typeof myNum);
// number
``

Typecast num to string:
``const myNum2 = 123;
const myString2 = String(myNum2);
console.log(typeof myString2);
// string
``

## JavaScript String Methods (https://www.w3schools.com/js/js_string_methods.asp)
length **property**
`let text = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
let length = text.length;`

### Extracting String Characters
There are 4 methods for extracting string characters:
* The at(position) Method
* The charAt(position) Method
* The charCodeAt(position) Method
* Using property access [] like in arrays

### The charAt() **method **returns the character at a specified index (position) in a string:
`let text = "HELLO WORLD";
let char = text.charAt(0); /returns H the first letter`

### The charCodeAt() method returns the code of the character at a specified index in a string:
The method returns a UTF-16 code (an integer between 0 and 65535)
`let text = "HELLO WORLD";
let char = text.charCodeAt(0);`

### ES2022 introduced the string method at():
The at() method returns the character at a specified index (position) in a string.
The at() method is supported in all modern browsers since March 2022
Now you can use myString.at(-2) instead of charAt(myString.length-2)
at() grabs negative indexes whereas charAt() does not
`const name = "W3Schools";
let letter = name.at(2); //returning s the third lette`

can also string slice, it is read only and it is called property access in JavaScript:
`const name = "W3Schools";
let letter = name[2];`
`str[0] = 'A' //DOES NOT WORK`
If no character is found, [ ] returns undefined, while charAt() returns an empty string.

### Extracting String Parts
There are 3 methods for extracting a part of a string:
* slice(start, end)
* substring(start, end)
* substr(start, length)

### slice()
`let text = "Apple, Banana, Kiwi";
let part = text.slice(7, 13); //outputs banana`
**JavaScript counts positions from zero.**
**First position is 0.**
**Second position is 1.**
**Can also slice negatives and you only need 1 argument minmum, 2 max**

### substring()
the difference between slice and substring is going past the start and end values is still 0 for substring
`let str = "Apple, Banana, Kiwi";
let part = str.substring(7, 13);`
If you omit the second parameter, substring() will slice out the rest of the string.

### substr()
The difference is that the second parameter specifies the length of the extracted part.
`let str = "Apple, Banana, Kiwi";
let part = str.substr(7, 6) //6 is the length;`
If the first parameter is negative, the position counts from the end of the string.

If you omit the second parameter, all three will slice out the rest of the string.

### Converting to Upper and Lower Case
A string is converted to upper case with toUpperCase():
A string is converted to lower case with toLowerCase():
uppercase ex:
`let text1 = "Hello World!";
let text2 = text1.toUpperCase();`
lowercase ex:
`let text1 = "Hello World!";       // String
let text2 = text1.toLowerCase();  // text2 is text1 converted to lower`

### concat()
`let text1 = "Hello";
let text2 = "World";
let text3 = text1.concat(" ", text2);`
The concat() method can be used instead of the plus operator. These two lines do the same:
`text = "Hello" + " " + "World!";
text = "Hello".concat(" ", "World!");`

**all string methods return a new string, they don't modify the original, strings are immutable**

### trim()
The trim() method removes whitespace from both sides of a string:
`let text1 = "      Hello World!      ";
let text2 = text1.trim();`

### trimStart()
removes whitespace at beginning of string
The trimStart() method works like trim(), but removes whitespace only from the start of a string.
`let text1 = "     Hello World!     ";
let text2 = text1.trimStart();`


#trimEnd()
The trimEnd() method works like trim(), but removes whitespace only from the end of a string.

### padStart()
pads a string from the start.
It pads a string with another string (multiple times) until it reaches a given length.
`let text = "5";
let padded = text.padStart(4,"0"); //0004`
**padStart() is not supported in Internet Explorer.**
`let text = "5";
let padded = text.padStart(4,"x"); /xxx4`
**To pad a number, convert the number to a string first.**

### padEnd()
`let text = "5";
let padded = text.padEnd(4,"0"); /0005`


### repeat()
The repeat() method returns a string with a number of copies of a string.
The repeat() method returns a new string.
The repeat() method does not change the original string.
`let text = "Hello world!";`
`let result = text.repeat(2);`


### replace()
`let text = "Please visit Microsoft!";`
`let newText = text.replace("Microsoft", "W3Schools");`

regular expression example case insensitive:
`let text = "Please visit Microsoft!";
let newText = text.replace(/MICROSOFT/i, "W3Schools");`

regular expression example global flag:
`let text = "Please visit Microsoft and Microsoft!";
let newText = text.replace(/Microsoft/g, "W3Schools");`

### replaceAll()
used same as replace, however
If the parameter is a regular expression, the global flag (g) must be set, otherwise a TypeError is thrown.
`text = text.replaceAll(/Cats/g,"Dogs");
text = text.replaceAll(/cats/g,"dogs");`

### Converting a String to an Array
A string can be converted to an array with the split() method:
`text.split(",")    // Split on commas
text.split(" ")    // Split on spaces
text.split("|")    // Split on pipe`
If the separator is omitted, the returned array will contain the whole string in index [0].
If the separator is "", the returned array will be an array of single characters:

**Strings are not objects but are treated that way in Javascript**
**With JavaScript, methods and properties are also available to strings, because JavaScript treats strings as objects when executing methods and properties.**

### JavaScript String Methods
* charAt()	Returns the character at a specified index (position)
* charCodeAt()	Returns the Unicode of the character at a specified index
* concat()	Returns two or more joined strings
* constructor	Returns the string's constructor function
* endsWith()	Returns if a string ends with a specified value
* fromCharCode()	Returns Unicode values as characters
* includes()	Returns if a string contains a specified value
* indexOf()	Returns the index (position) of the first occurrence of a value in a string
* lastIndexOf()	Returns the index (position) of the last occurrence of a value in a string
* length	Returns the length of a string
* localeCompare()	Compares two strings in the current locale
* match()	Searches a string for a value, or a regular expression, and returns the matches
* prototype	Allows you to add properties and methods to an object
* repeat()	Returns a new string with a number of copies of a string
* replace()	Searches a string for a pattern, and returns a string where the first match is replaced
* replaceAll()	Searches a string for a pattern and returns a new string where all matches are replaced
* search()	Searches a string for a value, or regular expression, and returns the index (position) of the match
* slice()	Extracts a part of a string and returns a new string
* split()	Splits a string into an array of substrings
* startsWith()	Checks whether a string begins with specified characters
* substr()	Extracts a number of characters from a string, from a start index (position)
* substring()	Extracts characters from a string, between two specified indices (positions)
* toLocaleLowerCase()	Returns a string converted to lowercase letters, using the host's locale
* toLocaleUpperCase()	Returns a string converted to uppercase letters, using the host's locale
* toLowerCase()	Returns a string converted to lowercase letters
* toString()	Returns a string or a string object as a string
* toUpperCase()	Returns a string converted to uppercase letters
* trim()	Returns a string with removed whitespaces
* trimEnd()	Returns a string with removed whitespaces from the end
* trimStart()	Returns a string with removed whitespaces from the start
* valueOf()	Returns the primitive value of a string or a string object

### String HTML Wrapper Methods
HTML wrapper methods return a string wrapped inside an HTML tag.
**These are not standard methods, and may not work as expected.**
Method	Description
anchor()	Displays a string as an anchor
big()	Displays a string using a big font
blink()	Displays a blinking string
bold()	Displays a string in bold
fixed()	Displays a string using a fixed-pitch font
fontcolor()	Displays a string using a specified color
fontsize()	Displays a string using a specified size
italics()	Displays a string in italic
link()	Displays a string as a hyperlink
small()	Displays a string using a small font
strike()	Displays a string with a strikethrough
sub()	Displays a string as subscript text
sup()	Displays a string as superscript text

### Comparisons / Javascript.info
https://javascript.info/comparison
same as in python
Equals: a == b, please note the double equality sign == means the equality test, while a single one a = b means an assignment.
Javascript uses the comparison operator to compare strings in “dictionary” or “lexicographical” order. In other words, strings are compared letter-by-letter.
`alert( 'Z' > 'A' ); // true
alert( 'Glow' > 'Glee' ); // true
alert( 'Bee' > 'Be' ); // true`
**compares them using unicode index, that's also why lowercase is greater than upper**
`alert( '2' > 1 ); // true, string '2' becomes a number 2
alert( '01' == 1 ); // true, string '01' becomes a number 1`
`alert( '' == false ); // true`
`alert( 0 === false ); // false, because the types are different`

### Comparison with null and undefined
strict equal check vs non strict equal check
`alert( null === undefined ); // false`
Null and undefined are different types.
`alert( null == undefined ); // true`]
**When using comparison operators (>=, <=, <, >), JavaScript tries to coerce values to a common type before making the comparison.**
Also keep in mind null is an absence of a value, should not technically equal any number
`alert( null > 0 );  // (1) false
alert( null == 0 ); // (2) false
alert( null >= 0 ); // (3) true`

Undefined gets converted to NaN which returns false for all comparisons
`alert( undefined > 0 ); // false (1)`
`alert( undefined < 0 ); // false (2)`
`alert( undefined == 0 ); // false (3)`
**undefined only equals null, undefined and no other value**

### JavaScript if, else, and else if
https://www.w3schools.com/js/js_if_else.asp
`if (condition1) {
  //  block of code to be executed if condition1 is true
} else if (condition2) {
  //  block of code to be executed if the condition1 is false and condition2 is true
} else {
  //  block of code to be executed if the condition1 is false and condition2 is false
}`

### Logical Operators
|| or
In other words, a chain of OR || returns the first truthy value or the last one if no truthy value is found.
`alert( 1 || 0 ); // 1 (1 is truthy)

alert( null || 1 ); // 1 (1 is the first truthy value)
alert( null || 0 || 1 ); // 1 (the first truthy value)

alert( undefined || null || 0 ); // 0 (all falsy, returns the last value)`
`let firstName = "";
let lastName = "";
let nickName = "SuperCoder";

alert( firstName || lastName || nickName || "Anonymous"); // SuperCoder`
Short-circuit evaluation
It means that || processes its arguments until the first truthy value is reached, and then the value is returned immediately, without even touching the other argument.
The importance of this feature becomes obvious if an operand isn’t just a value, but an expression with a side effect, such as a variable assignment or a function call.
`true || alert("not printed");
false || alert("printed");`

&& and
`alert( true && true );   // true
alert( false && true );  // false
alert( true && false );  // false
alert( false && false ); // false`

! not
?? (Nullish Coalescing)

## JavaScript Developer Tools
### View and change CSS
https://developer.chrome.com/docs/devtools/css/

Use the Styles pane to see how an element looks when a CSS class is applied to or removed from an element.

Click .cls. DevTools reveals a text box where you can add classes to the selected element.

Add a pseudostate to a class
In web design, pseudostates are special types of selectors in CSS (Cascading Style Sheets) that apply styles to elements based on their state or user interactions. They allow you to define styles for specific states of an element without needing to use JavaScript. Common pseudostates include:

In the Styles pane, click :hov
Use the Styles pane to apply a CSS pseudostate to an element. DevTools supports [:active](https://developer.mozilla.org/docs/Web/CSS/:active), [:focus](https://developer.mozilla.org/docs/Web/CSS/:focus), [:focus-within](https://developer.mozilla.org/docs/Web/CSS/:focus-within), [:target](https://developer.mozilla.org/docs/Web/CSS/:target), [:hover](https://developer.mozilla.org/docs/Web/CSS/:hover), [:visited](https://developer.mozilla.org/docs/Web/CSS/:visited), or [focus-visible](https://developer.mozilla.org/docs/Web/CSS/:focus-visible).

to change the margin/padding/border/content:
see the Box Model, click the Show sidebar ![image](https://github.com/MiiPlusU/Coding-Projects/assets/77511111/728f280b-57cd-4044-8f1f-3a4981daaabd).  Show sidebar button in the action bar on the Styles pane. 
Double-click the part of the Box Model u want to edit and change it
![image](https://github.com/MiiPlusU/Coding-Projects/assets/77511111/40e9776d-0bef-4e6d-b3ab-bf8878c84182)
The Box Model defaults to pixels, but it also accepts other values, such as 25%, or 10vw.

### CSS features reference
hover over css in styles in dev tools to see tooltips, click learn more takes you to an mdn guide
To turn the tooltips off, check Checkbox. Don't show.
To turn them back on, check Settings. [Settings > Preferences > Elements](https://developer.chrome.com/docs/devtools/settings/preferences#elements) > Checkbox. Show CSS documentation tooltip.

Hover over a selector to see a tooltip with its [specificity](https://developer.mozilla.org/docs/Web/CSS/Specificity) weight.

At-rules are like built in css functions you can use, some are conditional
At-rules are CSS statements that let you control CSS behavior. Elements > Styles shows the following at-rules in dedicated sections:
ex:
![image](https://github.com/MiiPlusU/Coding-Projects/assets/77511111/817b4ba0-db38-4c0b-ae0d-cd64f6954d50)


[@property](https://developer.chrome.com/docs/devtools/css/reference/#property)
[@supports](https://developer.chrome.com/docs/devtools/css/reference/#supports)
[@scope](https://developer.chrome.com/docs/devtools/css/reference/#scope)
[@font-palette-values](https://developer.chrome.com/docs/devtools/css/reference/#font-palette-values)
[@position-try](https://developer.chrome.com/docs/devtools/css/reference/#position-try)

The tooltip with specificity weight of a matched selector.

Use the Filter box on the Styles and Computed tabs to search for specific CSS properties or values.
To also search inherited properties in the Computed tab, check the Show All checkbox.
![image](https://github.com/MiiPlusU/Coding-Projects/assets/77511111/673a01b2-5fa4-4f88-b2dd-4101eeeaba5c)

To navigate the Computed tab, group the filtered properties in collapsible categories by checking Group.

If you switch focus from the page to DevTools, some overlay elements automatically hide if they are triggered by focus. For example, drop-down lists, menus, or date pickers. The check_box Emulate a focused page option lets you debug such an element as if it is in focus.

ctrl + shift + p opens command menu

To view the layer order, click the layer name or the Toggle layers. Toggle CSS layers view button.

The page layer has the highest specificity, therefore the element's background is green.

The Coverage tab shows you what CSS a page actually uses.

* Copy declaration. Copies the property and its value in CSS syntax: css property: value;
* Copy property. Copies only the property name.
* Copy value. Copies only the value.
* Copy rule. Copies the entire CSS rule: css selector[, selector] { property: value; property: value; ... }
* Copy declaration as JS. Copies the property and its value in JavaScript syntax: js propertyInCamelCase: 'value'
* Copy all declarations. Copies all properties and their values in the CSS rule: css property: value; property: value; ...
* Copy all declarations as JS. Copies all properties and their values in JavaScript syntax: ```js propertyInCamelCase: 'value', propertyInCamelCase: 'value', ...

Change enumerable values with keyboard shortcuts
While editing an enumerable value of a declaration, for example, font-size, you can use the following keyboard shortcuts to increment the value by a fixed amount:

Option+Up (Mac) or Alt+Up (Windows, Linux) to increment by 0.1.
Up to change the value by 1, or by 0.1 if the current value is between -1 and 1.
Shift+Up to increment by 10.
Shift+Command+Up (Mac) or Control+Shift+Page Up (Windows, Linux) to increment the value by 100.
Copy all CSS changes. [Copies the changes](https://developer.chrome.com/docs/devtools/css/reference/#copy-css-changes) you make in the Styles tab across all declarations.

View computed value. Takes you to the [Computed tab](https://developer.chrome.com/docs/devtools/css/reference/#computed).

https://developer.chrome.com/docs/devtools/css/reference/#change-length-value

Emulate light and dark theme preferences and enable automatic dark mode
To toggle [automatic dark mode](https://developer.chrome.com/blog/auto-dark-theme) or emulate the user's preference of [light or dark themes](https://web.dev/prefers-color-scheme/):

On the Elements > Styles tab, click Toggle common rendering emulations.Toggle common rendering emulations. Toggle common rendering emulations.
Select one of the following from the drop-down list:

prefers-color-scheme: light. Indicates that the user prefers the light theme.
prefers-color-scheme: dark. Indicates that the user prefers the dark theme.
Automatic dark mode. Displays your page in dark mode even if you didn't implement it. Additionally, sets prefers-color-scheme to dark automatically.

plus sign adds new style rule

you can edit shadow and transition animation in styles

## Error Handling
Error can display a link directing you to the error in sources tab of dev tools

stack trace leads to origin of error

most common errors
syntax, reference, type
[Syntax error](https://www.theodinproject.com/lessons/foundations-understanding-errors#syntax-error)
A syntax error occurs when the code you are trying to run is not written correctly, i.e., in accordance with the grammatical rules of JavaScript. For example this:

function helloWorld() {
  console.log "Hello World!"
}
will throw the following error, because we forgot the parentheses for console.log()!

Syntax Error Example

[Reference error](https://www.theodinproject.com/lessons/foundations-understanding-errors#reference-error)
We covered reference errors in the first example in this lesson, but it’s important to remember that these arise because whatever variable you are trying to reference does not exist (within the current scope) - or it has been spelled incorrectly!

[Type error](https://www.theodinproject.com/lessons/foundations-understanding-errors#type-error)
These errors are thrown for a few different reasons:

Per MDN, a TypeError may be thrown when:

an operand or argument passed to a function is incompatible with the type expected by that operator or function;
or when attempting to modify a value that cannot be changed;
or when attempting to use a value in an inappropriate way.
Say we hav