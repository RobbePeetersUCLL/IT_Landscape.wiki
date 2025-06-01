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
Ga vervolgens naar Docker Desktop. Zoals vermeld in de Docker pagina van de wiki, moet u in de terminal het pad aanpassen naar de map die u zojuist hebt aangemaakt. voor daarna het volgende commando uit: `docker-compose up -d`. Ga nu naar `https://locall.host/8080/`. U zou dan terecht moeten komen op de installatiepagina van Wordpress, zoals te zien is in de eerste afbeelding hieronder.

Hier moet u starten met uw voorkeurstaal in te stellen, en een account aanmaken, zoals te zien is in de tweede afbeelding. Let op: deze gebruiker hoeft niet dezelefde te zijn als degene die u eerder in het Docker-Compose bestand hebt gebruikt. Zorg er wel voor dat u het wachtwoord onthoudt, want u moet onmiddellijk inloggen met deze gegevens nadat u het account hebt aangemaakt.

Na het inloggen komt u op het wordpress dashboard, zoals weergegeben in afbeelding 3. Met 2 gebieden gemarkeerd.
- "Op het eerste zicht" heeft een rode kader. Hierbij zijn er 3 knoppen. als je daar op bijvoorbeeld op "Berichten" klikt komt u terecht op een nieuwe pagina waar u individueel componenten kunt aanpassen, in dit voorbeeld heb ik een titel "Hallo Wereld" hernoemd naar "Hallo WordPress!". Wat dit doet komen we op terug! Je kunt ook de reacties of pagina's aanpassen maar ook hierop kom ik later terug..
- Vervolgens is er ook de groene kader. In de groene kader is er een optie om de website te bezoeken. Dit brengt u naar uw website. Hier kunt u ook de aangepaste titel op zien op afbeelding 5.

![image](https://github.com/user-attachments/assets/6cc0674f-40cd-4d1b-a658-c3cf430adedf)

![image](https://github.com/user-attachments/assets/b9ed8e64-af66-4c3e-80a6-0c539eb6defe)

![image](https://github.com/user-attachments/assets/82598862-f620-4ed5-a930-3e20d512acd6)

![image](https://github.com/user-attachments/assets/e12316b2-143d-4481-8fe5-fe467d6f2add)

![image](https://github.com/user-attachments/assets/5a1bab9c-28d4-4bf8-a7ba-e6b79730ab42)



# CV Pagina
Zoals eerder vemeld kunnen we ook pagina's aanmaken of aanpassen, dit kunnen we doen door naar de pagina's pagina te gaan. Van hieruit kunt u een patroon kiezen, ik kies nu voor die links boven in de lijst kunt zien: "Portfolio homepage"

![image](https://github.com/user-attachments/assets/e38fcfc4-113c-4be2-b31d-d439d393763b)

![image](https://github.com/user-attachments/assets/857c254b-dda5-4d8d-aa73-dea4e3475252)

## Resultaat CV Pagina
![image](https://github.com/user-attachments/assets/b498e99d-72c9-41e8-aff6-cf3944dbf49b)



