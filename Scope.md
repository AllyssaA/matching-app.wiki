Scopes worden in JavaScript gemaakt door code blocks, functions en modules. De scope is een beleid dat de toegangkelijkheid van variabelen beheert. Een code block creeërt geen scope voor var variablen maar de body van een function wel.

## Local block scope
```
if (true){
    // if block scope
    const naam = 'Allyssa';
    console.log(naam); // 'Allyssa'
}
console.log(naam); // ReferenceError buiten de scope 
```

```
if (true){
    // if block scope
    var naam = 'Allyssa';
    console.log(naam); // 'Allyssa'
}
console.log(naam); // 'Allyssa'
```
Hierbij wordt var voor variable naam gebruikt, var creeërt _geen_ block scope voor de var waardoor de variable naam ook buiten de scope valt. Block statements zoals if statements, `for` and `while loops` and switch conditions maken geen scope aan met de **var** variable.

## Function scope
```
function wieBenIk() {
    // function body scope
    var naam = 'Allyssa';
    console.log(naam); // 'Allyssa
}
wieBenIk();
console.log(naam); // ReferenceError buiten de scope
```

Terwijl variabelen `const` en `let` binnen de scope van code blocks, functions of modules vallen, worden var-variabelen alleen door functions of modules bepaald.


## Global Scope
Variablen die buiten een function worden gedefineerd maar wel binnen een function kan worden gebruikt.
```
var naam = 'Allyssa';

console.log(naam); //'Allyssa'
function wieBenIk() {
    console.log(naam); // 'Allyssa'
}
console.log(naam); // 'Allyssa'

```

## Bronnen
Pavlutin, D. (2020, April 24). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. Geraadpleegd op 30 april 2021, van https://dmitripavlutin.com/javascript-scope/#3-function-scope

