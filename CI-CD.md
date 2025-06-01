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

Op deze manier kun je zorgen dat de workflow alleen wordt uitgevoerd bij een push naar de main branch. Je kunt hier ook andere branches of acties instellen, zoals een merge of op een push naar development branches. Elke workflow bebat één of meerdere jobs. In dit voorbeeld is er slechts één job: de build job. De code controleert eerst of er verandering zijn aangebracht in de code. vervolgens logt de workflow op GitHub met behulp van de github author variable en een automatische gegenereerde token. Dit voorkomt dat andere zomaar aanpassing maken aan de image. Hoewel je deze inloggegevens ook rechtstreeks in het bestand kunt plaatsen, is dat niet veilig. Door secrets zoals de huidige versie heeft, door gebruik te maken van .env bestanden of met GitHub Secrets via de instellingen van je repostory zal dit allemeaal veel veiliger zijn. De secrets.token is een standaard secret die GitGub automatisch beheert. Deze token heeft echter wel de juiste permissies nodig, die bovenaan in het bestand werden ingesteld. Als alles successvol verloopt en de workflow goed is uitgevoerd, zie je in de Actions tab in de repostiory een rapport met alle uitgevoerede checks. En als alles correct is verlopen, zou er onder GitHub Packages nu ook een package moeten verschijnen. Deze wordt dan automatisch aangepast bij elke push naar de main branch.

# Afbeeldingen github actions

![image](https://github.com/user-attachments/assets/0ae8f446-84e9-4980-b7e0-8ee3fe3ae335)

![image](https://github.com/user-attachments/assets/873b1fe5-3227-4e77-a659-46779798852e)

![image](https://github.com/user-attachments/assets/bd3260d3-0db0-40d0-83cc-3d939b673373)

![image](https://github.com/user-attachments/assets/07d3eaac-c90c-4113-8fb5-84779f330b19)



