# Higher order function

A higher order function is a function that takes a function as an argument, or returns a function. 

bron: https://medium.com/javascript-scene/higher-order-functions-composing-software-5365cf2cbe99

# Looping

A quick and easy way to do something repeatedly. A loop repeats an action some number of times. 
There are several statements for loops:
* for statement
* do...while statement
* while statement
* for...in statement
* for...of statement

### For statement
A for loop repeats until a specified condition evaluates to false.

`for ([initialExpression]; [condition]; [incrementExpression])
statement
`

When a for loop executes, the following occurs:

1. The initializing expression initialExpression, if any, is executed. This expression usually initializes one or more loop counters, but the syntax allows an expression of any degree of complexity. This expression can also declare variables.
2. The condition expression is evaluated. If the value of condition is true, the loop statements execute. If the value of condition is false, the for loop terminates. (If the condition expression is omitted entirely, the condition is assumed to be true.)
3. The statement executes. To execute multiple statements, use a block statement ({ ... }) to group those statements.
4. If present, the update expression incrementExpression is executed.
5. Control returns to Step 2.

### do...while statement
The do...while statement repeats until a specified condition evaluates to false.

`do
statement
while(condition)
`

# Prototypes in Javascript
Wanneer er een functie wordt gecreëerd in Javascript, voegt de Javascript engine een prototype property hieraan toe. Deze property is een object en wordt het prototype object genoemd. 

### Eigenschappen 
`Object.prototype.constructor` 

Beschrijft de functie dat het object's prototype aanmaakt.

`Object.prototype._proto_` 

Wijst aan het object welke was bebruikt als prototype wanneer het object was geinstantieerd.

`Object.prototype._noSuchMethod_` 

Laat het toe om een functie te definiëren dat zal worden uitgevoerd wanneer een ongedefinieerd lid van een object word geroepen als een methode. 

bron: https://medium.com/better-programming/prototypes-in-javascript-5bba2990e04b

# Hoisting
Functies en variabelen zijn hoisted in JavaScript. Hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope verplaatst worden (globale scope of de scope van de huidige functie).

Dit betekent dat men een functie of een variabele kan gebruiken voordat ze gedeclareerd is. Met andere woorden: een functie of een variabele kan gedeclareerd worden nadat ze al is gebruikt.

bron: https://developer.mozilla.org/nl/docs/Glossary/Hoisting

# Higher Order Function
Functions that operate on other functions, either by taking them as arguments or by returning them, are called higher-order functions. Since we have already seen that functions are regular values, there is nothing particularly remarkable about the fact that such functions exist. The term comes from mathematics, where the distinction between functions and other values is taken more seriously.

Higher-order functions allow us to abstract over actions, not just values. They come in several forms. For example, we can have functions that create new functions.

```
function greaterThan(n) {
  return m => m > n;
}
let greaterThan10 = greaterThan(10);
console.log(greaterThan10(11));
// → true

```

bron: https://eloquentjavascript.net/05_higher_order.html

# Closures

A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, ** a closure gives you access to an outer function’s scope from an inner function. **  In JavaScript, closures are created every time a function is created, at function creation time.

bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures


