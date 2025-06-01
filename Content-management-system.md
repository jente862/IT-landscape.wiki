# Drupal
## Wat is drupal?
***


Drupal is een open-source contentmanagementsysteem (CMS) waarmee je dynamische websites kunt maken. Een CMS zoals Drupal maakt het bouwen van websites veel eenvoudiger, omdat je geen uitgebreide technische kennis nodig hebt om zelf een website te maken. Dit maakt Drupal aantrekkelijk voor zowel beginners als gevorderden. Drupal biedt ook verschillende sjablonen en thema's die je kunnen helpen om snel aan de slag te gaan. Omdat Drupal een grote en actieve community heeft, zijn er veel gratis modules, thema's en andere hulpmiddelen beschikbaar die je kunt gebruiken. Je hoeft niet per se gebruik te maken van deze gratis opties, maar ze kunnen je wel tijd en moeite besparen. Als je liever alles zelf bouwt en volledige controle hebt over je website, kun je dat ook doen.

## Waarom ik voor drupal gekozen heb
***


Ik heb voor drupal gekozen omdat het een van de grotere cms's is dat is goed omdat dat betekent dat er ook een grootte community is waardoor als ik een probleem zou hebben makkelijker een oplossing kan vinden, maar ook omdat er veel add ons zijn die gemaakt zijn door die zelfde community.
Het is natuurlijk ook fijn dat drupal door een belg is gemaakt.

een aantal websites dat drupal gebruiken waar je waarschijnlijk van hebt gehoord.
*  [Nasa](https://www.nasa.gov/)
* [Tesla](https://www.tesla.com/)
* [Emmys](https://www.emmys.com/)
* [Oxford](https://www.ox.ac.uk/)

Fun fact de website van [UCLL](https://www.ucll.be/nl) is ook gemaakt in drupal!! wil je nog meer leuke websites die drupal gebruiken? dan kan je [hier](https://anyforsoft.com/blog/23-famous-drupal-websites/) terecht

## Mijn cv pagina
***

### Opstart instructies compose
***

Als je jouw website wilt maken of in mijn geval een cv pagina met drupal zijn er 2 manieren 1 via de cli en 1 via visual studio code met docker compose.
Als je vscode gebruikt heb je de mogelijkheid om custom themas en components te maken wat je in de cli niet kan doen. Ook vind ik het meer overzichtelijk om alles bij te houden in een simpel bestand. In deze gids werk ik met de vscode manier als je hier niet mee wilt werken en de cli gebruiken kijk dan hier op deze website [HIER MOET NOG DE CORRECTE LINK](https://hub.docker.com/_/drupal). Open all vast je vscode en als alles opgestart is maak je een compose bestand aan genaamd `compose.yml` of (yaml). Dit ziet er zo uit.

![afbeelding](https://github.com/user-attachments/assets/aa3de087-e92b-40fd-a11f-bacd7e886902)

als je het bestand hebt gemaakt gaat er natuurlijk ook inhoud moeten zijn. Ik ga stap voor stap uitleggen wat ik in mijn compose bestand heb en wat het doet. Zo ziet het volledige bestand er uit dat je nodig gaat hebben.

![afbeelding](https://github.com/user-attachments/assets/f9f2d9ab-7737-4bf6-a271-af7ff2cc3b30)

Meer info over hoe een docker compose bestand in elkaar zit kan je naar het docker compose gedeelte van die wiki gaan dit gedeelte kan je [hier](https://github.com/jente862/IT-landscape/wiki/Docker#docker-compose) vinden.

Vergeet zeker niet je Docker Desktop te openen anders kunnen er ook geen containers gemaakt worden.
Nu je weet wat we gedaan hebben en hoe het in elkaar zit kunnen we beginnen met onze applicatie op te starten. Het commando dat je moet ingeven om je app te starten is `docker-compose up` wat dit commando doet is alles wat in je compose file staat lezen en uitvoeren. Als je dit hebt gedaan en het is gelukt zou je dit moeten zien.

![afbeelding](https://github.com/user-attachments/assets/3d57dc04-9808-469c-a621-9e29f8b82a7e)

Het kan even duren voor dat alles installed is. Nu als dat klaar is kan je naar "http://localhost:8080" surfen.
als je wilt kijken of je containers wel draaien en of alles gelukt is kan je even Docker Desktop openen.

### Drupal instellen
***

Hopelijk is de gids hierboven vlot verlopen en heb je alles werken gekregen. Als je surft naar "http://localhost:8080" zou je normaal dit moeten zien.

* Stap 1

![afbeelding](https://github.com/user-attachments/assets/90d08c80-1db8-4477-b0f3-5d3f854062e6)

Je geeft hier je taalvoorkeur in en klikt dan op continue.

* Stap 2

![afbeelding](https://github.com/user-attachments/assets/0001978e-7bc8-4244-ad8e-82d55cef6254)

Voor deze gids gebruik ik de standaard installatie deze is ook het beste voor beginners. Je kan zelf natuurlijk kiezen wat je pakt. Als je dat hebt gedaan klik je op "Opslaan en doorgaan".

* Stap 3

![afbeelding](https://github.com/user-attachments/assets/de121c1b-f3b7-485d-b163-ecca3041d2d3)

Je geeft hier in welk database je gebruikt en ook de naam, gebruikers naam en wachtwoord dit staat in je compose file die we eerder aangemaakt hebben.

![afbeelding](https://github.com/user-attachments/assets/63ff3c70-6db5-465d-9756-77a229b1fa9c)

Je kan dit gerust in volgorde ingeven. Pak natuurlijk wel wat jij hebt gepakt en niet het mijne.
Als uigebrijde opties open klikt kan je zien dat je daar ook een host kan ingeven. Je geeft hier best gewoon de naam van je database container in. De rest kan je hetzelfde houden.

* stap 4

![afbeelding](https://github.com/user-attachments/assets/f78c6742-1a2b-4145-93d1-f135bb45c22b)

je kan hier zelf ingeven wat je wilt zoals de naam, email van de website een sterk wachtwoord en ook je tijd zone. Voor naam heb ik gepakt "jente zijn cv" omdat de website dat ik ga maken gewoon mijn cv gaat zijn. Als je een leuke naam hebt bedacht voor je website kan je gewoon op opslaan en doorgaan klikken.

**Dat was het**

![afbeelding](https://github.com/user-attachments/assets/377b401f-836b-4d7a-9e7b-a1e78e1f51d0)

Zo simpel is het om een website te krijgen met drupal als alles gelukt is zou je rechts vanboven de naam van je website moeten kunnen zien en ook je gebruikersnaam.


### Handige bronnen als je vast zit
***

Met drupal leren werken in niet zo simpel hier zijn een aantal bronnen om je opgang te helpen voor als je vast zit of problemen hebt.

https://new.drupal.org/docs/drupal-cms Dit is de officieele website van drupal zelf

https://drupalize.me/ Op drupalize kan je SUPER veel informatie vinden over drupal met uitgebreide tutorials die je kan volgen om makkelijk op gang te raken.

https://drupal.stackexchange.com/ Dit is meer een qna achtige website waar je vragen over drupal kan stellen waar andere personen dan op kunnen antwoorden. Ik heb deze website niet gebruikt maar het is well is handig om er naar te kijken.

### Stap voor stap instructies voor het maken van de cv pagina
***

Met de basis layout ben je natuurlijk niet veel. Gelukkig is dit allemaal aanpasbaar naar wat je wilt in deze gids toon ik hoe ik stap voor stap mijn cv pagina heb gemaakt.

![afbeelding](https://github.com/user-attachments/assets/14a63c60-e83e-4443-97aa-0951f2396de5)

Je hebt deze knoppen waarschijnlijk all gezien maar wat doen ze nu eigenlijk? het kan nog all veel lijken en mishien niet allemaal even duidelijk daarom leg ik het stap voor stap uit. Of toch de gene dat ik heb gebruikt


### Inhoud 
***

![afbeelding](https://github.com/user-attachments/assets/0dbcbb3f-b420-46a6-942e-041fe0ad1ea3)

Op de inhoud pagina kan je inhoud toevoegen aan je website zoals artikels, blokken, en zelfs hele pagina's. We zullen eerst beginnen met een artikel toe te voegen aan onze site.

![afbeelding](https://github.com/user-attachments/assets/cb0128b5-acab-4230-bdbb-dc472c135bfa)

Ik wil graag wat uitleg over de site als je het bezoekt. Ik heb het een gepaste tittel gegeven en aangeduid dat het een artikel moet zijn dus nu kan ik op de "Inhoud toevoegen" knop klikken.

![afbeelding](https://github.com/user-attachments/assets/28068589-57a3-42ba-a10e-1afdd8d98ab7)

Hier maak ik dan het artikel. Zoals je ziet is het niet super uitgebreid maar als voorbeeld denk ik dat het wel ok is. Je hebt opties voor de tekstopmaak zoals beperkte html, eenvoudige html en volledige html ik raad aan om altijd volledige html te kiezen want dit geeft je de meeste opties voor jouw artikel te maken. Aan de rechterkant van je scherm kan je ook dit zien. Je kan ook afbeeldingen toevoegen als je dat wilt maar dit is niet nodig voor mijn artikel. 

![afbeelding](https://github.com/user-attachments/assets/915f46d5-25b3-421a-9eb0-2e3453de1e44)

Hier zijn nog een aantal opties voor configuratie. Ik wil bijvoorbeeld geen reacties kunnen toevoegen op mijn artikel dus dit zet ik op verborgen.
als je op voorbeeldweergave klikt en tevreden bent met wat je ziet kan je op opslaan klikken.

![afbeelding](https://github.com/user-attachments/assets/a1173eb5-5808-44e9-853d-68775bd33c02)

Zoals je ziet heb ik de melding gekregen dat mijn artikel is opgeslagen en als ik nu naar de home pagina ga zie je het artikel staan.

![afbeelding](https://github.com/user-attachments/assets/5d58d29d-79d5-4706-a0f4-191306f17dfc)

Als we nu terug naar inhoud gaan kunnen we zien dat we een overzicht krijgen met de items dat wij gemaakt hebben ook kan je zien wie het heeft gemaakt, wanneer en de mogelijkheid om te verwijderen. Als we later een pagina maken gaat dit hier ook bij komen staan.

![afbeelding](https://github.com/user-attachments/assets/4dfd92fb-d6db-4c85-8765-ec656e6c1a50)

Natuurlijk heb ik ook een pagina nodig voor de cv zelf. Als je terug naar inhoud gaat maar deze keer een eenvoudige pagina klikt kan je dan zo een pagina maken.

![afbeelding](https://github.com/user-attachments/assets/d4229a17-d784-4388-9e06-84864a8fc5b2)

Buiten de titel moet deze pagina niet veel inhoud hebben qua tekst. Dit is omdat de we de pagina gaan vullen met blokken we gaan bijvoorbeeld een blok nodig hebben voor de foto en ook voor de footer en all die dingen.

![afbeelding](https://github.com/user-attachments/assets/dd726bd1-eaad-4291-8863-c87dfab5ef1e)

Het is wel belangrijk dat we een url alias mee geven anders kunnen we de pagina niet bereiken.

![afbeelding](https://github.com/user-attachments/assets/b3dae67d-5842-4221-a9ab-d49fc537da92)

Ziezo de cv pagina is gemaakt nu alleen nog uitbreiden!!

### Structuur
***

Ik wil graag ook wat content verwijderen die automatisch gemaakt was bij het maken van de drupal site bijvoorbeeld de footer en het inloggen/uitloggen rechts vanboven. Deze content zit meestal in blokken, blokken zijn niet zoals artikels en pagina's die je in de inhoud hebt gezoen maar wat blokken zijn is een stukje content die je op elke plek van je site kan zetten, bijvoorbeeld als je footer en titel van de site zijn blokken.

![afbeelding](https://github.com/user-attachments/assets/73b3a7ab-5bf6-46a3-ae89-f2ea2c340872)

Als je op structuur klikt krijg je hier ook allemaal dingen dat je kan doen met de blokken. Ik wil eerst gewoon naar de blok indeling gaan wat hier kan ik de all bestaande blokken zien en deze aanpassen.

![afbeelding](https://github.com/user-attachments/assets/6d6b6d62-98fc-47bb-b44b-75b2194eaee1)

Hier kan je dus de indeling van je blokken zien je kan ook eenvoudig een blok plaatsen en de bestaande blokken instellen door het bijvoorbeeld uit te shakellen of te verwijderen. Als je op de knop zelf klikt. Ik heb de footer blok verwijdert en wil graag zelf een maken. Ik kan makkelijk zelf een blok maken ik kan gewoon bij de footer op blok plaatsen klikken of ik kan terug naar de inhoud pagina gaan en daar zo een blok maken ik ga het gewoon doen bij de structuur pagina. 

![afbeelding](https://github.com/user-attachments/assets/5135b9f8-2b83-4bcc-bef7-0830b525825c)

Eens je op inhoudsblok toevoegen hebt geklikt.

![afbeelding](https://github.com/user-attachments/assets/70249c51-ee7c-409f-b3bc-053a869a2b26)

Ja ken hier gewoon op standaard blok klikken.

![afbeelding](https://github.com/user-attachments/assets/d38e4559-70a5-4059-9431-d43be712b320)

Ik heb rap een klein voorbeeld gegeven van een footer ik heb hier mijn email en gsm nummer in gezet zodat als een bedrijf dit zou bezoeken niet perse naar de cv moet gaan om mijn contact gegevens te zien.

![afbeelding](https://github.com/user-attachments/assets/6269ff5f-4fb7-44b4-887e-bbce040f9da5)

Als je klaar bent en hebt opgeslagen kan je zien dat je de melding hebt gekregen dat je footer is gemaakt. Nu is er nog rap 1 ding dat ik wild doen en dat is aanvinken dat ik de titel niet wil weergeven in de footer.

![afbeelding](https://github.com/user-attachments/assets/ac0e440f-fdda-4500-91b9-1f65937a1f4d)

Als je dat hebt gedaan kan je zien dat als je terug naar de home pagina gaat de footer is aangemaakt!!

![afbeelding](https://github.com/user-attachments/assets/4006c2fa-143f-42d3-9313-6b29cea3e2d0)

Je hebt mishien ook all gezien dat als je ergens over hovert je dit ziet.

![afbeelding](https://github.com/user-attachments/assets/923f4460-6f15-4ad6-9f19-4500788bd800)

je kan als je hierop klikt zo ook gewoon de blok aanpassen of verwijderen. Ik geen inlog functie nodig dus ik ga deze verwijderen.

![afbeelding](https://github.com/user-attachments/assets/0f1942d8-c272-4448-b89f-165330840ef4)

Ik heb zowel het zoek formulier als de inlog verwijdert. Ook heb ik wat blokken verwijderd uit de cv pagina

### Uiterlijk
***

In uiterlijk kan je all je geïnstalleerde thema's zien en deze ook aanpassen.

![afbeelding](https://github.com/user-attachments/assets/8ddacefa-9bbd-4847-bdb8-d45d1ce71e34)

Voorlopig heb ik nog alleen dit. Als ik nu mijn thema wil aanpassen kan ik op de instellingen knop duwen.

![afbeelding](https://github.com/user-attachments/assets/4cf1db7f-eebb-47b2-a923-aaf5d834df12)

Hier kan je all de instellingen zien dat je kan aanpassen zoals bijvoorbeeld een logo maken kleur schema en ook pagina elementen tonen.

![afbeelding](https://github.com/user-attachments/assets/7726404a-525e-42f4-b270-19e041688251)

Hier heb ik de basis kleur aangepast naar violet. Als je nu terug gaat naar je home pagina ga je zien dat je header is aangepast met de nieuwe kleur.

![afbeelding](https://github.com/user-attachments/assets/c39fe4ca-861b-42f2-a08f-39eeb2cbbf02)

### Uitbreiden
***

In drupal zijn er heel wat volumes die geeinstaleerd zijn. Bij Uitbreiden kan je deze allemaal zien, uisthakellen of activeren.

![afbeelding](https://github.com/user-attachments/assets/8121ea9e-c39f-4477-b8b2-62755074bc6f)

Ik heb dit volume geinstaleerd voor de lay-out van mijn site beter aan te kunnen passen en ik raad zeker aan dit ook te doen dit volume heb ik ook gebruikt in het structuur deel van de cv pagina. Ik heb ook het Field lay-out module geinstaleerd.

### Pagina maken
***

Nu we een beetje van alles hebben gezien hoop ik dat je een beetje beter overzicht hebt over hoe dat drupal werkt maar nu is het tijd door alles dat we gezien hebben door elkaar te mengen door de inhoud aan te passen van de pagina en dan ook te stylen achteraf

![afbeelding](https://github.com/user-attachments/assets/feae6243-8b1b-4e6e-aeab-c76eb138ddde)

Ik zou nu graag mijn links willen bijwerken door de link naar mijn cv pagina toe te voegen.

![afbeelding](https://github.com/user-attachments/assets/5db2120a-b278-4c43-9545-a49afb11583f)

Je kan dit makkelijk doen door op de link toevoegen knop te klikken.

![afbeelding](https://github.com/user-attachments/assets/39409454-6b35-4cf6-b38b-1037fba90547)

Hier kan je het pad van je pagina geven en ook hoe je het wilt noemen. Als je te vrede bent met wat je hebt ingevuld kan je op opslaan klikken en kan je zien dat het er bij is gekomen bij de navigatie. Als je dan op cv klikt zie je dat ik naar de cv pagina bent gebracht.

![afbeelding](https://github.com/user-attachments/assets/9d60fd38-240b-4203-b6fb-ae7b12c683c0)

Hoog tijd om eens wat inhoud toe te voegen aan de cv pagina!!

![afbeelding](https://github.com/user-attachments/assets/97fe6fb3-7da0-467a-bf87-9a37d4495530)

Als je naar inhoud ga kan je zien dat we all een artikel en een pagina hebben gemaakt. Als je dan op bewerken klikt op de pagina zie je dat we nog geen inhoud hebben.

![afbeelding](https://github.com/user-attachments/assets/f5e8bdb7-2b21-439d-b67a-85e9996296d5)

Ik heb rap wat inhoud toegevoegd over mijn cv en dan kan ik deze gaan opslaan nu.

![afbeelding](https://github.com/user-attachments/assets/c3b441ee-d26e-495f-a6da-fecd24e33df9)

Succesvol opgeslagen de pagina is gemaakt!! Alleen is het nu wel een redelijk saaie pagina als dat ok is voor jouw all te beter maar als je net iets meer style wilt gaan we een beetje moeten refractoren. We gaan onze inhoud op splitsen in blokken. Als je naar structuur gaat en dan naar blokindeling kan je daar je blokken gaan maken door op blok plaatsen te duwen.

![afbeelding](https://github.com/user-attachments/assets/a9964803-b18c-40ae-873c-a0fdeb05cef8)

dan op standaardblok.

![afbeelding](https://github.com/user-attachments/assets/61ad3110-b8c6-4199-a82a-bb7097fb76bb)

Eens je een beschrijven hebt en blij bent met de inhoud van je blok kan je op "opslaan en instellen" klikken.
Vergeet ook niet aan te geven op welke pagina je de blok wilt zien ik wil het bijvoorbeeld alleen op de cv pagina.

![afbeelding](https://github.com/user-attachments/assets/19862c82-2075-4d53-bb49-952504516980)

Ik heb de blok opgeslagen in de zijbalk.

![afbeelding](https://github.com/user-attachments/assets/783104b2-03c4-4b67-aac8-e08304b65ea7)

Ik wil graag ook een foto zodat de cv er meer professioneel uitzien Alweer maak ik deze in de sidebalk. De stappen zijn hetzelfde als er boven alleen deze keer plaats ik gewoon een foto.

![afbeelding](https://github.com/user-attachments/assets/32726ce0-15bc-4b5b-8c57-3031c381a915)

Dit is all veel beter.

Voor deze tutorial ga ik het hier laten maar weet wel dat je met drupal veel uitgebreider kan gaan dan wat ik hier getoond heb. Je kan je eigen thema's bijvoorbeeld maken en zou ik ook zeker aanraden als je een echte website wilt maken. Ook kan je modules gebruiken om meer in depth te gaan voor styling op jouw website.

Meer over theming kan je op deze website vinden en raad ik zeker aan om is te bekijken https://drupalize.me/guide/frontend-theming.

