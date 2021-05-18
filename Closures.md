Een Closure is een functie in JavaScript waarbij een 'innerlijke' functie toegang heeft tot de variabelen van de buitenste functie.

Een closure heeft drie scope chains:

- toegang tot zijn eigen variabelen, gedefineerd in curly brackets
- toegang tot variabelen in de buitenste functie
- toegang tot de globale variabelen

### Voorbeeld 1
```
function outer() {   var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```
In dit voorbeeld zijn er twee functions. Een `outer` function met de `var b` die de inner function returned en een `inner` function die een `var a` heeft, deze heeft toegange tot de `outer` en de `var b`.

De scope van de variable `b` is gelimiteerd tot de `outer` functie en de scope van variable `a` is gelimiteerd tot de `inner` function.

### Voorbeeld 2

De `inner` functie behoudt de scope chain van de omsluitende functie op het moment dat de omsluitende functie wordt uitgevoerd en heeft dus toegang tot de variablen van de omsluitende functies.

```
function outer() {var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
var X = outer(); 

console.dir(X); //use console.dir() instead of console.log()
```

In dit voorbeeld heeft de `inner` functie drie scope chains:
- toegang tot z'n eigen `var a`
- toegang tot `outer` variabele `var b' die is ingesloten
- toegang tot global variabelen die kunnen worden gedefineerd


## Bronnen
Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 15 mei 2021, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

w3schools. (z.d.). JavaScript Function Closures. Geraadpleegd op 15 mei 2021, van https://www.w3schools.com/js/js_function_closures.asp

