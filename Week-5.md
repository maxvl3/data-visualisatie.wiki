## Introductie
Vanaf deze week hebben we alle stof gekregen die we nodig hebben voor het maken van een interactieve datavisualisatie. Wel hebben we nog uitleg gekregen over hoe we ons project kunnen deployen.

## Oefeningen
Deze heb ik weer flinke progressie gemaakt met eigen data visualisatie. Ik heb voor elkaar gekregen dat mijn barchart update waneer ik op een knop druk. Dit heb ik gedaan door een event listener die een parameter meegeeft aan de functie die bars tekent. Door elke keer de parameter te veranderen krijg ik dus telkens een nieuwe grafiek.

Zo ziet mijn code van een event lister eruit:
```
window.addEventListener("DOMContentLoaded", () => {
  let saudi = document.getElementById("saudi");
  let openSaudi = document.getElementById("openSaudi");

  // Klik op de knop = volgende section + nieuwe variable meegegeven + simpele gsap animatie uitvoeren
  openSaudi.addEventListener("click", () => {
    saudi.scrollIntoView({ behavior: "smooth" });
    update("race2");
    gsap
      .timeline({ repeat: 0, defaults: { duration: 1, ease: "none" } })
      .to("rect", { scaleX: 0 })
      .to("rect", { scaleX: 1 });
  });
```

Ik update hier de data en geef de parameter: race2 mee. De grafiek gaat vervolgens opzoek naar de juiste tabel in de dataset.

## College
Vrijdag hebben we een mini college gekregen over hoe je je applicatie kunt deployen.

Vantevoren dacht ik dat het deployen voor veel hoofdpijn zou gaan zorgen zoals Heroku. Maar gelukkig blijken er veel betere opties te zijn waarmee je binnen 2 minuten ready bent:

### Vercel
Plug en play service waardoor je je applicatie binnen elke minuten online kan hebben.

* automatische codetaal detectie
* connect met github repo

### Netlify
Netlify werkt bijna identiek als Vercel. Ook dit is een plug en play service waardoor je je applicatie binnen elke minuten online kan hebben.

* automatische codetaal detectie
* connect met github repo

### Github pages

Doormiddel van GitHub actions kun je tegenwoordig veel soorten backend talen toevoegen aan GitHub pages. Met Actions kun je allerlei acties en tests runnen. Hiervoor bestaan er al een aantal maar ook kun je je eigen workflow opzetten. Voor Vite is het nodig om je eigen script toe te voegen. Met GitHub Actions heb je veel meer vrijheid dan bij Vercel en Netlify, maar het kost wel wat meer tijd om het te laten werken.

### Mijn keuze
Ik kies ervoor op Vercel te gebruiken. Het heeft een duidelijke interface en werkt gewoon super snel en eenvoudig.

## Bereikt
* Ik weet hoe ik mijn applicatie kan deployen
* Ik heb mijn data visualisatie interactief gemaakt