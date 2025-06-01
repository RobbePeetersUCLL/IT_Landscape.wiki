# Inleiding

MongoDB is een NoSQL database. NoSQL staat voor Not only SQL, NoSQL probeert tegeven wat SQL databases niet kunnen geven met hun beperkingen. Met NoSQL kun je databases zonder of met weinig structuur maken. De databank wordt op voorhand niet vastgelegd in schema's wat ervoor zorgt dat er verschillende vormen van data bijhouden in dezelfde tabel terwijl SQL databases dit niet kunnen.

# Installatie

Voor dat we beginnen zullen we eerst de image van MongoDB binnen moeten halen van docker hub dit doen we met een docker pull commando: `docker pull mongodb`. Vervolgens moeten we de container starten met: `docker run -it -v mongodata:/data/db --name mongodb -d mongo`. 

![image](https://github.com/user-attachments/assets/13b1b679-b954-46fa-98a2-7783d6613e03)

we controlleren met `docker ps` op welke poort dat deze image zich bevindt, het is `27017/tcp`.

![image](https://github.com/user-attachments/assets/a76f22e2-5fb4-4d6e-8b0e-1f625910169e)



# Beheer