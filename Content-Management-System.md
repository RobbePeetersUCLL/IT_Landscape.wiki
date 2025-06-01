# Inleiding
CMS, oftewel Content Management System, maakt het mogelijk om websites te maken door gebruikers met weinig tot geen techniqche kennis. Je bouwt een website via een gebruiksvriendelijke interface, in plaats van met code zoals HTML te werken.

In deze wiki is Wordpress de CMS tool. Ik heb gekozen voor Wordpress omdat het zeer beginners en gebruikers vriendelijk is. Daarnaast is het ook zeer populair: 63,3% van alle websites die met een CMS zijn gemaakt, zijn gebouwd met Wordpress, wat neerkomt op 43.1% van alle bestaande websites. Dit maakt het zeer onwaarschijnlijk dat het ineens zal verdwijnen. Wordpress wordt onderhouden door de Docker gemeenschap, wat betekend dat het open source is. Bij problemen kun je die altijd melden via: [https://github.com/docker-library/wordpress/issues](https://github.com/docker-library/wordpress/issues?q=)

# Wordpress starten
## Setup
Voordat we kunnen beginnen met het maken van een website in Wordpress, moeten we eerst een setup uitvoeren. Hiervoor maken we een nieuwe map aan met daarin een Docker Compose bestand.
Meer informatie hierover vindt u op de wiki-pagina over Docker: https://github.com/RobbePeetersUCLL/IT_Landscape/wiki/Docker
De code die in de Docker-compose moet komen kunt u hierin vinden met informatie over de variable.

```
services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db # verbind met de database genaamd "db" die hieronder gevonden kan worden
      WORDPRESS_DB_USER: robbe.peeters # vul de gebruikersnaam in van de database db
      WORDPRESS_DB_PASSWORD: adminwachtwoord # vul het wachtwoord in van de database db
      WORDPRESS_DB_NAME: database_naam # vul de naam van de database in die je wilt gebruiken
    volumes:
      - wordpress:/var/www/html

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: database_naam # Maak een database aan met deze naam bij het starten van de container
      MYSQL_USER: robbe.peeters # maak een gebruiker, de naam hier is "robbe.peeters""
      MYSQL_PASSWORD: adminwachtwoord # wachtwoord voor de gebruiker, hier is het "adminwachtwoord"
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:
```

![image](https://github.com/user-attachments/assets/51280640-7075-4dfe-83fe-5416560a2503)

## Opstart
ga vervolgens naar docker desktop, en zoals vermeld in de docker pagina van de wiki moet u het pad van de terminal veranderen naar dat van de aangemaakt folder, vervolgens voert u `docker-compose up -d` uit. Nu kunt u naar localhost surfen https://locall.host/8080/ en dat zou u moeten brengen naar de eerste afbeelding onder de tekst.

Also laatste is er de voorkeurs taal die ingesteld moet worden, en je moet een account aanmaken zoals u in de tweede afbeelding kunt zien. Deze user moet niet hetzelfde zijn als de user die u hebt gebruikt in de code van daarjuist. Zorg zeker dat je het wachtwoord kunt herhalen want dat zult u nodig hebben, want wanneer je uw account aanmaakt zal u onmiddelijk moeten inloggen met die inlog gegevens. Na dat u bent ingelogd zal u op de dashboard terecht komen zoals u ziet in afbeelding 3. Hierop zijn twee gebieden gemarkeert, als eerste het roode stuk "Op het eerste zich", als je daar op bijvoorbeeld "Berichten" klikt komt u terecht op een nieuwe pagina waar u individueel componenten kunt aanpassen, in dit voorbeeld heb ik een titel "Hallo Wereld" hernoemd naar "Hallo WordPress!"
In de groene kader is er een optie om de website te bezoeken. Dit brengt u naar uw website en met de aangepaste titel zal die eruitzien zoals in abeelding 5

![image](https://github.com/user-attachments/assets/6cc0674f-40cd-4d1b-a658-c3cf430adedf)

![image](https://github.com/user-attachments/assets/b9ed8e64-af66-4c3e-80a6-0c539eb6defe)

![image](https://github.com/user-attachments/assets/82598862-f620-4ed5-a930-3e20d512acd6)

![image](https://github.com/user-attachments/assets/e12316b2-143d-4481-8fe5-fe467d6f2add)

![image](https://github.com/user-attachments/assets/5a1bab9c-28d4-4bf8-a7ba-e6b79730ab42)



# CV Pagina
Also voorbeeld voeg ik er ook nog een afbeelding bij van wat ik gemaakt heb met Wordpress, een website met daarin mijn CV!
