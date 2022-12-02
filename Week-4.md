## Introductie
Deze week zitten we op de helft van de Tech Track. Het zal gaan over storytelling. Het is namelijk belangrijk om te begrijpen hoe technische oplossingen werken die ervoor zorgen dat mensen worden overgehaald om jouw gehele visualisatie door te lezen. Het zal dus gaan over de principes van storytelling en animatie.

## Oefeningen
Deze week heb ik vooral lekker doorgewerkt aan mijn eigen data visualisatie. Ik heb geprobeerd om een gsap animatie te verwerken in mijn barchart. Hiervoor het ik de volgende bronnen gebruikt:
* https://greensock.com/cheatsheet/
* https://codepen.io/robertspier/pen/XWYgddP?editors=1011
* https://codepen.io/robertspier/pen/wvXeqEK?editors=0011

Uiteindelijk is het me gelukt om de bars van mijn data visualisatie ben klein naar groot te animeren. Hier de code:
```
gsap
      .timeline({ repeat: 0, defaults: { duration: 1, ease: "none" } })
      .to("rect", { scaleX: 0 })
      .to("rect", { scaleX: 1 });
```

Verder heb ik meer geleerd over css scroll-snap door deze video te kijken:
* https://www.youtube.com/watch?v=34zcWFLCDIc&ab_channel=WebConferencesAmsterdam

Ik heb er nog niet mee geoefend maar ik ben zeker van plan om dit later gaan verwerken in mijn project.

## College
Deze week was Roos Verkade, Software Engineer bij NOSop3, te gast. Zij is degene die de Interactives van NOSop3 bouwt. Meer vind je op de [Interactives](https://github.com/maxvl3/data-visualisatie/wiki/interactives) pagina.

## Bereikt
Ik kan de basis van gsap
Ik heb de basis van css scroll snap
Ik heb progressie gemaakt in mijn eigen data visualisatie