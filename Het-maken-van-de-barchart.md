# De data

Ik besloot even een pauze te nemen van het gekloot met de map. Dit kwam goed uit, aangezien ik ook nog wilde proberen om een bar chart te maken die je kunt filtreren op verschillende landen/werelddelen. Ik heb gezocht naar de **top 10** meest populaire katten in verschillende landen/werelddelen en die vervolgens in een Excel bestand gezet. Deze heb ik met een converter omgezet naar JSON en dat ziet er momenteel zo uit:

![image](https://user-images.githubusercontent.com/98404201/203073080-427f0b3c-1c67-4438-a520-c1cd56eca517.png)

Ik heb een tijdje in Codepen gekut om het voor mekaar te krijgen, maar het wilde niet helemaal lukken. Uiteindelijk heb ik het formaat van mijn data verandert:

`const data1 =`
  `[{"place": 10, "breed": "Sphynx"},`
  `{"place": 9, "breed": "Scottish Fold"},`
  `{"place": 8, "breed": "American Shorthair"},`
  `{"place": 7, "breed": "Abyssinian"},`
  `{"place": 6, "breed": "British Shorthair"},`
  `{"place": 5, "breed": "Devon Rex"},`
  `{"place": 4, "breed": "Persian"},`
  `{"place": 3, "breed": "Exotic shorthair"},`
  `{"place": 2, "breed": "Maine Coon"},`
  `{"place": 1, "breed": "Ragdoll"}]`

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