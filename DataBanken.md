Banken met DATA!

Voor het eerst hebben we een NoSQL database gezien. Maar wat is het verschil met NO en gewone SQL.

Een standaard SQL database werkt met querries en is hierdoor net iets minder flexibel dan een NoSQL database. 
Deze werken met JSON bestanden wat het dus heel flexibel maakt. MongoDB kan hierdoor gestructureerde en ongestrcutureerde data simpel opslaan.
Dit soort databases zou dus ook handig geweest zijn om de cv te maken in een van de vorige pagina's. Deze databases zijn dus vooral handig voor projecten die JSON of node.js bestanden gebruiken en niet op plaatsen waar je tabellen en kolommen wilt gebruiken.

Nu dat je weet waarvoor MongoDb gebruikt word ga ik nu de stappen uitleggen om dit te installeren in docker.

stap 1: Eerst en vooral maak je een folder aan voor je Database en opent dit in VS code.

Stap 2: Je zoekt op het internet de docker compose file voor MongoDb, mongo express ga je ook nodig hebben om de database te kunnen onderhouden.

![Screenshot 2025-05-30 194308](https://github.com/user-attachments/assets/22d918e0-3e90-44a7-9e32-60da22ff0dd0)

stap 3: nu gebruik je het commando 'docker-compose up -d' om de alles aan te maken in docker.
Je database is nu aan het werken!

Om de database te onderhuiden kan je naar de localhost gaan of je gebruikt docker commands.
Hier zijn een paar voorbeelden die nuttig kunnen zijn.

* 'docker ps' is altijd handig. Zo kan je snel chekken welke containers er actief zijn.

* 'docker cp ./backup mongodb:/data/backup'
  'docker exec mongodb mongorestore --username admin --password secret --authenticationDatabase admin /data/backup'
   Deze 2 commands maken een backup aan van je database

* 'docker cp ./backup mongodb:/data/backup'
  'docker exec mongodb mongorestore --username admin --password secret --authenticationDatabase admin /data/backup'
  Dit neemt de info van de backup voor als er iets mis is gegaan.

* 'docker inspect mongodb' Zo kan je de containers inspecteren.

Ik zou ook nog even dieper willen op gaan in de rol van volumes. Volumes zorgen er voor dat de data word bijgehouden als de containers gestopt of zelfs verwijderd zou worden. Dit komt omdat volumes een apart object is dat aangemaakt word in docker. De data gaat dan alleen verloren als een volume verwijderd word. Volumes worden normaal aangemaakt tijdens het creeën van een container.
Dit staat in de docker compose file.
Hier zijn een aantal handige commands om dit volumes to controleren.

* 'docker volume ls' dit laat alle volumes zien.

* 'docker volume inspect mongodb_data' Laat alle info van de specifieke volume zien

















source: https://geshan.com.np/blog/2023/03/mongodb-docker-compose/

source: https://medium.com/@mudasirhaji/deploying-mongodb-and-mongodb-express-with-docker-compose-on-aws-ec2-b321ba25f654
