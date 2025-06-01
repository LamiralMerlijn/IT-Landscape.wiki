Wat is CI/CD?

CI/CD staat voor continuous integration en continuous delivery.
Dit is een methode om verschillende soorten processen te automatiseren, zoals docker images aanmaken wat we moesten doen voor onze opdracht.

Eerst ga ik wat dieper in gaan op continuous integration.
developers gaan samen coderen en regelmatig code pushen naar een reposetory. Elke push gaat dan door een geautomatiseerd systeem om dan bevoorbeeld de docker images aan te maken of voor andere redenen zoals voor testing kan dit heel handig zijn.

Als dit succesvol verloopt gaat de code dan door naar continuous delivery. Dit gaat dan een andere enviroment zijn. Bijvoorbeeld een live enviroment want de code is al door de testing fase gegaan.

![image](https://github.com/user-attachments/assets/f98af064-ecda-482c-bcbd-b320c9baabf7)

Nu moest ik voor onze opdracht een CI/CD pipeline maken om automatisch een docker image aan te maken in dit op te slagen in een github repo.
Dit is niet het gemakkelijkste. Zorg er vooral voor dat je nauwkeurig werkt.

Eerst en vooral heb ik een start app gedownload om het process wat makkelijker te maken. Ik raad aan om een goede tutorial op Youtube te vinden om je hier in te begeleiden.
hier is een voorbeeld app met alle nodige files. 

![Screenshot 2025-06-01 105051](https://github.com/user-attachments/assets/1f274168-67cd-43a7-8b4c-0f340fd86192)

Als je dit hebt kan je het gaan linken met je github repo. Eerst maak je een local repo aan in VS Code met 'git init'
Dit is gemaakt, maak dan een repo aan in github zelf en link deze 2 mert elkaar. gebruik het commando: 'git remote add origin je-link-naar-gitrepo'
hierna het commando: 'git push -u origin main'

![Screenshot 2025-06-01 110901](https://github.com/user-attachments/assets/422d176b-1326-4b52-9799-a633dd8a2121)

Top! nu zit het in je Github repo en kan je beginnen aan de workflows.



