
# Scope
Er zijn twee soorten scopes:
* Local Scope
* Global Scope

Variablen die gedeclareerd worden in een functie zijn in de Local scope, variabelen die buiten de functie worden gedeclareerd zijn in de Global scope.  

### Local Scope
Wanneer een variabele in de Local Scope wordt gedeclareerd kan deze niet in andere functies worden aangeroepen. Dit betekent dat er 2 dezelfde variabelen kunnen zijn in verschillende functies.

``` // Global Scope
function someFunction() {
    // Local Scope #1
    function someOtherFunction() {
        // Local Scope #2
    }
}

// Global Scope
function anotherFunction() {
    // Local Scope #3
}
// Global Scope
 ```

### Global Scope
Zodra je begint te typen in jouw javascript document zit je al in de Global Scope. Een variabele is dan ook buiten een functie aangegeven. Er bestaat daarom ook maar een Global Scope. 

Hieronder geef ik de variabele buiten de functie aan. Daarna kan ik de variabele gebruiken in een functie.

```
var eten = 'pizza';

console.log(eten); 

function logEten() {
    console.log(eten); 
}

logEten();
```

Conlusie, waneer een variabele in de functie wordt aangegeven kan deze niet hierbuiten gebruikt worden, dit heet de local scope. Wanneer een variabele buiten de functie wordt aangegeven kan deze wel in andere functies gebruikt worden, dit heet de global scope. 


# Context


# Closures

A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, ** a closure gives you access to an outer function’s scope from an inner function. **  In JavaScript, closures are created every time a function is created, at function creation time.

bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

# Hoisting
Functies en variabelen zijn hoisted in JavaScript. Hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope verplaatst worden (globale scope of de scope van de huidige functie).

Dit betekent dat men een functie of een variabele kan gebruiken voordat ze gedeclareerd is. Met andere woorden: een functie of een variabele kan gedeclareerd worden nadat ze al is gebruikt.

bron: https://developer.mozilla.org/nl/docs/Glossary/Hoisting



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



