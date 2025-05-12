# MongoDB

## Wat is MongoDB?
***

MongoDB is gemaakt door een amerikaans bedrijf genaamd 10gen (hernoemd naar mongoDB inc in 2013) maar wat is mongoDB nu ijgenlijk?
MongoDB is een opensource document georienteerde noSql database. MongoDB slaat gegevens op in documenten die een JSON achtige structuur ([BSON](https://nl.wikipedia.org/wiki/BSON)) hebben. Tegen woordig staat mongoDB bekend voor zijn flexibilitijt shaalbaarhijd en high performance.

## Wat is noSQL
***

De term NoSQL verwijst naar niet-relationele databases, zoals MongoDB. Dit betekent dat de manier waarop data wordt opgeslagen verschilt van relationele databases. In een relationele database (SQL) sla je gegevens opgeslagen in tabellen, terwijl NoSQL vaak werkt met documenten of objecten. Hierdoor zijn joins meestal niet nodig. Je kunt nog steeds zoekopdrachten (queries) uitvoeren, maar de manier waarop dat gebeurt hang aff van de type NoSQL-database die je gebruikt. Omdat de data vaak in één document staat, is het sneller op te halen en eenvoudiger te lezen voor mensen die de database bekijken. Veel NoSQL-databases gebruiken JSON (of een vergelijkbaar formaat) om gegevens op te slaan.


## Voordelen van een noSQL database
***

het voordeel aan een NoSQL-database (zoals MongoDB) is vaak sneller dan een gewone relationele database (SQL). NoSQL is ook beter schaalbaar en flexibeler wat helpt bij goede prestaties als je project groeit of veel data gebruikt.
In plaats van tabellen met vaste schemas werkt NoSQL met documenten. Hierdoor zijn geen joins nodig en staat alle informatie vaak in één document. Dit maakt het werken met data sneller en makkelijker.
NoSQL-databases zijn daarom erg geschikt voor apps die veel data verwerken, zoals games of sociale netwerken.


## Praktishe toepassingen van MongoDB
***

MongoDB wordt vaak gebruikt voor het bouwen van grote en schaalbare applicaties in de IT-wereld. Denk bijvoorbeeld aan games of social media-platforms die enorme hoeveelheden data verwerken. Een voordeel van MongoDB is dat je JavaScript kunt gebruiken in functies en aggregatiefuncties, die je direct naar de database kunt sturen. Daarnaast maakt MongoDB het gemakkelijk om data over meerdere servers te verdelen dankzij ingebouwde ondersteuning voor sharding en replica sets. MongoDB ondersteunt ook meerdere programmeertalen, zoals Python, Java, Node.js en C#, wat het zeer gebruiksvriendelijk maakt voor ontwikkelteams. Veel bedrijven kiezen voor MongoDB vanwege de schaalbaarheid en flexibiliteit, wat op de lange termijn kosten kan besparen op het gebied van hardware-upgrades.

## Instalatie gids voor MongoDB via docker
***


Je kan MongoDB ook via een docker container runnen. dit is de simpelste en snelste manier om op weg te gaan met MongoDB. In deze gids leg ik stap voor stap uit hoe jij dit kunt doen! Het is ijgenlijk heel simpel het enigste wat je moet doen is deze comand in je cmd of powershell stoppen. 

![afbeelding](https://github.com/user-attachments/assets/13b17fa6-9ccb-4549-b107-0d50bb22d60f)

Nu rap even uitleggen wat het comand dat ik net heb getoont doet.
En vergeet ook niet Docker Desktop op te starten anders gaat het command niet lukken.

* `docker run`

docker run is het basis comando voor je container op te starten

* `--name jentedb`

dit is de naam van de database

* `-d`

dit betekent dat je de container in de detached modus runt wat dit betekent is dat we verder kunnen met de cmd en dat de container in de achtergrond verder draait.

* `-p 27017:27017`

dit is het poort waarop de server draait 27017 is de standaard poort van Mongo dus ik raad aan hier niets aan te veranderen.

* `-e MONGO_INITDB_ROOT_USERNAME=jente`

Dit is de beheerdersnaam van de van de database meestal is dit admin

* `-e MONGO_INITDB_ROOT_PASSWORD=paswoordvanjente`

dit is het wachtwoord van de database

* `mongo`

Dit is de naam van de image, De mongo image is het officielle MongoDB Docker-image die je gebruikt om de container te draaien.

Meshien heb je all gemerkt dat als je naar de localhost surft er niks gebeurt. Dit komt omdat we eerst nog de MongoDB shell moeten installeren dit kan je makkelijk doen door [hier](https://downloads.mongodb.com/compass/mongosh-2.5.0-x64.msi) te klikken. 
Nu we dit hebben gedaan kunnen we deze command in onze command line uitvoeren 

![afbeelding](https://github.com/user-attachments/assets/7dfa03c5-1b29-43ad-bbff-f473455ec52c)

Als alles is geeinstalleerd zou je dit moeten zien.

![afbeelding](https://github.com/user-attachments/assets/eb8bfa63-c4c7-4191-93eb-0de8efae2032)

Dit nu ben je verbonden met MongoDB

## Docker comandos voor het beheren van je MongoDB container

***


Als je met docker werkt is het belangerijk dat je toch well de basis comandos kent omdat je zo vlot kunt werken comandos zoals je database opstarten. hertstarten, backup maken en afsluiten zijn een aantal voorbeelden van comandos die ik ga uitleggen

* database(container) opstarten

als je met docker werkt kan je via de cli dit ingeven voor je database op te starten

![afbeelding](https://github.com/user-attachments/assets/2324e6f8-d875-453e-ae8d-d4acbdc41d1c) 

in plaats van jentedb geef je de naam in van jouw database. Als je de correcte naam hebt gegeven kan je het comando `docker ps` ingeven op je cli om een over zicht te krijgen van all je actieve containers. Je zou je container opnieuw in de lijst van actieve containers moeten zien staan.

* database(container) afsluiten

Een container aflsuiten is even simpel als een opstarten. Een container afsluiten doe je als volgt.

![afbeelding](https://github.com/user-attachments/assets/4edc7ad0-aa93-4c76-8d22-be7945a24196)

in plaats van jentedb geef je de naam in van jouw database. Als je de correcte naam hebt gegeven kan je het comando `docker ps` ingeven op je cli om een over zicht te krijgen van all je actieve containers. Jouw container zou hier niet in mogen staan.

* database(container) herstarten

Als je je database hebt geupdate kan het well is zijn dat he deze ook gaat willen herstarten voor je updates te zien. dit doe je met het volgend command.

![afbeelding](https://github.com/user-attachments/assets/ae0b9deb-9a38-42ad-92bd-1733c7ce3813)

in plaats van jentedb geef je de naam in van jouw database. Als je de correcte naam hebt gegeven kan je het comando `docker ps` ingeven op je cli om een over zicht te krijgen van all je actieve containers.

*  toegang te krijgen tot de MongoDB shell in je container

Je kan via de cli ook toegan krijgen en werken in je database zelf. je kan bijvoorbeeld queries uitvoeren. De mongoDB shell wordt ook wel mongosh genoemt.
de command dat je uit moet voeren om hier in te graken is als volgt.

![afbeelding](https://github.com/user-attachments/assets/621ca7b9-99b1-4145-8d0c-e204a5df77f0)

Wat doet dit comand nu? 

* `docker exec`

Met docker exec kan je toegang krijgen tot  de container en een commando of programma uitvoeren in de containeromgeving, zonder dat je in de container zelf hoeft te gaan.

* `-it`

-it bestaat ijgenlijk uit 2 delen  het `-i` gedeelte dat er voor zorgt dat je een interactieve sessie opent de i staat voor interactrive.
Het 2e deel het `t` gedeelte maakt een terminal binnenin je terminal dit is nodig om met je mongoDB shell te werken.

* `jentedb`

Dit is gewoon de naam van de container deze vervang je best met je eigen naam.

* `mongosh`

mongosh is ijgenlijk gewoon de mongoDB shell die je opent hiermee ga je dus je database mee kunnen beheren. Dit zorgt er ook voor dat je je queries kan uitvoeren en ook dingen in je database aanmaken.

Als je het comando hebt gedaan zouw je normaal dit moeten zien
 
![afbeelding](https://github.com/user-attachments/assets/49943774-9a5e-4afe-a6f0-0f9699f89ed3)

Hier kan je informatie zien zoals de log ID, de port waarmee je conecteert, de versie van mongoDB waar je momenteel op zit, de versie van mongosh waar je momenteel op zit en helemaal onderaan in je cli zouw je dit moeten zien.

![afbeelding](https://github.com/user-attachments/assets/a8ef145c-1abf-45df-90e5-210f5c405e09)

`test` hier kan je all je comands uitvoeren zoals queries op je database.


## Instalatie gids voor MongoDb atlas (cloud versie)

***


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









## Basis beheer acties

***


???

## Docker volumes

***


Docker volumes zijn een manier om de data van je container op te slaan buiten de container zelf. Zodat de gegevens opgeslagen blijven waneer de container stopt. Als je dit niet gebruikt wordt de data verloren eens je je database of te well container stopt. Je kan ook niet nog een volume aan een container toevoegen dus doe dit voor je een maakt!! wat je wel kan doen is een volume maken en hierna een container aan verwijzen waneer je een maakt. Je kan ook rechtstreeks een volume maken waneer je de container aan het maken bent.

### Hoe werkt dockervolumes in de context van MongoDB

Waneer je een MongoDB database maakt will je natuurlijk dat je gegevens opgeslagen wordt buiten je container. Met docker volumes houw je je gegevens bij zelfs all verwijder je de container. Zolang je de volume hebt heb je je data.

### Hoe maak je een docker volume 

Als je de volume op voorand will maken kan je dit comando gebruiken

![afbeelding](https://github.com/user-attachments/assets/da3d4245-5f9e-460c-bbc8-d66b9733f6d1) (vervang de jentevolume met de naam dat jij je volume wilt geven)

**Waarom zouw je ooit op voorand een volume maken?**

Meestal doe je dit als je data hebt die je aan meerdere container wilt geven. Of als je al je data hebt en deze op voorand in je volume wilt steken.
Als je een volume hebt met de data dat je er in hebt gestoken hebt of je hebt een lege volume kan je deze bij het aanmaken van je container toevoegen.
Dit doe je met het volgend comando.


Als je een volume wilt maken bij het maken van je container kan je dit redelijk makelijk doen met dit comando.

![afbeelding](https://github.com/user-attachments/assets/6cba1a6e-1e67-49f7-9c86-f076e441238b)

Nu nog even uitleggen wat dit comando doet.

* `Docker run`

Dit comando zouw je ondertussen all moeten kennen het is het comando dat een container voor je aanmaakt.

* `-d`

dit betekent dat de container draait in de achtergrond zodat wij verder kunnen werken in de terminall.

* `--name jentecontainer`

dit is gewoon de naam van je container vervang jentecontainer met de naam die jij wilt gebruiken.

* `--mount source=jentevolume`

dit comando is optioneel wat het doet is het maakt een volume voor je aan met de naam jentevolume dit hoef je in principe niet te doen want docker maakt automatish een volume voor je aan als je een container maakt. Waarom heb ik dit dan well gedaan? Ik heb het gedaan omdat de naam dat docker aan je volume zouw geven heel moeilijk is om te lezen daarom heb ik voor een simpele naam gekozen.

* `target=/data/db`

Dit is het pad waar jouw data wordt opgeslagen van het volume dat je aan het maken bent.

* `mongo`

Ten slotto hebben we dit nog. mongo is de image die we nodig hebben om onze database te maken.

Voor meer uitgebrijde informatie over docker volumes klik dan [hier](https://docs.docker.com/engine/storage/volumes/).





