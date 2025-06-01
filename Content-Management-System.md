# Inleiding

## Installatie
We starten door een nieuw folder aan te maken, hierin maken we een Docker Compose file aan.
Waar dat er commentaar achter staat kun je aanpassen naar tekst van eigen voorkeur.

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

ga vervolgens naar docker desktop, en zoals vermeld in de docker pagina van de wiki moet u het pad van de terminal veranderen naar dat van de aangemaakt folder, vervolgens voert u `` uit en als u dan naar de local host surft zal u terecht komen op deze pagina waar u de installatie verder zet door een taal van voorkeur te selecteren

![image](https://github.com/user-attachments/assets/6cc0674f-40cd-4d1b-a658-c3cf430adedf)

