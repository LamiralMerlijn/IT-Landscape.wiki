Content Management Systems

Ik heb gekozen om Wordpress te gebruiken als CMS. Wordpress is een van de populairste CMS programma's, 43,1% van alle websites (Volgens w3techs.com). In mijn hoofd kon dit dus geen slechte app zijn en moest het uittesten. Naar mijn mening vind ik dat Wordpress gemakkelijk te begrijpen is en dus ook door iedereen geruikt kan worden.
Als je al ervaren bent met html kan dit hier ook gebruikt worden. Het is een open source programma wat betekend dat de community heel veel plugins heeft gemaakt en zo kun je dus ook heel snel een website creeën voor jouw specifieke nood.
Nog een heel handig deel aan wordpress is dat je alles heel eenvoudig kan aanpassen met blocks. Dit gebruik je overal in Wordpress en is een belangrijk concept om te begrijpen want heel je site gaat hierop gebuowd worden. Blocks zijn alle teksten dat je schrijft of foto's dat je gebruikt en deze kan je manueel allemaal aanpassen naar jouw nood.

Ook een paar voorbeelden van website's die gemaakt zijn met wordpress:

* Sony Music
* Harvard University 
* Mercedes-Benz

Nu moesten we voor school een CV maken met een CMS app en ik koos Wordpress. Ik laat jullie stap voor stap zien hoe ik hiermee ben tewerk gegaan.

Eerst en vooral moesten we dit doen via Docker.
Ik zocht op Wordpress en mysql in de Docker Hub en heb deze allebij gestart.

![Screenshot 2025-05-30 153834](https://github.com/user-attachments/assets/c61fa557-caa2-49c8-8498-6c6733541046)

Als je dit start worden automatisch de images en containers aangemaakt.

![Screenshot 2025-05-30 153940](https://github.com/user-attachments/assets/afa1797a-a492-42d9-b780-fd24ca64393b)

![Screenshot 2025-05-30 154011](https://github.com/user-attachments/assets/3ff3f8d0-f46a-4bfe-9020-5a7691a11ce9)

Wat je nu ook best doet is er voor zorgen dat op de Docker compose file de juiste info staat. Dit zorgt er voor dat je Data base verbonden word met Wordpress
Dit heb ik gedaan met dit commando:

docker run -d --name mysqlWordpress --network my-network -e MYSQL_ROOT_PASSWORD=somepassword -e MYSQL_DATABASE=exampledb -e MYSQL_USER=exampleuser -e MYSQL_PASSWORD=examplepass mysql:8.0

Er was wel een klein probleem. Nu hebben we 2 verschillende containers die apart aan het werken zijn. Deze 2 moeten gelinkt worden zodat Wordpress kan werken. Er zijn nog een paar handige commando's die ik hiervoor gebruikt heb. Dit was 'docker network create my-network'.

Je hebt een docker netwerk aangemaakt. Nu moet je de beide containers op hetzelfde netwerk zetten.
Dat doe je met dit commando:
'docker network connect my-network your-wordpress-container-name'
'docker network connect my-network your-mysql-container-name' 

Nu Dat alles klaar is aan de Docker kant kan je naar de localhost gaan.

Volg de stappen van Wordpress en je kan beginnen aan je website!
![Screenshot 2025-05-30 160647](https://github.com/user-attachments/assets/7748a5e7-41cc-4ded-985b-100dac45241e)

Ik heb mijn CV gemaakt met post maar dit gaat ook met pages
![Screenshot 2025-05-30 190426](https://github.com/user-attachments/assets/aa7e4522-b58b-4752-80bd-2b3f1afea869)

Er zijn veel templates of je kan zelf van 0 beginnen en dat is wat ik gedaan heb. Ik hou van een simpel design.
Dat is dus ook hoe ik hem gemaakt heb.

In mijn mening vond ik de simpele seperator heel mooi en het doet perfect wat het zegt. Hier is een voorbeeld.
![Screenshot 2025-05-30 190912](https://github.com/user-attachments/assets/d1e33797-5d45-4af2-9a46-bfa60977715b)


Dit is mijn CV:
![Screenshot 2025-05-30 174115](https://github.com/user-attachments/assets/c2194097-f359-4dc8-84aa-bdba776dba64)

