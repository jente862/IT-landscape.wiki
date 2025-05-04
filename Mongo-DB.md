# MongoDB

## Wat is MongoDB?

MongoDB is een opensource document georienteerde noSql database. MongoDB slaat gegevens op in documenten die een JSON achtige structuur ([BSON](https://nl.wikipedia.org/wiki/BSON)) hebben.

## Voordelen van een noSQL database

Het voordeel aan een noSQL database (zoals mongoDB) is dat het meer dan gewoon SQL is. sommige noSQl databases zijn sneller dan een normale SQL database. maar ook meer shaalbaar en flexibel wat voor betere prestaties zorgt. Ook is een noSQl simpeler er zijn bijvoorbeeld geen joins dit doen ze door gegevens in 1 document op te slaan.

## Praktishe toepassingen van MongoDB

Wip

## Instalatie gids voor MongoDB via docker

Je kan MongoDB ook via een docker container runnen. dit is de simpelste en snelste manier om op weg te gaan met MongoDB. In deze gids leg ik stap voor stap uit hoe jij dit kunt doen! Het is ijgenlijk heel simpel het enigste wat je moet doen is deze comand in je cmd of powershell stoppen.

![afbeelding](https://github.com/user-attachments/assets/13b17fa6-9ccb-4549-b107-0d50bb22d60f)

Nu rap even uitleggen wat het comand dat ik net heb getoont doet.
En vergeet ook niet Docker Desktop op te starten anders gaat het command niet lukken.

* docker run

docker run is het basis comando voor je container op te starten

* --name jentedb

dit is de naam van de database

* -d

dit betekent dat je de container in de detached modus runt wat dit betekent is dat we verder kunnen met de cmd en dat de container in de achtergrond verder draait.

* -p 27017:27017

dit is het poort waarop de server draait 27017 is de standaard poort van Mongo dus ik raad aan hier niets aan te veranderen.

* -e MONGO_INITDB_ROOT_USERNAME=jente

Dit is de beheerdersnaam van de van de database meestal is dit admin

* -e MONGO_INITDB_ROOT_PASSWORD=paswoordvanjente

dit is het wachtwoord van de database

* mongo

Dit is de naam van de image, De mongo image is het officielle MongoDB Docker-image die je gebruikt om de container te draaien.

Meshien heb je all gemerkt dat als je naar de localhost surft er niks gebeurt. Dit komt omdat we eerst nog de MongoDB shell moeten installeren dit kan je makkelijk doen door [hier](https://downloads.mongodb.com/compass/mongosh-2.5.0-x64.msi) te klikken. 
Nu we dit hebben gedaan kunnen we deze command in onze command line uitvoeren 

![afbeelding](https://github.com/user-attachments/assets/7dfa03c5-1b29-43ad-bbff-f473455ec52c)

Als alles is geeinstalleerd zou je dit moeten zien.

![afbeelding](https://github.com/user-attachments/assets/eb8bfa63-c4c7-4191-93eb-0de8efae2032)

Dit nu ben je verbonden met MongoDB


## Instalatie gids voor MongoDb atlas (cloud versie)

Voor dat we kunnen beginen werken met MongoDB moeten we natuurlijk eerst installeren. ik ga stap voor stap uitleggen hoe je dat moet doen!
surf eerst naar de MongoDB site (of klik [hier](https://www.mongodb.com/products/platform/atlas-database)). als je dat hebt gedaan ga je op de 'get started knop moeten klikken.

![afbeelding](https://github.com/user-attachments/assets/864b04db-0ae2-43c2-84ac-08a17682c97b) (Die ziet er zo uit)

En vervolgens log je je in.

Eens je dat gedaan hebt zou je normaal dit moeten zien

![afbeelding](https://github.com/user-attachments/assets/a7e5b4be-98ec-43f3-87bf-bc285dbd2ca4) (Je vult hier in wat het beste voor jouw past)

Hier kies je welke cluster je wilt.

![afbeelding](https://github.com/user-attachments/assets/4d7cff17-4df7-4a5b-9258-e73d9b9834ee) (Ik heb voor de gratis versie gekozen)

Vergeet ook niet je database te configureren met een naam, provider, de regio waar het zich moet bevinden en optioneel ook tags

![afbeelding](https://github.com/user-attachments/assets/e7c3f445-9f61-4f57-b844-c17b4ded08a4) (ik heb voor nederland gekozen omdat deze het dichts bij mij is)

En vervolgens klik je rechts van onder op 'Create deployment'

![afbeelding](https://github.com/user-attachments/assets/bd4d0de5-8e48-4013-bbef-97eccd3e1214)

Als je dat hebt gedaan ga je normaal een pop-up krijgen waar ze in vragen om een user aan te maken.

![afbeelding](https://github.com/user-attachments/assets/08265c99-5260-48f8-9fdc-d7a0bc9f3761)

Vervolgens gaan ze je vragen hoe je met je database wilt connecteren. In deze gids heb ik voor de shell versie gekozen. 

![afbeelding](https://github.com/user-attachments/assets/d27f07e2-928b-42f5-b7b6-be7938b692c1)

Als je op shell klikt ga je zien dat je eerst nog MongoDB shell moet installeren. Dat doe je door op de knop te duwen die er staat. je kan ook [hier](https://downloads.mongodb.com/compass/mongosh-2.5.0-win32-x64.zip) klikken als je windows hebt en het via de installer wilt installeren.

![afbeelding](https://github.com/user-attachments/assets/8470937c-e417-4c3c-a8a8-99bc5752b3f0)

Eens dat is gedaan zou je je database hier moeten zien.

![afbeelding](https://github.com/user-attachments/assets/426b8c11-dea8-4804-a6f3-f8e2c85f056c)

zo ver de gids Hopelijk is alles gelukt!!









## Beheer

