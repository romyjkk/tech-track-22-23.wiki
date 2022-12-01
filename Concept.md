# Het idee

![cats](https://user-images.githubusercontent.com/98404201/199714398-cfb243fc-ed09-4fa9-a480-8ca0627cf777.png)
|:--:|
| <b>Featuring _Red, Bull, Poes & Dirk_</b>|

Voor dit project wilde ik graag iets kiezen wat ik echt heel interessant vind. Ik had gelijk een aantal ideetjes, zoals games, muziek of films.
Ik had helaas geen idee **hoe** ik dit wilde gaan visualiseren op een originele manier wat ook nog wel te doen was.
Toen kwam mijn vriend ermee dat ik het misschien wel over katten kon doen, Aangezien ik veel van katten hou. Dit vond ik een erg leuk idee en ik dacht gelijk aan het visualiseren van verschillende rassen en waar deze rassen precies vandaan komen. Ik wist niet helemaal zeker of het wel interactief genoeg zou zijn als ik alleen katten zou visualiseren, dus dacht ik vervolgens aan honden. Ik zou deze dan op een kaart kunnen weergeven en door middel van een radio button kun je er voor kiezen om naar honden te kijken.

## Feedback

Tijdens de les hebben we feedback gekregen over ons idee. Het leek mij best lame om **alleen** de dieren op een kaart te visualiseren, dat is natuurlijk totaal niet interactief.
Mijn docent gaf me wat handige tips. Zo zou ik kunnen beginnen met één kattensoort **per** continent. Ik zou extra feitjes kunnen verzamelen, die ook weergegeven kunnen worden in de kaart, door bijvoorbeeld over de kat heen te hoveren met je muis. Ook zou ik kunnen visualiseren hoe populair de rassen zijn, door middel van een bolletje wat groter wordt als het ras populairder is. Ik denk dat het uitwerken hiervan al best een challenge voor mij zal zijn, dus dit lijkt mij een mooi begin. Ook kan ik zoveel mogelijk dingen bedenken als ik maar wil, ze hoeven toch niet allemaal uitgewerkt te worden.

## Eerste iteratie

Ik begin met alleen katten. Het zal voor mij al lastig genoeg zijn om de elementen die ik er momenteel in wil te verwerken. Als dat allemaal lukt, moet ik er alleen achter komen hoe ik met radio buttons andere data in kaart kan brengen en dan kan ik er ook andere diersoorten inzetten, zoals honden, konijnen en vissen.

## Schetsen

![cat worldmap](https://user-images.githubusercontent.com/98404201/200114324-f582e9d7-5b1d-44ce-ae16-76f1762f937a.png)

Mijn idee is om de data op deze manier te weergeven. Hoe ik het precies ga doen met feitjes weet ik nog niet helemaal, maar waarschijnlijk word dit on-click of als je er overheen hovert (als een tooltip maybe?).

![cat worldmap with details](https://user-images.githubusercontent.com/98404201/201360707-3cfd23b3-b6c2-4bd7-b849-128c5a2b3201.png)

## Meer iteraties

Uiteindelijk heb ik ervoor gekozen om wat minder data te weergeven in de map, en er nog iets anders aan toe te voegen: een custom barchart (zie [barchart](https://github.com/romyjkk/tech-track-22-23/wiki/Het-maken-van-de-barchart)). In de map wil ik alleen de naam van de katten toevoegen, met leuke icoontjes in plaats van de standaard Leaflet markers.

Uiteindelijk ziet dit er zo uit:

![image](https://user-images.githubusercontent.com/98404201/205170010-3868f0ca-ca9e-4bfe-aa43-c7c0378677cd.png)

Ik moet zeggen dat ik er niet heel tevreden mee ben, het ziet er nogal rommelig uit. Helaas heb ik de exacte coördinaten waar deze katten vandaan komen niet kunnen vinden dus kan ik ze niet altijd op de perfecte plek neerzetten. Ook kun je, wanneer je meerdere items op dezelfde plek neerzet, deze items niet zien, aangezien ze bovenop elkaar staan. Daarom heb ik degenen die uit hetzelfde land kwamen net even ergens anders in het land gezet zodat je er ook nog doorheen kunt klikken. Lees [hier](https://github.com/romyjkk/tech-track-22-23/wiki/Eerste-stapjes) en [hier](https://github.com/romyjkk/tech-track-22-23/wiki/De-data-in-de-kaart) meer over het maken van de map.

## De toevoeging

Zoals ik eerder al heb beschreven, had ik het idee om een extra chart te maken: de barchart, wat niet echt een barchart is. In plaats van bars zie je katten, in een top 10. In deze bar chart ga je namelijk zien welke katten in welke werelddelen/landen het populairst zijn. Ik ga hiervoor gebruik maken van een filter en met tooltips kun je bekijken welke katten het allemaal zijn. Mocht je meer willen weten over het proces, kun je dat [hier](https://github.com/romyjkk/tech-track-22-23/wiki/Het-maken-van-de-barchart) vinden. Dit is uiteindelijk hoe de 'barchart' eruit ziet:

![image](https://user-images.githubusercontent.com/98404201/205173214-148af2cc-2149-4138-b804-871af962ebc0.png)