# Inladen van de data

Het eerste wat ik probeerde was het toevoegen van een popup, aangezien dit in de tutorial stond.

![image](https://user-images.githubusercontent.com/98404201/201519489-6bd14819-9019-45c7-a117-49d5655d2d52.png)

Dit was niet lastig, het kon namelijk met de volgende code:

`let popup = L.popup()
    .setLatLng([9.005401, 38.763611])
    .setContent("The Abyssinian, Ethiopia")
    .openOn(map);`

Toch vond ik dit niet helemaal handig, aangezien je op deze manier al je data handmatig in je JS bestand moet zetten. Ook weet ik niet hoeveel je kan met Leaflet. Misschien kun je er niet genoeg mee..

![image](https://user-images.githubusercontent.com/98404201/201522645-ea77e50e-ed78-4719-99fa-8ce26fa31470.png)

Het volgende wat ik heb geprobeerd was het toevoegen van een custom icon en daarop weer een popup, maar de positioning is heel vreemd en ik heb geen idee hoe ik dat moet fixen.

![image](https://user-images.githubusercontent.com/98404201/202205680-53dfcd2b-9334-4983-87f7-59f2af86c0f5.png)

Ik heb er nog meer toegevoegd, maar ik ben er niet super enthousiast over.

## GeoJSON

Op de site van Leaflet vond ik een tutorial over geoJSON, dus besloot ik dat te proberen.
Ik heb het op meerdere manieren geprobeerd, maar voor nu leek dit mij het snelste:

![image](https://user-images.githubusercontent.com/98404201/202189537-afa7ac15-edde-4344-8339-73b91039b218.png)
![image](https://user-images.githubusercontent.com/98404201/202189792-35421526-a90c-49d3-9f23-e56ac0c97461.png)

Een object met daarin arrays van de data. Ik wist nog niet hoe ik hier een naam aan toe kon voegen, maar er staan in ieder geval markers op de plekken waar ze moeten staan.

![image](https://user-images.githubusercontent.com/98404201/202190533-9860ad96-7b3e-4a5e-bd66-78b561e189ed.png)

Ik heb de manier wat omgegooid, en daar feedback op gekregen. Volgens mijn docent kon je het json bestand ook via **d3** inladen, in plaats van de code die ik gebruikt had. Toch wilde dit niet helemaal lukken. Wel is het met de oude manier gelukt om de coördinaten in te laden met de volgende code:

![image](https://user-images.githubusercontent.com/98404201/202412658-bf11929e-5b74-4c01-b510-5b92287f6608.png)
![image](https://user-images.githubusercontent.com/98404201/202412791-44aa72e5-664f-4f1f-9c48-d55fd6dc33d6.png)

Dit was al een hele stap!