# Docker

## Wat is docker?
***


Docker is een open-source softwareplatform voor het ontwikkelen, verzenden en draaien van applicaties in containers. Containers maken het gemakkelijker om applicaties consistent uit te voeren op verschillende systemen. Docker helpt ontwikkelaars om applicaties sneller te ontwikkelen en af te ronden, omdat containers snel kunnen worden gestart en gestopt. Docker gebruikt images om de benodigde software en afhankelijkheden te laden in containers. Nadat een container is gestopt, kan deze worden verwijderd, maar de image blijft beschikbaar voor hergebruik.

## Waarom wordt docker gebruikt?
***

Zoals hierboven vermeld, wordt Docker gebruikt door developers om hun applicaties sneller te maken en af te ronden, en omdat het op verschillende systemen consistent draait. Maar er zijn natuurlijk ook andere redenen waarom Docker gebruikt wordt. Docker-containers kunnen overal draaien, van laptops tot servers. Elke applicatie draait in zijn eigen container, wat goed is omdat er zo geen conflicten kunnen ontstaan. Ook kun je snel van versie wisselen, wat handig is voor het testen of als er iets misgaat. Bovendien gaat het verplaatsen van de container makkelijk; zo kun je bijvoorbeeld iets testen op je laptop en het daarna weer naar de server verplaatsen. De images die Docker gebruikt, maken het ook snel om applicaties te starten en te verwijderen, zonder dat je de software opnieuw hoeft te installeren.

## Docker History
***

Van een kleine start-up naar een wereldwijd succes
Docker werd in 2013 ontwikkeld door het Amerikaanse bedrijf dotCloud, onder leiding van Solomon Hykes. Het begon als een intern project maar groeide al heel snel uit tot een indrukwekkende technologie in softwareontwikkeling. Eerst maakte Docker gebruik van Linux Containers ([LXC](https://en.wikipedia.org/wiki/LXC)) als basis Maar vervangende deze later met hun eigen eigen container-engine genaamd libcontainer (nu bekend als [runc](https://en.wikipedia.org/wiki/Runc)) voor meer controle en flexibiliteit.


### Huidige toepassingen van Docker
***

Docker wordt gebruikt omdat het gemakkelijker is om software snel te ontwikkelen, testen en uit te voeren, zonder dat het uitmaakt waar je het draait. Het speelt een belangrijke rol in het sneller leveren van software en wordt vaak gebruikt voor microservices. Docker wordt ook nog vooral gebruikt omdat je makkelijk versies van andere projecten kan overnemen zonder dat je al de dependencies moet installeren, want die staan allemaal in je container. In 2025 telt Docker wereldwijd meer dan 7,3 miljoen gebruikers, en dat aantal blijft groeien. Deze populariteit is te danken aan de voortdurende innovatie binnen Docker en het feit dat het relatief weinig concurrentie heeft op het gebied van gebruiksvriendelijkheid en adoptie.


## Docker instalatie gids windows
***

Als u docker wilt installeren gaat u eerst naar de website zelf willen gaan via deze link (https://www.docker.com/products/docker-desktop/)
als u op de link klikt ziet u normaal gezien dit

![afbeelding](https://github.com/user-attachments/assets/561b5870-a6d3-4abb-b33d-eb72aa632158)

* klik op choose plan.

![afbeelding](https://github.com/user-attachments/assets/20303f71-2e8d-438e-abc5-d7e7e4628017)

* klik op het plan dat u wenst te kiezen (in deze gids gebruiken we de gratis versie van docker).
* Log in of maak een account aan indien u nog geen account hebt.

![afbeelding](https://github.com/user-attachments/assets/b967a5f3-0fbb-4942-8c40-beb51eca4c22)

na dat u heeft ingelogd zou u dit moeten krijgen.
Klik vervolgens op go to download.

![afbeelding](https://github.com/user-attachments/assets/e1124efb-0095-4bf3-92c5-49681f4d3996)

Klik op de OS waar u laptop/pc over beschikt

![afbeelding](https://github.com/user-attachments/assets/972f024f-be9b-4d69-8973-62dca6a7f2dd)

klik op het eerste, 
de download kan even duren 

![afbeelding](https://github.com/user-attachments/assets/5b585faf-61cf-4516-9d60-4e5e1c3e73d2)

Herstart je pc eens het installeren gedaan is

na dat je pc is herstart gaat docker normaal direct een aan gaan je hoeft niets aan te passes alles wat docker aanbied is de correcte optie

![afbeelding](https://github.com/user-attachments/assets/c7314b57-c409-44e8-80a6-9bdc75f7d9b6)

Log je opnieuw in
![afbeelding](https://github.com/user-attachments/assets/fe368e5d-b14c-4dac-8347-7939218dbbef)

als je dit ziet heb je alles correct gedaan en is docker geinstaleerd



## Basiscommando’s 
***

Docker heeft nog all veel commando's wat in het begin mishien wel overwhelming kan zijn. hier zijn all wat basis commando's om je op weg te lijden.
all deze commando's worden in een terminal uitgevoerd kijk naar de screenshots hieronder voor meer uitleg

### docker help 

![afbeelding](https://github.com/user-attachments/assets/bde78b10-5b3b-4df7-af9c-52944ef072ae)

docker help is een zeer handige commando die een groot deel de commando's toont maar ook je docker versie en nog veel meer. Dit is handig voor te weten wat er in docker is.

### Een image maken

Voor een image te maken hebben we eerst een repository nodig.

![image](https://github.com/user-attachments/assets/f2fe00b7-9492-404b-92a7-73a8f67da434)

gebruik het git clone https://github.com/docker/welcome-to-docker commando om de repository aan te maken voor de tutorial
switch naar de project directory waar deze repository zich bevind met dit cd welcome-to-docker commando.

![image](https://github.com/user-attachments/assets/74ac3cdf-be95-4828-ad17-8754c03ecc10)

met docker build -t welcome-to-docker . kunnen we nu onze image maken
even kort uitleg over hoe deze command werkt.
-vlaggen
* -t geeft de naam aan je image
* . zorgt ervoor dat docker weet waar het de image kan vinden

![image](https://github.com/user-attachments/assets/f406319b-9eda-4e6b-92f9-573f010ede4b)

het resultaat van dit commando eens uitgevoerd kan je nu als je naar de docker desktop app gaat zien dat er een image is gemaakt genaamd welkom-to-docker.

![image](https://github.com/user-attachments/assets/e75c3aa1-5bb9-4183-affc-9e9e4d431e08)

resultaat van het commando.

### container maken op basis van een bestaande image

![image](https://github.com/user-attachments/assets/63277d88-925e-4ea9-b7ad-ef34336b2db6)

docker run -it <ImageName> maakt een nieuwe Docker-container op basis van de opgegeven image en start deze container interactief.
de it in dit commando combineert 2 vlaggen
* i Houdt de standaard input open, zodat je interactief met de container kunt werken.
* t Maakt een soort terminal aan, zodat je een terminal krijgt om in de container te werken.

Dit commando draait de container en opent een interactieve sessie, waarbij je in de container kunt werken alsof je op een normale machine zit. Als je geen -it gebruikt, zal de container normaal op de achtergrond draaien zonder interactie.

![image](https://github.com/user-attachments/assets/04aacf97-5265-46bf-a4f3-abf1cd3af438)

hier kan je de error negeren 

![image](https://github.com/user-attachments/assets/beabcb6a-248a-49b3-a16a-36f92f2814e7)

commando zonder de -it 

### Image verwijderen

Als je een image maakt wil je die natuurlijk niet voor altijd bij houden. Een image verwijderen is heel makelijk. Met deze command docker rmi <image_name>
kan je image verwijderen met de naam dat je gegeven hebt. Het rmi in de commando staat voor remove image.

![image](https://github.com/user-attachments/assets/c3aec448-1986-42b5-a923-4dd532e64936)

Resultaat van het uitgevoerde commando. let wel op dat je geen image kan verwijderen als er nog een container aan het draaien is.

### Container verwijderen

Als je een container maakt ga je die ook uiteindelijk willen verwijderen. een container verwijderen is heel makkelijk. Met dit commando docker rm <container_name> kan je een container verwijderen met de naam dat je gegeven hebt. de rm staat voor remove

![afbeelding](https://github.com/user-attachments/assets/35060d84-006f-4ff5-a526-7e1157b0e7da)

Resultaat van het uitgevoerde commando. let wel op dat je geen container kan verwijderen als de container niet gestopt is.

### Image searchen en pullen

Een docker container heeft een image nodig en docker hub staat gelukkig vol met images met dit commando docker search <image_name> kan je makkelijk een image opzoeken via de terminal

![afbeelding](https://github.com/user-attachments/assets/2b8a6d02-0213-46c1-a188-edb58d76b9d7) 
![afbeelding](https://github.com/user-attachments/assets/ed85eaf9-c613-4702-9ed5-54b84c238a3e)


In de screenshots hierboven kunnen we zien dat in screenshot 1 er geen image met de naam gevonden is maar in screenshot 2 wel.
Eenmaal je een image hebt gevonden dat je wilt gebruiken kan je deze ook pullen om ze zelf te kunnen gebruiken met het commando docker pull <image_name>

![afbeelding](https://github.com/user-attachments/assets/f122941b-d83d-4847-be85-906cff011077)

In de screenshot wordt getoond dat het image succesvol is ge pulled en klaar is voor gebruik. Zodra de image gedownload is kan het gebruikt worden om container aan te maken

### Links

Er zijn nog veel andere commando's die je kan gebruiken. hier zijn een paar websites waar je meer gedetailleerde uitleg kan vinden over de docker commando's

* https://docs.docker.com/get-started/docker_cheatsheet.pdf Een cheatsheet voor de meest gebruikte commands.
* https://docs.docker.com/reference/cli/docker/ Voor een in depth uitleg over all de commando's en de mogelijkheden ervan.

## Docker compose
***

### Wat is Docker compose?
***

Docker Compose is een tool die wordt gebruikt voor het beheren en configureren van meerdere containers via één enkel bestand genaamd docker-compose.yml.
Zonder Docker Compose zou je voor elke container een apart commando moeten uitvoeren. Bijvoorbeeld: als je een website hebt met een webserver en een database, heb je meerdere containers nodig. Dit maakt het minder overzichtelijk en moeilijker te beheren.
Het doel van het docker-compose.yml-bestand is om al je containers op één centrale plek te configureren, zodat je ze eenvoudig samen kunt opstarten, beheren en stoppen.


### Hoe maak je een Docker compose bestand?
***

Een Docker Compose-bestand maken is eigenlijk niet zo moeilijk. Het eerste dat je moet doen, is je project of app openen in je favoriete code-editor (ik gebruik VS Code). Vervolgens maak je gewoon een nieuw bestand aan in je projectmap, genaamd docker-compose.yml (je kunt ook .yaml gebruiken als je dat liever hebt). Dit bestand zou er ongeveer zo uit moeten zien:

![afbeelding](https://github.com/user-attachments/assets/2b2accb1-5e17-4e8d-b73b-dac0fcc1e08d)


### Docker compose inhoud

Nu we weten hoe je een docker compose bestand moet maken is het natuurlijk ook belangrijk dat je weet wat er in moet en hoe het werkt.
Ik leg stap voor stap uit hoe het werkt en wat je moet doen.
Dit is een voorbeeld van een docker compose bestand. 

![afbeelding](https://github.com/user-attachments/assets/df1da32d-d1d9-40c4-835a-b8d8faa2d6ba)

In het voorbeeld dat ik laat zien hoe je een compose bestand maakt dat voor ons 2 containers maakt 1 voor onze mongoDB database en 1 voor de app die ik maak. Ook maakt het een database genaamd jentedb en zorgt her ervoor dat deze ook gegevens kan bijhouden omdat we docker volumes gebruiken.

Nu ga ik stap voor stap uitleggen wat elke regel doet en waarom ik het gebruikt heb.

* `version: "3.8"`

Dit is voor de versie van docker compose dat je wilt gebruiken. Ik gebruik 3.8 omdat dit de meest gebruikte versie is. De nieuwste versie dat je kan gebruiken is 3.9. Ook is deze lijn niet verplicht in je docker compose bestand als je geen versie geeft gaat docker de nieuwste versie van docker compose nemen.

* `services:`

In services geef je all jouw containers die je wilt maken en configureren in als je het buiten services zet gaat er ook geen container gemaakt kunnen worden en geen database kunnen worden opgezet.

* `web:` en `mongodb`

Dit zijn de 2 services die wij gaan maken binnen ons docker compose bestand. web is voor heel onze app in een container te steken zodat we deze kunnen draaien via docker. mongodb is voor de database die we gaan maken. Onder deze lijnen code komt alles wat je gaat configureren binnen in de services bijvoorbeeld in mongodb maken we gebruik van volumes wat we in web niet doen.

* `build: .`

Wat build doet is 

* `container_name:`

Deze lijn code spreekt voor zichzelf je geeft hier in welke naam jij wilt gebruiken voor jouw docker container. Mijn container noemt bijvoorbeeld jente-frontend.

* `ports:`

Wat ports doet is Docker vertellen welke poort je app gebruikt binnen de container en welke poort je op je systeem wil gebruiken. In mijn geval betekent "2025:2025" dat de app op poort 2025 draait zowel binnen de container als op mijn computer. In mongo is dit standaard "27017:27017".

* `command: ["npm", "start"]`

Je kent npm start waarschijnlijk wel als je met Node.js werkt. Wat deze lijn code doet, is het commando npm start uitvoeren binnen de container. De komma tussen npm en start zorgt ervoor dat er tussen de 2 een spatie staat. Het commando npm start start je server zodat je naar localhost kunt gaan en je app kunt bekijken.

* `volumes:`

Dit maakt voor ons een docker volume aan die we nodig hebben voor het opslaan van data binnen onze database. Onder de lijn code geef je het pad in waar het dit volume moet gaan mounten in de container. Meer info over docker volumes kan je in het database deel vinden van de wiki of klik [hier](https://github.com/jente862/IT-landscape/wiki/Mongo-DB#docker-volumes).

* `MONGO_INITDB_DATABASE:`

Deze lijn code maakt voor ons een mongoDB database aan. je geeft hier ook all direct een naam mee hoe je deze database wilt noemen. Ik heb mijn database jentedb genoemt.

* `volumes:
  mongo-data:`

Deze lijn code zorgt ervoor dat de volume dat we eerder in de code hebben gemaakt dat deze gemount wordt aan de MongoDB container. Zonder dit worden er geen gegevens opgeslagen als we onze docker container voor mongoDB herstarten of verwijderen.

Nu je alles hebt van je file will je deze natuurlijk ook starten dit kan je doen door het volgend comand in je cli in te geven.

* `docker-compose up -d`

Wat dit doet is de container of containers als je meerdere hebt starten. Zorg er well voor dat je in de just directory zit anders gebeurt er niets. De -d staat betekent dat de container in de achtergrond draait dit comand is optioneel en moet je dus niet gebruiken.

![afbeelding](https://github.com/user-attachments/assets/13cbf294-09f7-4360-975a-903fa1bbee12)
 
Voorbeeld van hoe het er uit ziet. Let wel op dat je in de juiste directory zit!!



### Wat is YAML?
***

We gebruiken in on docker compose bestand .yml of .yaml dus het is goed om te weten wat yaml is als je bestand eventueel wilt uitbrijden of als je met YAML gaat willen werken in de toekomst.
.yml of .yaml staat voor "YAML Ain’t Markup Language." Dit betekent dat YAML bedoeld is voor data en niet voor documenten. YAML is ontworpen om mensvriendelijk en gemakkelijk leesbaar te zijn. YAML maakt gebruik van inspringing (indentatie) om de structuur van de gegevens aan te geven dit maakt het meer begrijpbaar als je er naar kijkt. 
YAML wordt voornamelijk gebruikt omdat het beter leesbaar is dan bijvoorbeeld JSON, door de eenvoudigere syntax en het gebruik van inspringing in plaats van haakjes en komma’s zoals in JSON. Ook werkt YAML met datatypes zoals onder andere lists, ints, bools, ... dit kan je ook niet doen in JSON omdat daar alles wordt gelezen als een string. Een voorbeel van hoe YAML er uitziet ziet er zo uit.

![afbeelding](https://github.com/user-attachments/assets/1412f1b2-5daa-4972-98d4-c20bae597a49)

Zoals je kan zien is YAML heel eenvoudig en werkt met meerde datatypes zoals bool en int ook kan je commentaar toevoegen wat je in JSON niet kan.
Meer informatie over YAML kun je hier vinden: https://www.cert2connect.com/nl/publicaties/c2c-wiki/yaml



## Docker file
***


### Wat is een dockerfile?
***

Een Dockerfile is waar alles mee begint in Docker. Een Dockerfile is eigenlijk gewoon een tekstbestand waarin staat wat er moet gebeuren om de image te maken. Het resultaat van het bouwen van een Dockerfile is een Docker-image, en op basis van die image kan een container worden gedraaid. Je kan er een beetje over denken als de blauwprint voor de image.

### Dockerfile maken
***

Vooraleer we kunnen beginnen met een dockerfile maken zorg dat je eerst [Node.js](https://nodejs.org/en) hebt geeinstaleerd zonder dit gaat de file niet kunnen werken.

### Hoe maak je een docker file??

Een docker file maken doe je gewoon door in je project een nieuw bestand te maken genaamd Dockerfile opgepast want de spellening moet correct zijn en is hoofdletter gevoelig.

![afbeelding](https://github.com/user-attachments/assets/3f3236d2-1de5-451e-baa0-8e5d8a1985cc) (zo ziet het er uit)

### Wat doet alles in de Dockerfile?

Ik ga regel per regel uitleggen hoe we een Dockerfile maken en wat de regels code juist doen.

**Regel 1**

![afbeelding](https://github.com/user-attachments/assets/dab23e72-cdc8-416b-b5e7-f96443b188ae)

Dit is de versie van node dat we gaan gebruiken. Ik gebruik versie 18 omdat dit een lts (long time support) versie is je kan ook meer recentere versies van node gebruiken maar die zijn meestal nog niet lts.

**Regel 2**

![afbeelding](https://github.com/user-attachments/assets/d5b50ed8-69a1-4e17-9c54-1ee81a6bec25)

Hier geef je de naam in van jouw workdirectory AKA de naam dat je aan je folder hebt gegeven waar je app in staat. In mijn geval is dit school-stuff.

**Regel 3**

![afbeelding](https://github.com/user-attachments/assets/e8149cf6-4d26-4180-9824-7daaec67b968)

Hier geef je all de depenencies dat in je app zitten. Dit doen we omdat we als we een container runnen deze niet via de comand line in kunnen geven en omdat het ook ons tijd bespaart. 

**Regel 4**

![afbeelding](https://github.com/user-attachments/assets/68a3fd4b-437b-485a-a5be-ee701a385c33)

Deze regel zorgt ervoor dat Node.js word geeinstaleerd want zonder node.js gaat de app ook niet kunnen runnen natuurlijk.

**Regel 5**

![afbeelding](https://github.com/user-attachments/assets/208d15c3-a1ab-467d-a596-a600fc8513ce)

Dit kopieert all de bestanden dat in je app zit en gooit deze mee in de container.

**Regel 6**

![afbeelding](https://github.com/user-attachments/assets/d3b833b1-17e3-479d-9b1c-e6ad869d7478)

Hier geef je de poort in dat je app gebruikt in mijn voorbeeld is dit 2025 maar dat kan voor iedereen anders zijn kijk dit zeker na!!

**Regel 7**

![afbeelding](https://github.com/user-attachments/assets/b98261ec-9c5c-4d27-8c51-c82f46b3a083)

Deze regel zorgt ervoor dat als je de container runt de applicatie ook meteen opstart door in je cmd (comandline) "start" in te geven wat een basis commando is in node.js dat ervoor zorgt dat je app gaat runnen.

![afbeelding](https://github.com/user-attachments/assets/03582995-252e-4d19-a66e-0eebd9318f8b)

Dit is hoe je Dockerfile er nu uit moet zien.