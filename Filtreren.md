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

Hier wordt eerst de data ingeladen en daarna pas de filterfunctie uitgevoerd. Binnen in deze filter functie kun je zien hoe de data (`d`) hetgene is wat gefilterd wordt. Daaronder zie je een `return` staan, die de juiste categorie filtert.
Onderin wordt de functie aangeroepen waar alle code voor mijn chart instaat, namelijk `makeChart()`.
Onderin vind je deze functie:

![image](https://user-images.githubusercontent.com/98404201/204268855-9410b9e9-ca1f-4c1e-895a-35963cee894c.png)

Hier wordt een eventListener toegevoegd wanneer alles ingeladen is. Dan worden mijn buttons geselecteerd, die in mijn HTML een bepaalde value hebben, zodat deze ook echt werken. Daaronder heb ik neergezet dat, wanneer de pagina voor het eerst geladen is, hij de data van de hele wereld pakt.

## Probleempje

Toen het filtreren eenmaal werkte, kwam er nog een probleem omhoog. De plaatjes van alle katten stonden namelijk met z'n allen bovenop elkaar. Het bleek dat, aangezien de functie steeds opnieuw uitgevoerd werd, alles in de chart opnieuw aangemaakt werd. Dus telkens wanneer ik filtreerde, maakte hij weer een nieuwe chart bovenop de oude zonder die eerst weg te halen. Gelukkig kon m'n docent mij goed helpen, en hebben we uiteindelijk een nieuwe functie aangemaakt voor dingen die maar *één* keer aangemaakt hoeven te worden, zoals de chart zelf, de x-as en de tekst. Buiten de functies hebben we de afmetingen neergezet, aangezien dat voor de elementen in beide functies relevant is.

![image](https://user-images.githubusercontent.com/98404201/205178966-4308d07d-ec92-4f1b-9118-bcb3f77951ae.png)

Ook hebben we een paar dingen in het aanmaken van mijn `rect` elementen verandert, hier was ik namelijk bezig met `.append` terwijl dat een oudere versie van d3 is. Dus hebben we dit aangepast naar `.join`, waarna mijn chart het perfect deed!

![image](https://user-images.githubusercontent.com/98404201/204311820-824e3c23-0b63-4a0d-96ed-7d3afd0bfbec.png)

Nog niet helemaal perfect. [Hier](https://github.com/romyjkk/tech-track-22-23/wiki/Het-maken-van-de-barchart) vind je meer over de styling van de barchart.