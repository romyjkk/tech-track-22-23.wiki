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