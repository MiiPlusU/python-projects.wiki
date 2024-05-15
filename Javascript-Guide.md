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