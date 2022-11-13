# De eerste datasets

![download (32)](https://user-images.githubusercontent.com/98404201/199715413-be566784-c658-4506-84dd-bc0bb4259424.jpg)

Ik vond het vrij lastig om datasets te vinden die bij mijn idee passen. De meeste sets die ik kan vonden bestonden alleen uit foto's van huisdieren, of had te maken met de PetFinder API wat helaas niet bij mijn concept past. Wel heb ik linkjes genoteerd die ik zeker kan gaan gebruiken.

- [In deze set vind je wel rassen, maar ook deze horen bij PetFinder.](https://www.kaggle.com/datasets/ma7555/cat-breeds-dataset)
- [Hier vind je ook weer genoeg rassen, maar het gaat hier om foto's en niet om waar zij vandaan komen.](https://www.kaggle.com/datasets/zippyz/cats-and-dogs-breeds-classification-oxford-dataset)
- [Dit is Petfinder zelf.](https://www.petfinder.com/)
- [Dit gaat om waar de katten vandaan komen, maar ik snap er niet veel van.](https://www.sciencedirect.com/science/article/pii/S0888754307002510)
- [Nog meer foto's.](https://www.kaggle.com/datasets/crawford/cat-dataset)
- [Hier vind je veel feitjes over de verschillende katten. Maar of dit een dataset is die ik kan importeren, geen idee.](https://www.purina.com/cats/cat-breeds)
- [Nog een bron met feitjes, dit keer over honden.](https://www.pedigree.com.ph/dog-breeds)
- [Bruikbare dataset voor de populariteit van katten vs honden. Misschien niet specifiek genoeg voor mijn project.](https://data.world/datanerd/cat-vs-dog-popularity-in-u-s)
- [Deze is niet **super** specifiek, maar het is duidelijk waar ze vandaan komen.](https://en.wikipedia.org/wiki/List_of_cat_breeds)
- [Veel goede informatie, specifiek waar ze vandaan komen.](https://namnguyenwrite.medium.com/where-did-dog-breeds-come-from-5705e5ece771)

Aangezien de data die ik gevonden had niet gelijk geïmporteerd kon worden naar mijn code, heb ik eerst alle data in Excel gezet.

![image](https://user-images.githubusercontent.com/98404201/199749216-e657bcb0-18d8-4234-9c10-e6c096ab2906.png)

Dit moest nog een beetje opgeschoond worden, dus dat heb ik gedaan. Van mijn klasgenoot hoorde ik dat je een Excel bestand kunt omzetten naar .json en zo de data in je repository kunt zetten. Dit is me gelukt! 🥳
Ik heb een bestandje genaamd `data.json` aangemaakt en hier de json ingepompt.

![image](https://user-images.githubusercontent.com/98404201/199749679-7773f2fb-8967-40c1-9d46-3d9759bb5bf3.png)

Ik had de data in Excel natuurlijk al opgeschoond, maar het was helaas nog een rommel dus na dat gedaan te hebben zag het er eindelijk netjes uit.
Vervolgens heb ik met de regel `import myJson from '../data.json' assert {type: 'json'};` het bestand in mijn JavaScript geïmporteerd en het vervolgens ge-`console.log`-ged. Dit scheen te werken, want hij laat de data in mijn console zien!

![image](https://user-images.githubusercontent.com/98404201/199751307-c0fed8fe-6ad3-451e-afc6-1ab2b52e0886.png)

Geen idee waarom het er zo vreemd uitziet, maar het werkt! Dus ik ben blij.

## Meer data

Ik wil niet alleen het ras en waar zij vandaan komen showcasen, maar ook wat feitjes en foto's. Ik weet niet of het mogelijk is om foto's in een json bestand te zetten dus dat moet ik maar even gaan opzoeken.