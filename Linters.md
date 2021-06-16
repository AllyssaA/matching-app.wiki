Linting is het automatisch controleren van source code op programmatische en stylistic errors. Linting is belangrijk om fouten te verminderen en de kwaliteit van code te verbeteren. Met behulp van linters kan je de ontwikkeling versnellen door fouten eerder op te sporen.

## Prettier
Prettier is een code formatter dat veel talen ondersteunt en is geintregreert met de meeste editors. Prettier werkt met JavaScript, CSS, HTML, Markdown en YAML. De eerste vereiste van Prettier is om geldige code uit te voeren die exact hetzelfde gedrag vertoont als vóór het formatteren. 


## ESLint
ESLint is een tool voor het identificeren van patronen in JavaScript code met als doel de code consistenter te maken bugs te vermijden. Bijvoorbeeld als je `;` vergeet of een functie die niet goed is afgesloten, geeft het programma dit aan. Met ESLint kan je de configuratie zelf aanpassen naar je eigen voorkeuren.


## JSLint
Deze linter checkt je code op syntax errors en geeft deze terug. JSLint kijkt naar stijlconventies en naar structurele problemen. Hierbij wordt er vermeld op welke regel de error zit en laat weten waarom deze fout is.  


## JSHint
JSHint is een command line executeable en de JavaScript API biedt manieren om verdacht gebruik in programma's die in Javascript geschreven zijn te markeren. Het is een tool die fouten of mogelijke problemen in JavaScript code vindt. JSHint is configureerbaar en beschikbaar via NPM. Voor het gebruiken van deze linter moet je altijd combineren met unit en functionele tests en met code review.

# Conslusie
Voor het produceren van mijn code heb ik uiteindelijk alleen ESLint gebruikt. Ik meerdere linters geprobeerd te gebruiken maar doordat ik vaak issues had met mijn package.json heb ik uiteindelijk alleen ESLint gebruikt.   

![eslint](https://i.imgur.com/hQ3O3V4.png)

In deze screenshot ben ik een semicolon vergeten, waardoor ESlint doormiddel van de rode lijntjes laat weten dat ik iets mis. Door ESlint te gebruiken, is mijn code consistenter geworden. 


## Bronnen
Bellairs, R. (2019, 19 maart). What Is Lint Code? And Why Is Linting Important? Geraadpleegd van https://www.perforce.com/blog/qac/what-lint-code-and-why-linting-important

Getting Started with ESLint. (z.d.). Geraadpleegd van https://eslint.org/docs/user-guide/getting-started

Kovalyov, A. (z.d.). JSHint, a JavaScript Code Quality Tool. Geraadpleegd van https://jshint.com/

Pal, T. (z.d.). The Top Five JavaScript Linting Tools. Geraadpleegd van https://www.codeguru.com/tools/the-top-five-javascript-linting-tools.html

