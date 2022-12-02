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
Vrijdag hebben we een mini college gekregen over hoe je je applicatie kunt deployen. Meer hiervoor kun je op de [Deployment](https://github.com/maxvl3/data-visualisatie/wiki/deployment) pagina lezen.

## Bereikt
* Ik weet hoe ik mijn applicatie kan deployen
* Ik heb mijn data visualisatie interactief gemaakt