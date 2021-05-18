Context is altijd de waarde van de `this` keyword, wat een verwijzing is naar een object dat eigenaar is van de code die wordt uitgevoerd of de functie waarnaar wordt gekeken.

## Global context
```
var naam = 'Allyssa';
console.log(this.naam);
// 'Allyssa'
console.log(window.naam);
// 'Allyssa'
```

Buiten elke function in een global execution context, `this` verwijst naar de global context (window object).

## Function context

Context in JavaScript is gerelateerd aan objecten. Het verwijst naar het object binnen de function die wordt uitgevoerd. `this` verwijst naar het object waarin de function wordt uitgevoerd.
```
var a = 20;

function gx () {
    return this;
}

function fx () {
    return this.a;
}

function fy () {
    return window.a;
}

console.log(gx() === window);
// => True
console.log(fx());
// => 20
console.log(fy());
// => 20
```
`this` wordt bepaald door hoe een function wordt aangeroepen. Hierboven worden functions aangeroepen in een globale context.

## Explicit Binding 
Er zijn een paar voorgedefinieerde methods die het gedrag van `this` veranderen, deze methoden kan worden onthouden door acronym CAB te gebruiken, Call, Apply en Bind.

### Call

Als je een functie wilt aanroepen en het een specifiek object wilt geven om aan `this` toe te wijzen. Kun je dit doen via een call method.

```
var sayAge = () ={
    console.log(‘My age is ’ + this.age);
});

var allyssa = {
name: ‘Allyssa’, 
age: 21
};
```

Als ik hier de object allyssa zou aanroepen met de sayAge function zou het er zo uitzien:

```
sayAge.call(allyssa)
```

Dit returned 'My age is 21'.

### Apply
De Apply method werkt hetzelfde als de Call method maar met de Apply method kunnen we een verzameling of een reeks argumenten doorgeven.

```
var sayName = function(lang1, lang2, lang3) {
    console.log(‘I know ’ + lang1 + ‘ , ’+  lang2 + ‘ and  ’+ lang3‘.’);
};

var languages = [‘JavaScript’, ‘HTML’, ‘CSS’]

sayName.apply(languages)
```
Door Apply te grbruiken, neemt de functie een array als argument en returned 'I know JavaScript, HTML and CSS.'.

### Bind

Het verschil tussen Call, Apply en Bind is dat Bind een nieuwe functie returned die we later kunnen aanroepen IPV de oorspronkelijke functie aan te roepen. Als het later wordt opgeroepen, is het nog steeds gebonden aan het object dat als argument is doorgegeven. 

```
function myFunc(){
    this;
}
var object = { 
    name: 'My Obj'
};
var bound = myFunc.bind(object);
bound();
```

Door object te binden aan myFunc, zal `this` gelijk zijn aan het argument dat is doorgegeven.


## Bronnen
Witkowski, M. (2020, January 16). The many faces of `this` in javascript - Pragmatists. Medium. Geraadpleegd op 08 mei 2021, van https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e

Ahmed, H. (2019, July 8). Understanding Scope in JavaScript. Geraadpleegd op 08 mei 2021, van https://scotch.io/tutorials/understanding-scope-in-javascript

