# Pipeline informatie
CI/CD staat voor Continuous Integration en Continuous Delivery (of Deployment). Dit betekent dat software automatisch wordt gebouwd, getest en gedeployed. Door gebruik te maken van een pipeline kan een team eel gemakkelijker deployments uitvoeren. Ze zijn niet langer afhankelijk van één persoon die telkens het project moet importeren en bouwen en deployen, want de pipeline neemt dat proces van hen over en doet het automatische bij een push naar de repository.

In een pipeline zijn er ook uitbereidingen mogelijk, al zijn deze in het voorbeeld niet toegevoegd. Een pipeline kan bijvoorbeeld automatisch testen uitvoeren op het project (als de testen zijn toegevoegd), en afhankelijk of deze testen slagen of falen , de deoployment stopzetten. zijn verlopen. Deze meldingen kunnen verstuurd worden via mail, discord kanalen of een teams groep.

Voor deze pagina van de wiki is er ook een github action file aangemaakt op een image in de repository van deze wiki. Hiervoor heb ik het bestand van de docker introductie hergebruikt. Ik heb een nieuwe folder toegevoegde `.github/workflows` met daarin een nieuw bestand genaamd `github-actions.yml`. Dit is het bestand waar GitHub naar luistert om de processen automatisch uit te voeren zodar er code wordt gepusht. Je kunt ook modules toevoegen voor andere taken,zalos het uitvoeren van tests. De toegevoegde code is als volgt:

```
name: CI/CD Pipeline
run-name: GitHub Actions Docker Build
permissions:
  contents: read
  packages: write
on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.token }}

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Build Docker Image
        run: docker build -t ghcr.io/robbepeetersucll/it_landscape:latest -f Dockerfile .

      - name: Push Docker Image
        run: docker push ghcr.io/robbepeetersucll/it_landscape:latest

```

De naam die je aan de workflow geeft in het bestand code, in dit geval `CI/CD Pipeline`, is de naam die wordt weergegeven in GitHub Actions. Je kunt meerdere workflows hebben, dus het is aan te raden om een betekenisvolle naam te kiezen, zodat je ze gemakkelijk van elkaar kunt onderscheiden. Wanneer je de runs van een worfklow kijkt, zie je verschillende statussen, zoals in afbeelding twee: runs die gefaald zijn worden met een rood bolletje weergegeven. Runs die geslaagd zijn, zijn groen. En runs die nog bezig zijn, zijn oranje. Je kunt elke run ook een eigen naam geven met behulp van de `run-name`. Als je dit weglaat, krijgt de run automatisch de naam van de push die ermee verbonden is.

```
on:
  push:
    branches:
      - main
```

Op deze manier kun je zorgen dat de workflow enkel wordt uitgevoerd als eer een push is naar de main, je kunt hier verschillende branches of acties instellen zoals een merge of op een test branches. Elke workflow heeft jobs, die kan er meerdere hebben, in dit voorbeeld is er maar één, de build job. Deze code zal eerst kijken of er verandering zijn aangebracht in de code, vervolgens inloggen op github aan de hand van de github author variable en een automatische gegenereerde token om te voorkomen dat andere zomaar aanpassing maken in mijn image. Je kunt ook de gegevens direct in het bestand plaatsen maar dit is niet veilig of gebruik maken van .env files of github secrets bij settings. De secrets.token is een secret die github automatisch onderhoud maar heeft wel permissies nodig die bovenaan in het bestand werden ingesteld. As alles successvol is en de workflow succesvol is kun je in de actions in het rapport allemaal checks zien. En als alles goed ging zou bij GitHub Packages nu ook een package moeten komen te staan die automatisch wordt aangepaast bij een push naar de main branch.

# Afbeeldingen github actions

![image](https://github.com/user-attachments/assets/0ae8f446-84e9-4980-b7e0-8ee3fe3ae335)

![image](https://github.com/user-attachments/assets/873b1fe5-3227-4e77-a659-46779798852e)

![image](https://github.com/user-attachments/assets/bd3260d3-0db0-40d0-83cc-3d939b673373)

![image](https://github.com/user-attachments/assets/07d3eaac-c90c-4113-8fb5-84779f330b19)



