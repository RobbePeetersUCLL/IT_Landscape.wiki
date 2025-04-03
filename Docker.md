# Containers
Voordat we met containers kunnen beginnen te werken moeten we eerst te weten komen wat containers zijn. Een container is een geïsoleerde systeem gedraaid vanuit het besturing systeem. Hierdoor kunnen applicaties consistent worden uitgevoerd ongeacht het besturing systeem.

Voor containers te beheren maken we gebruik van een tool genaamd Docker Desktop dat eerst geïnstalleerd moet worden voor dat we kunnen beginnen.

## Docker Desktop
Nadat we klaar zijn met het installeren van Docker Desktop, en het programma opstarten komen we uit op de volgende pagina, hierbij is de terminal normaal nog gesloten. De terminal kan geopende of gesloten worden met de knop Terminal die op de pagina beneden rechts gevonden kan worden. 

![Docker_startup](https://github.com/user-attachments/assets/41cd2904-9302-4fb0-8d27-998813d7d7de)

### 1. Dashboard
Zoals je kunt zien in de foto heb ik de pagina in twee stukken opgedeeld, het eerste is het bovenste stuk. Dit is een lijst van alle containers en wat basis info, zoals de naam, de id, hoeveel van de CPU ze opgebruiken, ...
Met de Search bar kan je ook gemakkelijk opzoek naar een specifieke container. 

### 2. De Terminal
Daarjuist hadden we al gezien hoe dat we de terminal moesten openen. Je hebt de terminal nodig voor containers op te starten, dit doe je aan de hand van een commando. 
`docker run -dp 80:80 docker/getting-started`
Dit commando kunnen we in 4 stukken opdelen:
1. `docker run` de prefix om aan te geven dat je een docker container wilt runnen/opstarten
2. `-d` in het voorbeeld is dit stuk gemixt met het volgende stuk. Dit stuk geeft aan dat je de container in gedetacheerde modus wilt runnen.
3. `-p 80:80` dient om de link tussen de poorten van de host en de container aan te geven zodat die geopend in de browser kan worden.
4. `docker/getting-started` geeft aan welke image er moet worden gebruikt. Hiervoor moeten we naar de volgende pagina in het dashboard gaan waar we de images kunnen vinden. In het geval van het voorbeeld noemt de image getting-started.

![image](https://github.com/user-attachments/assets/a8ca5bbb-c26b-4424-baa0-ca7a3ff7181f)
De rest van de pagina's in Docker Desktop zijn nu nog niet van belang.

## Dockerfile
In de vorige stukken hebben we gezien he wat containers zijn en hoe we die kunnen opstarten. Maar we moeten natuurlijk ook containers kunnen aanmaken en updaten. 
![image](https://github.com/user-attachments/assets/3eca10cc-f063-4dac-9444-a00b82048ccf)

![image](https://github.com/user-attachments/assets/75a91c6f-10a5-4ccd-bc81-3b01495f5a89)

![image](https://github.com/user-attachments/assets/a61791e9-f1e9-4856-a5e1-8a5d029c94ca)

