# Inladen van de kaart

![angry-cat](https://user-images.githubusercontent.com/98404201/199762183-ba059b32-db7e-4af0-ab2f-5ca27718270e.gif)

Nadat ik mijn data (hopelijk) succesvol in mijn JavaScript had geüpload, wilde ik weten of het me zou lukken een **kaart** te maken in mijn browser. Volgens m'n docent was dit 4 regels aan code dus ik had hoge verwachtingen.

## De map

Volgens m'n docent kon je, als je een kaart wilde inladen, het best met Leaflet.js aan de gang. Dus heb ik even gekeken of ik een kaart in mijn project in kon laden. Dat is gelukt met de volgende JS code:

![image](https://user-images.githubusercontent.com/98404201/201342563-a7ff31c1-345b-471e-858e-99df0a40e0e0.png)

Ik heb nog niet echt gekeken naar de code en of ik begrijp wat er gebeurt maar dat komt nog wel. Dit is wel echt de basis van de basis, de kaart is echt super lelijk en ook staat hij op London ingesteld terwijl ik dat niet wil. Als ik de normale coördinaten van bv. Amsterdam erin zet dan pakt hij hem niet.

![image](https://user-images.githubusercontent.com/98404201/201342934-ab1ceefa-573c-4c66-b374-17a229ace622.png)

Na een te lange tijd kwam ik erachter dat `.setView([51.505, -0.09], 2);` niet alleen coördinaten zijn, maar dat tussen de haakjes ook de zoom wordt meegegeven. Deze stond best ver ingezoomed, wat ik niet mooi of handig vond. Ik heb uiteindelijk de coördinaten van Amsterdam erin gekregen, maar ook heb ik de zoom nu op *2* staan, waardoor je genoeg uit bent gezoomed om het grootste gedeelte van onze aarde te zien. Hij staat dus niet ingezoomed op Amsterdam. Ik heb ook een `minZoom` toegevoegd, zodat je niet te ver uit kunt zoomen. Op deze manier zie je gelijk een overzicht van het grootste gedeelte van de wereld.

![image](https://user-images.githubusercontent.com/98404201/201519093-e5026219-b661-4eb1-9c9f-a74b90933534.png)

Ik weet niet hoe ik de map visueel anders kan maken, maar als hij zo ver uitgezoomed staat vind ik hem best mooi. Nu wordt het tijd om data in de map te zetten.

![image](https://user-images.githubusercontent.com/98404201/201519489-6bd14819-9019-45c7-a117-49d5655d2d52.png)

Het is me ondertussen ook gelukt om een popup toe te voegen, met deze code:

`let popup = L.popup()
    .setLatLng([9.005401, 38.763611])
    .setContent("The Abyssinian, Ethiopia")
    .openOn(map);`

Ik vind dit alleen niet optimaal, aangezien ik op deze manier alle data handmatig in mijn main.js bestand moet zetten. Ook heb ik het gevoel dat dit het minimale is, ik weet niet of ik hiermee foto's en feitjes weer kan geven. Maar goed, we gaan het zien.

![image](https://user-images.githubusercontent.com/98404201/201522645-ea77e50e-ed78-4719-99fa-8ce26fa31470.png)

Ik heb ook een custom icon toegevoegd met een popup als je erop klikt, maar zoals je kunt zien is de positioning een beetje wack.
