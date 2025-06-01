# Pipeline informatie
CI/CD staat voor Continuous Integration en Continuous Delivery (of Deployment). Dit betekent dat software automatisch wordt gebouwd, getest en gedeployed. Door gebruik te maken van een pipeline kan een team eel gemakkelijker deployments uitvoeren. Ze zijn niet langer afhankelijk van één persoon die telkens het project moet importeren en bouwen en deployen, want de pipeline neemt dat proces van hen over en doet het automatische bij een push naar de repository.

In een pipeline zijn er ook uitbereidingen mogelijk, al zijn deze in het voorbeeld niet toegevoegd. Een pipeline kan bijvoorbeeld automatisch testen uitvoeren op het project (als de testen zijn toegevoegd), en afhankelijk of deze testen slagen of falen , de deoployment stopzetten. zijn verlopen. Deze meldingen kunnen verstuurd worden via mail, discord kanalen of een teams groep.

Voor deze pagina van de wiki is er ook een github action file aangemaakt op een image in de repository van deze wiki. Hiervoor was heb ik het bestand van de docker introductie hergebruikt. Ik heb hierin een nieuwe folder toegevoegde `.github\workflows` met daarin een nieuw bestand genaamd github-actions.yml. Dat is het bestand dat de build in workflow van github naar zal luisteren waanneer een code wordt gepushed. Je kan ook modules toevoegen in de bestanden met andere taken zoals bijvoorbeeld om te test. De code die werdt toegevoegd:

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

# Afbeeldingen github actions

![image](https://github.com/user-attachments/assets/0ae8f446-84e9-4980-b7e0-8ee3fe3ae335)

![image](https://github.com/user-attachments/assets/873b1fe5-3227-4e77-a659-46779798852e)

![image](https://github.com/user-attachments/assets/bd3260d3-0db0-40d0-83cc-3d939b673373)

![image](https://github.com/user-attachments/assets/07d3eaac-c90c-4113-8fb5-84779f330b19)



