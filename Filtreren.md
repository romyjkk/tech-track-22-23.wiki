# Zelf proberen

Door te kijken naar [deze](https://codepen.io/vijnv/pen/WNypBQd?editors=0010) en [deze](https://codepen.io/vijnv/pen/MWXOoVq?editors=0010) Codepens probeerde ik erachter te komen hoe ik de filterfunctie zou moeten maken.
Helaas wilde dit niet echt lukken, dus besloot ik maar even hulp te vragen bij m'n docent.

# Hulp van de docent

Het bleek dat ik mijn data verkeerd aanriep, dus hebben we het verandert naar een arrow function:

`d3.json("../coordinates.json").then(d => {
  makeMap(d)
  console.log(d)
})`

Dit was nog niet genoeg om een werkende filterfunctie te maken.
De data die moet **eerst** ingeladen worden, voor de andere functies uit kunnen worden gevoerd. Dus hebben we in m'n code een functie aangemaakt die hiervoor zorgde:

![image](https://user-images.githubusercontent.com/98404201/204268485-0f409ad4-8e2f-4cd6-bc78-4ba49f7b8598.png)

Hier wordt eerst de data ingeladen en daarna pas de filterfunctie uitgevoerd. Onderin wordt de functie aangeroepen waar alle code voor mijn chart instaat.
Onderin vind je deze functie:

![image](https://user-images.githubusercontent.com/98404201/204268855-9410b9e9-ca1f-4c1e-895a-35963cee894c.png)

Hier wordt een eventListener toegevoegd wanneer alles ingeladen is. Dan worden mijn buttons geselecteerd, die in mijn HTML een bepaalde value hebben, zodat deze ook echt werken. Daaronder heb ik neergezet dat, wanneer de pagina voor het eerst geladen is, hij de data van de hele wereld pakt.

