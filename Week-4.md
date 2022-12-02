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
Deze week was Roos Verkade, Software Engineer bij NOSop3, te gast. Zij is degene die de Interactives van NOSop3 bouwt.

Een interactive is een verhaal waarbij er enige vorm van interactie van de lezer verwacht wordt om het te kunnen begrijpen. Het zijn dus kleine webapplicaties met een nieuwsartikel erin verwerkt.

Stappenplan:

1. Wat is je centrale vraag?<br>
Houd deze concreet. Wat voor soort verhaal wil je vertellen?

2. Hoe maak je je verhaal interactief?<br>
* Hoeveel tijd heb ik?
* Welke data mis ik?
* Welke techniek wil ik gebruiken?

3. Hoe wil je het visualiseren?<br>
Kan zowel met een grafiek zijn, als op een totaal andere manier.

## Bereikt
Ik kan de basis van gsap
Ik heb de basis van css scroll snap
Ik heb progressie gemaakt in mijn eigen data visualisatie