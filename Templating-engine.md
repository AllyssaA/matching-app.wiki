Met een template engine kun je statische template files gebruiken in een applicatie. De template engine vervangt variabelen in een template file met werkelijke waarden en zet die template om in een HTML- bestand dat dan naar de client wordt gesturd. Dit maakt het makkelijker om een HTML-pagina te ontwerpen.

## Pug

Voorheen genaamd Jade. Met Pug kan je ervoor zorgen dat je een netter opmaak hebt, het is gevoelig voor witruimte en wordt gecompileerd naar Pug. Pug heeft een simpele syntax waardoor je productiever kan werken. 

```pug
doctype html
html(lang='en')
 head
   title Hello, World!
 body
   h1 Hello, World!
   div.remark
     p Pug rocks!
```
Ik heb ervoor gekozen om Pug niet te gebruiken omdat HTML anders wordt gebruikt met Pug, dit leek mij te verwarrend van hoe ik het gewend ben.

## EJS
Tijdens de lessen/slides werden er voorbeelden gegeven met EJS. Op het eerste gezicht leek het me makkelijk om hiervoor te kiezen maar naar meer onderzoek te doen vond ik EJS toch wel verwarrend doordat EJS gebruikt maakt van `< %` zoals in het voorbeeld hieronder. 

```ejs
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```

## Handlebars
Handlebars is een simpele templating language. Handlebars gebruikt een template om een input object om HTML of andere tekstformaat te genereren. Handlebars templates zien eruit als gewone tekst met ingesloten expressions. 

```handlebars
<p>{{firstname}} {{lastname}}</p>
```
Een handlebars expression is een `{{` met content erin, gesloten met `}}` wanneer de template wordt uitgevoerd, worden deze expressions vervangen door waarden uit een input object. Dit is de reden waarom ik voor Handlebars heb gekozen. Ik vond het er netter uit zien en vond het makkelijker te begrijpen met vergelijking tot EJS of Pug.

# Conclusie
Ik heb gekozen om gebruik te maken van `handlebars`. Ik vond handlebars makkelijker te begrijpen en ik kon snel informatie of oplossingen zoeken als ik ergens vastzat. Wat ik fijn vond werken waren de curly brackets waarvan gebruik wordt gemaakt met handlebars. Hoe ik html ken en hoe handlebars wordt toegepast vond ik er heel duidelijk en clean uit zien. Als ik naar handlebars keek kon ik begrijpen wat er gebeurde in de code.

## Bronnen
expressjs. (z.d.). Using template engines with Express. Geraadpleegd op 21 april 2021, van https://expressjs.com/en/guide/using-template-engines.html

Hibbard, J. (2019, 15 mei). A Beginner’s Guide to Pug - SitePoint. Geraadpleegd op 26 april 2021, van https://www.sitepoint.com/a-beginners-guide-to-pug/

P. (z.d.). Pugjs/pug. Geraadpleegd van https://github.com/pugjs/pug

npmjs. (2021, 6 februari). Npm: ejs. Geraadpleegd van https://www.npmjs.com/package/ejs

Katz, Y. (z.d.). Handlebars. Geraadpleegd van https://handlebarsjs.com/

