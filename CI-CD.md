# CI/CD

## Wat is CI/CD?
***

CI/CD, oftewel "Continuous Integration / Continuous Delivery", is een manier om code sneller en efficiënter naar de klant te brengen.
In plaats van voor elke stap in het ontwikkelproces aparte teams te hebben zoals een ontwikkelteam, testteam, releaseteam en operationeel team richt CI/CD zich op het automatiseren van deze stappen. Hierdoor heb je in principe alleen een ontwikkelteam nodig dat verantwoordelijk is voor de volledige levenscyclus van software.

### CI

Continuous Integration betekent dat ontwikkelaars vaak hun code samenvoegen met de rest van het project. Elke keer dat ze dit doen, wordt de code automatisch getest. Zo worden fouten snel gevonden. Het doel is om problemen vroeg op te kunnen vinden en het bouwen van de app of software sneller en beter te maken. Ontwikkelaars schrijven zelf tests voor hun code, zodat die automatisch gecontroleerd wordt. CI helpt ook bij het makkelijker en sneller uitbrengen van nieuwe versies van software. Daarnaast legt CI ook de basis voor het volgende deel CD.

### CI tools

Een aantal bekende tools voor CI zijn,

* Azure DevOps
* GitLab

WIP

### CD

Continuous Deployment betekent dat nieuwe versies van een product automatisch worden gepublished zodra de code klaar is en alle tests zijn geslaagd. CD helpt om sneller nieuwe releases te leveren, zonder dat er een release team nodig is. Vroeger kon het weken of zelfs maanden duren voordat software live ging. Met CD kunnen bedrijven, zoals Spotify, meerdere keren per dag een release doen. Hierdoor kunnen fouten sneller worden opgelost en nieuwe functies sneller bij de gebruiker terechtkomen, Soms gebeurt dit met de canary-methode. Hierbij wordt de nieuwe versie eerst maar aan een klein deel van de gebruikers getoond, bijvoorbeeld 10% of 20% Zo kan het bedrijf testen of alles goed werkt en feedback verzamelen, zonder dat meteen iedereen de update krijgt.

### CD tools

Een aantal tools voor het CD zijn,

* Jenkins
* TeamCity

WIP

## CI/CD pipeline?
***

Voor als ik tijd heb

## Voordelen van CI/CD
***

CI/CD heeft veel voordelen en helpt teams om sneller en beter software te maken. Een groot voordeel is dat nieuwe versies van een app of programma sneller beschikbaar zijn. Je hoeft niet meer langs verschillende teams zoals het test en release team om een update live te zetten, want veel stappen zijn geautomatiseerd. Ook hoef je zelf minder handmatig te testen, omdat de code automatisch gecontroleerd wordt bij elke aanpassing. Zo worden fouten sneller gevonden en opgelost. CI/CD zorgt ook voor tevreden klanten, omdat zij minder lang hoeven te wachten op verbeteringen of nieuwe functies in hun product. Tot slot bespaart CI/CD kosten, omdat je minder mensen nodig hebt voor het testen, bouwen en publiceren van code. Voor grote bedrijven betekent dit dat ze minder geld uitgeven aan salarissen en processen efficiënter kunnen maken.


## Documentatie deel 1
***

Voor een pipeline op te zetten moeten we eerst een app hebben natuurlijk. Ik gq dit doen door het voorbeeld aplicatie van docker te geruiken. Dit kunnen we makkelijk doen door naar https://github.com/docker/getting-started-app/tree/main te gaan en daar op de https link klikken die er komt als je op code klikt.

![afbeelding](https://github.com/user-attachments/assets/94afc477-a029-4ee4-b133-a2aa5148fdfe)

Als je dan nu vsCode opent kan je op "clone git repository" klikken en daar vanboven de link ingeven.

je maakt dan best een nieuwe map aan zoals dit.

![afbeelding](https://github.com/user-attachments/assets/8cbff280-293f-4fac-94dd-03b55db9f7c3)

Die kan je dan gebruiken voor jouw CI/CD pipeline.

![afbeelding](https://github.com/user-attachments/assets/30ec990d-dcce-437f-a12c-10b0a9301d55)

Als je dit ziet heeft het gewerkt!!

### Code koppelen aan jouw github repository
***

Je code in je repository zetten is niet zo moeilijk maar we hebben natuurlijk well eerst een nodig. Dit is gellukig ook niet zo moeilijk. We beginnen met de terminal te openen (liefst de terminal in vs code) 
Dit geef je in in de terminal.

![afbeelding](https://github.com/user-attachments/assets/792af548-b595-4539-8058-534050110aa3)

Als volgt geef je dit in om all jouw app bestanden toe te voegen.

![afbeelding](https://github.com/user-attachments/assets/750b4e2a-0554-4a2b-a174-2c374d7f3ded)

Nu we dit hebben kunnen we onze eerste commit doen door dit in te geven.

![afbeelding](https://github.com/user-attachments/assets/64828463-e882-46e0-b394-c91534ec87c9)

Ja kan dan zien hoeveel er veranderd is. Vergeet well niet om weldegelijk iets te veranderen anders kunnen we ook niets commiten.

![afbeelding](https://github.com/user-attachments/assets/114159de-dcb1-4bce-bcaa-edcf0d21c670)

Met het volgend comand maken we een branch main aan en als deze al bestaad hernoemt het de branch waar je op zit naar main. dit wordt gedaan omdat zonder branch je ook niks kan commiten. 

![afbeelding](https://github.com/user-attachments/assets/d871283f-656d-408d-a34a-ec0f0ff09527)

bij mij is er niet veel gebuirt omdat er all een main branch was.

Voor de volgende stap is het belangerijk dat als je de docker aplicatie hebt gepakt dat je de origin daarvan verwijdert. dit kan je doen door het volgen comande uit te voeren.

![afbeelding](https://github.com/user-attachments/assets/c3243b9a-13f5-436b-9390-0eea37b94c51)

Dit gaat er voor zorgen dat wij een origin kunnen maken en dan dieze naar onze github kunnen pushen.

Met dit comando ga je de origin toevoegen naar waar je code heen moet als dit gepushd wordt voor mij is dit.

![afbeelding](https://github.com/user-attachments/assets/1acc4447-826c-4e35-afea-9517ca61b60c)

Tenslotte moeten we de code nog naar github pushen dit kan makelijk door het volgend comand uit te voeren.

![afbeelding](https://github.com/user-attachments/assets/93158f28-a40e-46ff-943c-4151d7f50dbe)

Als alles gelukt is kan je naar het code gedeelte van jouw github gaan en dan kan je daar dan een overzicht krijgen van de code.

![afbeelding](https://github.com/user-attachments/assets/0adcf332-57f6-4f1e-b176-22bc1eea1192)

nu aleen nog de pipeline opzetten...

### CI/CD Pipeline opzetten

Een pipline opzetten is niet zo moeilijk maar er zijn well een paar dingen die we nodig hebben om te beginnen.

* De app van het puntje hierboven ik gebruik de docker get started app

* In de app hebben we een Dockerfile nodig deze is niet moeilijk om te maken voor meer uitleg over een Dockerfile klik dan [hier](https://github.com/jente862/IT-landscape/wiki/Docker#docker-file).


