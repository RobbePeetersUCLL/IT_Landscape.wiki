# Inleiding
Docker werd oorspronkelijk gepubliceerd door Solomon Hykes op 20 maart 2013, maar de eerste stabiele versie verscheen op 18 april. Voordat we kunnen verdiepen in Docker, moeten we eerst te weten komen wat containers zijn. Een container is een geïsoleerde systeem gedraaid vanuit het besturing systeem. Hierdoor kunnen applicaties consistent worden uitgevoerd ongeacht het besturing systeem.

Om deze containers te kunnen beheren maken we gebruik van Docker. Docker Desktop is de Docker tool die we in deze wiki als voorbeeld gebruiken. Maar voordat we verder kunnen gaan, moet Dock Desktop eerst geïnstalleerd worden.

## Installatie
Installeer Docker Desktop via de volgende link: https://www.docker.com/products/docker-desktop/
Wanneer u de bovenstaande link volgt komt u op een pagina zoals te zien is in de eerste afbeelding. Daar kunt u "download docker desktop" aanklikken en vervolgens de versie downloaden die past bij uw besturingssysteem.
Dit downloadt een bestand genaamd Docker Desktop Installer.exe. Zodra dit bestand volledig is gedownload, kunt u het openen. Hiermee wordt Docker Desktop op uw pc geïnstalleerd, zoals te zien is in afbeelding twee.

![image](https://github.com/user-attachments/assets/f42bb102-9c5a-46ae-9403-b651155f368e)
![image](https://github.com/user-attachments/assets/57aa63d3-cfa3-443b-aeb1-09f69eaf13ee)

# Docker Desktop
Nadat we klaar zijn met het installeren van Docker Desktop, en het programma opstarten komen we uit op de volgende pagina, hierbij is de terminal normaal nog gesloten. De terminal kan geopende of gesloten worden met de knop Terminal die op de pagina beneden rechts gevonden kan worden. 

![Docker_startup](https://github.com/user-attachments/assets/41cd2904-9302-4fb0-8d27-998813d7d7de)

## 1. Dashboard
Zoals je kunt zien in de foto heb ik de pagina in twee stukken opgedeeld, het eerste is het bovenste stuk. Dit is een lijst van alle containers en wat basis info, zoals de naam, de id, hoeveel van de CPU ze opgebruiken, ...
Met de Search bar kan je ook gemakkelijk opzoek naar een specifieke container. 

## 2. De Terminal
### Containers starten
Daarjuist hadden we al gezien hoe dat we de terminal moesten openen. Je hebt de terminal nodig voor containers op te starten, dit doe je aan de hand van een commando. 
`docker run -dp 80:80 docker/getting-started`
Dit commando kunnen we in 4 stukken opdelen:
1. `docker run` de prefix om aan te geven dat je een docker container wilt runnen/opstarten
2. `-d` in het voorbeeld is dit stuk gemixt met het volgende stuk. Dit stuk geeft aan dat je de container in gedetacheerde modus wilt runnen.
3. `-p 80:80` dient om de link tussen de poorten van de host en de container aan te geven zodat die geopend in de browser kan worden.
4. `docker/getting-started` geeft aan welke image er moet worden gebruikt. Hiervoor moeten we naar de volgende pagina in het dashboard gaan waar we de images kunnen vinden. In het geval van het voorbeeld noemt de image getting-started.

![image](https://github.com/user-attachments/assets/a8ca5bbb-c26b-4424-baa0-ca7a3ff7181f)

### Containers vinden
In de terminal kun je ook het commando `docker ps` uitvoeren. Wanneer je dit commando uitvoert, krijg je een resultaat terug krijgen zoals je in de afbeelding kunt zien. Het toont alle containers die draaien op het besturingssysteem draaien, samen met informatie zoals hun naam, ID, wanneer ze zijn aangemaakt en hoe lang ze al draaien.

![image](https://github.com/user-attachments/assets/37230e61-512d-43ab-83fb-4c46d4fb9818)

### Containers stoppen
In de terminal is er natuurlijk ook een manier om een container te stoppen. Dit kun je doen met het eenvoudige commando `docker stop`, gevolgd door de naam of het ID van een container, dat je terug kunt vinden met `docker ps`.
Zoals u in de afbeelding kunt zien: wanneer ik dit commando uitvoer op de twee containers die actief waren en vervolgens controleer of ze nog draaien, zullen ze niet meer gevonden worden.

![image](https://github.com/user-attachments/assets/5d3b3a68-e9d4-488a-9bdc-3a4f7591a55d)

# Dockerfile
In de vorige stukken hebben we gezien he wat containers zijn en hoe we die kunnen opstarten. Maar we moeten natuurlijk ook containers kunnen aanmaken en updaten. Hiervoor hebben we eerst een project nodig, wanneer we dit hebben moeten we in die file een nieuw bestand toevoegen genaamd Dockerfile.

In de dockerfile hebben we volgende inhoud geplaatst:
`FROM node:18-alpine`
`WORKDIR /app`
`COPY . .`
`RUN yarn install --production`
`CMD ["node", "src/index.js"]`

![image](https://github.com/user-attachments/assets/3eca10cc-f063-4dac-9444-a00b82048ccf)

na dat we deze file hebben aangemaakt en opgeslagen kunnen we terug naar Docker Desktop gaan. Daarin openen we terug de terminal en gaan we naar de directory van de app. Hier voeren we dan volgend commando uit `docker build -t getting-started .`. De `docker build` is nodig om aan te geven dat we een nieuwe docker afbeelding zullen maken. de `-t getting-started` geeft een naam, namelijk getting-started aan de image, zodat we gemakkelijk naar onze image kunnen wijzen. En de `.` op het einde van het commando geeft aan dat de files in de huidige directory moeten worden gebruikt voor de aanmaak van de image van de container.

![image](https://github.com/user-attachments/assets/8444a1d1-381b-423d-ae1f-9adddbff49ee)

Nu alles klaar is met te downloaden kunnen we zoals we eerder hadden gezien de docker image terug opstarten.

## Dockerfile updaten
Apps moeten ook worden geüpdatet, wanneer er nieuwe stukken code toegevoegd is moeten we de container eerst opnieuw aanmaken. Voordat we dat kunnen doen moeten we eerst de vorige versie verwijderen. Hiervoor hebben we do container ID nodig, wanneer je `docker ps` dit toont all de containers die actief zijn. Nu dat we de ID hebben kunnen we de container stoppen aan de hand van `docker stop <the-container-id>` waarbij `<the-container-id>` ingevuld zal worden met de ID die we daarnet gevonden hadden. Wanneer we de container hebben gestopt kunnen we het ook verwijderen met het commando `docker rm <the-container-id>`
Wanneer dit allemaal klaar is kunnen we zoals eerder gezien de nieuwe versie terug aanmaken en opstarten.

![image](https://github.com/user-attachments/assets/618eb067-1e0e-4d80-8f66-ddd42b642398)

# Docker Compose
Docker Compose word opgesteld in een docker file met de naam `docker-compose.yml`.
Docker Compose maakt het mogelijk om met meerder tegelijkertijd te werken. In het voorbeeld in de afbeelding zie je twee containers: MySQL en Wordpress. De informatie die wordt ingesteld in de MySQL container is nodig in de Wordpress container om correct te kunnen fucntioneren.
 
![image](https://github.com/user-attachments/assets/3bccefa1-13ba-4463-9f53-a332322df51a)
