Wanneer een JavaScript code wordt uitgevoerd, creeërt de Javascript engine een global execution context. Deze executie heeft twee fases, creation en execution.

Tijdens de creation fase verplaatst de JavaScript engine variabelen en function declerations naar de bovenkant van de code. Deze functie staat bekend als hoising in JavaScript.

## Variable hoisting
Variable hoisting betekent dat de JavaScript engine de variable delaraties naar de bovenkant van het script verplaatst.

```
console.log(letter); // undefined
var letter = 'A';
```
In dit voorbeeld wordt de letter variable gedeclareerd en wordt de waarde op A gezet. De eerste regel veroorzaakt geen fout omdat de JavaScript engine de variable declaratie naar de bovenkant van het script verplaatst. 

Technisch gezien ziet de code eruit als de volgende execution fase:

```
var letter; 

console.log(letter); // undefined
var letter = 'A';
```

## Function hoisting
Net zoals variablen hoist de JavaScript engine ook function declarations. Het verplaatst de function declaraties boven aan de code.
```
let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);

function add(a, b){
return a + b;
}
```
Add wordt hierboven aangeroepen voordat function add is aangemaakt. De code hierboven staat gelijk aan:
```
function add(a, b){
    return a + b;
}

let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);
```

Tijdens de creation fase maakt de JavaScript engine een object van het type Function en een functie verwijzing genaamd `add` die verwijst naar het functie object.

## let en const
De JavaScript engine hoists de variablen naar boven die zijn gedeclareerd met `let` en `const` maar wordt niet geïnitialiseert als de `var` variabelen. 
`let` zou boven aan de code moeten worden gedeclareerd, als dit niet wordt gedaan krijg je een ReferenceError.


## tl;dr
- JavaScript hoisting gebeurt tijdens de creation fase van de execution context dat de variabelen en functie declaraties naar de bovenkant van de script verplaatst.
- Javascript engine hoist de variabelen die gedeclareerd zijn met `let` maar deze worden niet geïnitialiseerd net zoals de `var` variabele
- Functie expressies en arrow functies worden niet gehoist 

## Bronnen
JavaScript Tutorial. (2020, 30 april). JavaScript Hoisting Explained By Examples. Geraadpleegd op 15 april 2021, van https://www.javascripttutorial.net/javascript-hoisting/

