## https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer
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
`let userName;`
`let test123;`

camelCase is convention

surprisingly these count as valid variable names
`let $ = 1; // declared a variable with the name "$"`
`let _ = 2; // and now a variable with the name "_"`
`alert($ + _); // 3`