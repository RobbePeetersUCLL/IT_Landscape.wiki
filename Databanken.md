# Inleiding

MongoDB is een NoSQL database. NoSQL staat voor Not only SQL, NoSQL probeert tegeven wat SQL databases niet kunnen geven met hun beperkingen. Met NoSQL kun je databases zonder of met weinig structuur maken. De databank wordt op voorhand niet vastgelegd in schema's wat ervoor zorgt dat er verschillende vormen van data bijhouden in dezelfde tabel terwijl SQL databases dit niet kunnen.

# Installatie

Voor dat we beginnen zullen we eerst de image van MongoDB binnen moeten halen van docker hub dit doen we met een docker pull commando: `docker pull mongodb/mongodb-community-server:latest`. Vervolgens moeten we de container starten met: `docker run --name mongodb -p 27017:27017 -d mongodb/mongodb-community-server:latest`. 
![image](https://github.com/user-attachments/assets/b76916f4-b6f0-4a3f-bee4-e72ea2304729)


# Beheer