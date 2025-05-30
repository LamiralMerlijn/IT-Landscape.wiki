In dit hoofdstuk hebben we nieuwe tool die we onder de microscoop gaan bekijken.

Deze tool heet docker. Docker heeft ons geleerd hoe we met containers en images kunnen werken.
Eerst en vooral zou ik het willen hebben over de containers van docker of anders gezegd, containerization.

Containerization wilt zeggen dat je programma's laat draaien in een container op je pc i.p.v. je pc zelf. Deze containers gebruiken dus niet de resources van je computer. Dit wil zeggen dat ze heel handig zijn om verschillende programma's te lapen te gelijk terwijl de performantie van je computer niet naar beneden gaat. Dit wilt ook zeggen dat je kan inloggen op docker en op eender welk apparaat je container kan laten lopen.

Voor we beginnen aan docker zou ik nog de 3 belangrijkste delen van docker uitleggen.

1: Dockerfile.
Een dockerfile is een tekstbestand waar al de nodige code staat om een Docker image te creeën zodat deze ook kan gaan runnen in een container.
Ik heb dit gedaan met VS Code.
![Screenshot 2025-05-30 121452](https://github.com/user-attachments/assets/a961322d-35d0-446a-a46c-23eecf0938e7)


2: Docker image.
In een image staat alle nodige code om een een container te maken. Dit bevat ook de nodige code om de app in de container te laten werken.
hiervoor heb je dan zeker en vast je Dockerfile nodig maar ook je json file en een index.js.
Eens dit in orde is kan je 'Docker build -t imgnaam .' uitvoeren en je image is gemaakt.
![Screenshot 2025-05-30 121814](https://github.com/user-attachments/assets/f6b00e99-6984-44c8-a7a1-02727d3ee00b)
Als dit in orde is voer je het volgende commando uit om te zien of je image werkt: 
'docker run -p 3000:3000 imgnaam'
![Screenshot 2025-05-30 121830](https://github.com/user-attachments/assets/2663564c-8714-4251-a32d-3dcff48569b1)

3: Docker Container.
De container kan je zien als de package waar de image in zit. Deze heeft dus ook de code van de image.

nu ga ik je laten zien hoe je docker installeert op je apparaat.

Stap 1: Eerst en vooral zoek je op 'docker install'. hier ga je een paar links tegenkomen en dak druk je op deze.
![Screenshot 2025-05-28 161911](https://github.com/user-attachments/assets/97f41b04-24c0-4e1f-b10f-ccd842703425)

Stap 2: Je bent op de site van docker geraakt en nu krijg je 2 keuzes. Start de tutorial van docker zelf en installeer het zo. Of je volgt mijn tutorial en dan kies je 'Download Docker Desktop'. Als je op windows zit kies je deze.
![Screenshot 2025-05-28 162231](https://github.com/user-attachments/assets/d08162f9-4b9f-4e46-ae92-37be9d03c43f)


Stap 3: Proficiat je hebt de docker installer geïnstalleerd! Wacht nu even tot de download gedaan is en volg de installer.
![Screenshot 2025-05-28 163034](https://github.com/user-attachments/assets/bff8e2c2-09e5-4923-9ea4-e76715315035)


Stap 4: De stappen van de installer kunnen voor sommige mensen afschrikkend zijn dus laat alles op default en als je wil kan je deze later aanpassen in je instellingen.

Stap 5: Je bent klaar om aan de slag te gaan met docker! Ik raad ook aan om de 101 tutorial van docker te volgen, deze legt nog eens goed uit hoe je te werk gaat.
![image](https://github.com/user-attachments/assets/95efd2e8-4bf3-471c-af8f-230cc89c3a53)


Nu dat docker op je computer staat kan je beginnen met het ontdekken van Docker.
Er zijn een aantal commando's die je leven heel het wat gemakkelijker gaan maken als je veel te werk gaat met docker.

Hier zijn een aantal voorbeelden:

* docker build -t 'name_image' . 
Dit commando maakt een image aan. Voor je dit doet moet je Dockerfile in orde zijn.

* 
* 
* 

