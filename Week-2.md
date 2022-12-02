## Introductie
Deze week was een soort concept fase waarin we ons eigen project moesten bedenken. Hiervoor hebben we research moeten doen over API's en bepalen welke API je wilt gebruiken. Ook is er een boilerplate voor ons gemaakt waarvan de bedoeling is dat we deze in onze eigen repository neerzetten. 

## Oefeningen
Deze hele week ben ik bezig geweest met het bedenken van een onderwerp voor mijn data visualisatie en daarbij een API uitzoeken. Tijdens het brainstormen ben ik op de volgende ideeën gekomen:

* Spotify soundwaves
* Formule 1 2022 uitslagen
* Voetbal uitslagen
* DayTrading logboek

Uiteindelijk heb ik gekozen om mijn data visualisatie te maken over Formule 1. Ik vind namelijk dat het lastig is om een goed beeld te krijgen van het seizoensverloop. Je kunt eigenlijk alleen opzoeken wat de resultaten zijn per race. Mijn doel is dus om een mooie timeline te maken waarin je duidelijk kunt zien hoe het seizoen is verlopen.

Hier het concept die ik heb gemaakt in Figma:
![concept](https://user-images.githubusercontent.com/94384526/205275878-305fe490-003c-4b91-a697-8350c58194ab.png)

Om deze visualisatie te maken heb ik natuurlijk data nodig dus ik ben gaan kijken voor een API. Ik dacht die gevonden te hebben via http://ergast.com/mrd/ maar helaas was het niet mogelijk om per race de resultaten op te halen. Ik was dus genoodzaakt om een eigen dataset te maken inclusief API. Dat heb ik gedaan en deze is te zien via de volgende link:
https://docs.google.com/spreadsheets/d/1jmeYXeE-VrP_qJgBJFZyrcz4e3OAIo9IkDAMAR4h2Ek/edit#gid=0.

Nadat ik mijn Google Sheet heb gemaakt en ingevuld met alle data die ik wil hebben, kan ik dit gaan omzetten naar een API.

Wat ik daarvoor moet doen is de id van mijn document kopiëren en de naam van de tab onthouden.
Vervolgens zet ik deze op de volgende manier neer:
`https://opensheet.elk.sh/spreadsheet_id/tab_name`

Deze link kan ik vervolgens gebruiken met de fetch methode in javascript.

## College
Deze week hadden we een gast college van Cas Obdamn. Cas is een Data Engineer voor DEPT Agency. Hij kwam vertellen over hoe ze bij DEPT omgaan met data van een klant.

Er zijn 4 elementen bij DEPT:

* Customer Data
* Business Intelligence
* Machine Learning
* Data Activation

Er zijn 3 manieren van machine learning:

* Supervised Learning → Je geeft een opdracht mee
* Unsupervised Learning → Je laat de computer zelf leren
* Reinforcement → Erg moeilijk om uit te leggen

## Bereikt
* Onderwerp gevonden voor mijn data visualisatie
* Dataset gemaakt en API
* API fetch in mijn boilerplate