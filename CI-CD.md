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

Nu we alles hebben om te beginnen kunnen we aan het nieuwe beginnen we willen namelijk hebben dat er een docker image wordt aangemaakt op onze github repository telkens we een aanpassing doen en deze pushen. Hoe we dit gaan doen is door gebruik te maken van github actions.

We gaan 2 folders moeten maken een .github folder en daarin een workflows folder in de workflows folder zet je het volgende bestand.

![afbeelding](https://github.com/user-attachments/assets/96c5f176-f94b-4fa9-ae96-3c7910ff2d80) `name: Pipeline opzetten

Je kan de "CI-CD" vervangen met een naam die jij best vind maar aangezien dit het CI/CD gedeelte is van de wiki vond ik deze naam het best passen. In dat bestand kan je de volgende inhoud steken.

![afbeelding](https://github.com/user-attachments/assets/ea2d2025-930f-4562-b1d6-e1abb34e5614) 

Het is een beetje moeilijk om te lezen maar geen zorgen want ik ga deze code ook nog blok per blok uitleggen. Wat je moet weten is dat dit bestand altijd waneer je een pushed naar github via jouw Dockerfile een image gaat maken die op jouw github te zien gaat zijn. Nu tijd voor een lange uitleg van de code!!

* `name: Pipeline opzetten`

Deze regel bapaalt de naam van de workflow die ja gaat opzetten. Je kan deze zien als je naar hat actions tablad gaat in github. Voor mij ziet het er nu zo uit omdat ik all 2 keer gepushed heb.

![afbeelding](https://github.com/user-attachments/assets/efb6ef9e-c0c9-409b-84ad-e07ce487d889)

Je kan ook zien dat er #1 en #2 staat dit is gewoon de hoeveelde keer dat het gedaan is.

* `on:
  push:
    branches: ['main']`

Wat dit wilt betekenen is dat bij elke push op de main branch het bestand de resterende code gaat uitvoeren. Je kan hier ook andere opties geven zoals `pull_request:` Wat wilt zeggen dat bij elke pull request het bestand gaat uitvoeren en niet aleen een push request.

* `env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}`

Dit zijn de omgevings variabelen die in het bestand gaan instellen we hebben `REGISTRY: ghcr.io` en `IMAGE_NAME: ${{ github.repository }}` 

* `REGISTRY: ghcr.io`

ghrc, oftewel GitHub Container Registry, is een service binnen GitHub waarmee je Docker images kunt opslaan, beheren en delen rechtstreeks via GitHub zelf.

* `IMAGE_NAME: ${{ github.repository }}`

Dit is de naam van de image die we gaan maken of toch deel ervan. dit is well belangerijk want de naam gaat nu de naam zijn van jouw github repository bij mij is dit nu  it-landscape ja kan deze naam ook zelf instellen door in plaats van github.repository zelf een naam in te geven.

Dit bepaalt (een deel van) de naam van de Docker image die we gaan maken. Standaard neemt deze de naam van je GitHub repository over In mijn geval is dat it-landscape. Je kunt dit ook zelf instellen door in plaats van ${{ github.repository }} een vaste naam te gebruiken, bijvoorbeeld jente-zijn-image.

* `permissions:
  contents: read
  packages: write
  attestations: write
  id-token: write
`

Dit zijn de permissions die de workflow binnen GitHub heeft. We hebben `contents: read` nodig om de bestanden uit de repository te kunnen lezen, `packages: write` om Docker images te kunnen maken en uploaden, `attestations: write` om bewijzen van build-veiligheid (attestaties) te genereren, en tenslotte `id-token: write` voor authenticatie waar we geen wachtwoord voor nodig hebben.

* `jobs:
  build-and-push-image:
    runs-on: ubuntu-latest`

Dit is de start van all de jobs die uitgevoerd moeten worden ` build-and-push-image:` is de naam van de job die uitgevoerd gaat worden je kan deze naam veranderen naar wat je wilt Ik ga deze veranderen naar `build-and-push-image-jente` om aan te tonen dat het mijn code is. Nu nog `runs-on: ubuntu-latest` wat dit wilt zeggen is dat dat de job draait op de meest recente Ubuntu Linux runner die GitHub heeft dit moet niet ubuntu zijn maar het is well de meest gebruikte het kan ook `windows-latest` of `macos-latest` zijn. 

* `steps:`

Wat hieronder volgt zijn all de vershillende stappen die uitgevoerd moeten worden ik zall de stappen ook stap voor stap uitleggen.

* `- name:` 

Bij elke stap moet een naam voorzien worden deze kan je instellen zoals je zelf wilt.

* `uses:`

Met uses geef je aan welke GitHub Action er moet worden uitgevoerd. Die actie is meestal gemaakt door iemand anders en komt uit de GitHub Actions Marketplace. Een lijst met bestaande actions kan je [hier](https://github.com/marketplace?type=actions) vinden. Elke action bestaat uit 2 delen de naam en de verie bv: `actions/checkout@v4` actions/checkout is de naam van de action en de versie is @v4. De actions die ik gebruik zijn als volgt.

* uses: actions/checkout@v4 / Deze regel zorgt ervoor dat je code wordt opgehaald van GitHub, zodat de workflow ermee kan werken in de rest van de code.


* uses: docker/login-action@v2 / Deze regel zorgt er voor dat je inlogt bij de container registry met de volgende lijnen code.

* `registry: ${{ env.REGISTRY }}` / Dit geeft aan welke registry je gebruikt in ons geval is dit de GitHub Container Registry.

* `username: ${{ github.actor }}` / Dit gebruikt automatisch de GitHub-gebruikersnaam van de persoon die het gaat uitvoeren. Dus als iemand de code gaat pushen gaat het zijn via zijn gebruikersnaam.

* `password: ${{ secrets.GITHUB_TOKEN }}` / Dit gebruikt een token van GitHub om in te loggen, in plaats van een echt wachtwoord. Dit zorgt er voor dat we zelf niet moeten inloggen.


* docker/metadata-action@v4 / Deze regel zorgt ervoor dat automatisch data wordt toegevoegd aan de Docker image zoals een tag of een versie nummer.

* `images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}` / Dit gaat de naam van onze image zijn.


* `docker/build-push-action@v4` / Deze lijn code bouwt de Docker image en pushed het daarna naar de GitHub Container Registry.

* `context: .` / dit gaat de huidige map pakken dit moet de locatie zijn waar je dockerfile in staat.

* `push: true` / deze lijn wilt zeggen dat de Docker image na het bouwen automatisch naar de container registry gepusht moet worden.

* `tags: ${{ steps.meta.outputs.tags }}` / deze lijn gebruikt de tags die eerder op zijn gehaald met de `docker/metadata-action` lijn en geeft deze tags aan de image die aangemaakt gaat worden.

* `labels: ${{ steps.meta.outputs.labels }}` / Deze lijn gaat extra data aan de image toevoegen zoals de beshrijving of versie.


* `actions/attest-build-provenance@v2` / Deze lijn code zorgt ervoor dat er een attestatie wordt aangemaakt voor de Docker image.

* `subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}` / dit is de naam dat aan de image gegeven wordt.

* `subject-digest: ${{ steps.push.outputs.digest }}` / Dit geeft een unieke vingerafdruk aan de image.

* `push-to-registry: true` / deze lijn zorgt er voor dat dit bestand ook meegestuurd wordt naar de Container registry.

Ziezo dat is dan heel het bestand uitgelegd. Het lijk nogalveel maar opzich is het niet zo moeilijk meestal ga je wijnig tot geen aanpassingen moeten doen als je zelf zo een bestand gaat willen maken.
Nu we all dit hebben kunnen we is kijken of het werkt. Om te kijken of het werkt moet je gewoon een klijne aanpassing doen bijvoorbeeld wat comentaar of gewoon een update in je code doen en dan commiten en pushen in jouw main branch.

![afbeelding](https://github.com/user-attachments/assets/44a46e6b-7a42-4f19-a457-da20a7ff8964)

als ik hier op commit doen zouw alles normaal in effect moeten gaan vergeet ook niet op sync changes te duwen.
Als we nu naar github gaan en naar onze repository naar de actions tab gaan kunnen we zien dat het bezig is met uit te voeren

![afbeelding](https://github.com/user-attachments/assets/674f50c7-0cea-442f-8a4d-1762bd24676d)

Geen zorgen als het wat lang duurt dat is normaal.

![afbeelding](https://github.com/user-attachments/assets/3c5b9129-ac6b-454e-988e-215927a1fa7b)

Zoals je kan zien hebben we een vinkje gekregen dat betekent dat alles is gelukt!!!

voor een meer gedaileerde uitleg kan je ook [hier](https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images#publishing-images-to-github-packages) klikken.


