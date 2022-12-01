# De data

Ik besloot even een pauze te nemen van het gekloot met de map. Dit kwam goed uit, aangezien ik ook nog wilde proberen om een bar chart te maken die je kunt filtreren op verschillende landen/werelddelen. Ik heb gezocht naar de **top 10** meest populaire katten in verschillende landen/werelddelen en die vervolgens in een Excel bestand gezet. Deze heb ik met een converter omgezet naar JSON en dat ziet er momenteel zo uit:

![image](https://user-images.githubusercontent.com/98404201/203073080-427f0b3c-1c67-4438-a520-c1cd56eca517.png)

Ik heb een tijdje in Codepen gekut om het voor mekaar te krijgen, maar het wilde niet helemaal lukken. Uiteindelijk heb ik het formaat van mijn data verandert:

![image](https://user-images.githubusercontent.com/98404201/203789929-c6198af3-fc89-44ab-af40-744ff36276f8.png)

(Dit is nog in JavaScript)
Hierna wilde het wel lukken, en heb ik deze chart neergezet met behulp van [deze](https://blog.risingstack.com/d3-js-tutorial-bar-charts-with-javascript/) pagina:

![image](https://user-images.githubusercontent.com/98404201/203341161-2331900c-809b-4b5a-9d1b-d09bbd90be71.png)

# In mijn project

Het was nogal een gekut om het voor mekaar te krijgen, de bar chart wilde maar niet werken in mijn eigen project. Nou scheen het dus dat mijn code voor het aanmaken van de barchart al uitgevoerd werd voordat mijn JSON bestand ingeladen was. Dus heeft m'n docent mij geholpen door de code in een functie te zetten die pas uitvoerde wanneer de data geladen was:

![image](https://user-images.githubusercontent.com/98404201/203789161-cdd577df-6412-4a6a-9a8f-c620c931434b.png)

Vervolgens heb ik de code in de function `makeChart` gezet en wilde hij wel laden.

![image](https://user-images.githubusercontent.com/98404201/203789244-8e166ff7-8f98-4341-91ca-855582e31aca.png)

Nou ziet dit er natuurlijk niet uit, ik wilde de bars graag vervangen door png plaatjes van katten en tooltips toevoegen zodat je weet wat voor kat er staat. Ik begon met de tooltip, met behulp van de code van mijn docent uit [deze](https://codepen.io/vijnv/pen/RwJKBeO?editors=1010) CodePen. Dit werkte!

![image](https://user-images.githubusercontent.com/98404201/203789606-3411040e-ddd0-416b-b093-2dcadacac2d1.png)

Nu nog het aanpassen van de bars.

# Custom bars

Zoals ik eerder al zei, wilde ik graag dat de bars eruit zagen als de katten. Hoe ik dit moest gaan doen, wist ik niet, dus ook dit besloot ik te vragen aan mijn docent. Hij zei dat ik van mijn png plaatjes svg's kon maken. Dit kan gewoon in je HTML, op deze manier:

![image](https://user-images.githubusercontent.com/98404201/204309496-0fb82d06-9a75-40a6-84cd-31246d95334f.png)

Op deze manier maak je een patroon aan. Ik moest hiervoor wel alle plaatjes uitsnijden aangezien, wanneer je googled op "PNG" je vaak een fake tegen komt, super vervelend. Hierna moest ik de juiste afmetingen weten. Het duurde me even, maar uiteindelijk heb ik alle plaatjes erin gezet.

Vervolgens kon ik in de code voor de rectangle die ik aanmaak deze lijn toevoegen:
`.attr("fill", (d) => `url(#${d.image})`)`
Hiermee voeg ik een attribute toe, in dit geval een fill. De `d` staat voor de data, en aangezien ik de image heb aangeroepen in mijn JSON bestand kan hij hem met `d.image` vinden.

`{"category": "The World", "place": 10, "breed": "Sphynx", "image": "Sphynx"}`

Dit werkte! Alleen had ik het probleem dat de plaatjes van de katten op elkaar gestacked werden. Wanneer ik probeerde te filtreren, kwamen er weer nieuwe plaatjes bovenop, terwijl ik er juist voor wilde zorgen dat de chart verandert. Ik heb hier even naar gekeken samen met mijn docent en hij concludeerde dat dit probleem veroorzaakt werd omdat ik telkens weer opnieuw de attributen voor mijn chart aanmaakte. Ik had alles namelijk in 1 functie staan. Dus hebben we dit verandert. Elementen die niet steeds opnieuw toegevoegd hoefden te worden, zoals de assen en de titel, gingen in een andere functie. Ook hanteerde ik een verouderde versie van d3, waardoor hij ook telkens mijn bars (met custom fills) opnieuw aanmaakte. Hier hebben we ook wat code verandert en het was even spannend maar het werkte!

![image](https://user-images.githubusercontent.com/98404201/204311820-824e3c23-0b63-4a0d-96ed-7d3afd0bfbec.png)

En wanneer je op één van de knopjes drukt:

![image](https://user-images.githubusercontent.com/98404201/204311952-36240ced-3f15-40f0-8cbf-542d96a23a86.png)

Ik moest er nu alleen nog voor zorgen dat de plaatjes in de bars zouden passen.

# Making it fit

Ik heb best moeilijk gedaan om ervoor te zorgen dat de foto's van de katten in de bars pasten. Aangezien het bars zijn, passen de foto's niet helemaal of moet ik ze heel klein maken, dat wilde ik liever niet. Dus besloot ik om de foto's zelf, door middel van Photoshop, juist te positioneren in de chart. Na een paar verschillende pogingen was ik tevreden:

![image](https://user-images.githubusercontent.com/98404201/205069360-59b3f57d-57ac-4679-9d60-f2e4f9de05d0.png)
