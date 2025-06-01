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

![image](https://github.com/user-attachments/assets/ec3a840c-df4c-47c0-8344-07417d69070b)
