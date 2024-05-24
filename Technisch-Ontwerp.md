[_**Home**_](https://github.com/LeonBoussen/Burrow/wiki)

## Character/Team Selection

Wij hebben een **Widget** gemaakt waarbij een start scherm komt te zien wanneer alle 4 de players zijn gejoined en die start scherm krijg je te zien op de Host. Achter deze **Widget** zit een code waarbij we een `OnClickEvent` hebben gemaakt voor elke **Button**. Wanneer 1 van deze **Buttons** word geclicked speelt hij de event af en zet hij de Character die gekozen is bij de behorende Player. Wij checken nadat een Player is gekozen welke dat is en zorgen ervoor met `SetEnabled` dat hij die gekozen Character uitzet voor de rest. Voor de rest checken wij nog dat de ThirdPerson de Hunter is en de FirstPerson de Defender is. Ook geven wij aan met `AssignCharacter` welke character je speelt, het ene team is konijnen en het andere team is dassen.

![Character Select1](https://github.com/LeonBoussen/Burrow/assets/70941003/f975f17e-bbb2-4876-a8b9-48fa443f66aa)

![Character Select2](https://github.com/LeonBoussen/Burrow/assets/70941003/97b4cdba-086b-4749-ab9f-8711d409c6f6)

## 3th Person Camera 

### Camera Lock
Onze 3th Person **Camera Lock** werkt met `View Pitch Min/Max` en `View Yaw Min/Max`. Onze Code staat gelinked aan de code van de Camera die zelf gemaakt is door Unreal Engine Developers bij de standaard code van ThirdPerson. Met `View Pitch` en `View Yaw` kunnen wij een minimum en maximum **Rotation** aangeven tot hoe ver de camera kan roteren. Wij hebben dit gedaan zodat je niet door de hele map kan rondraaien en je dan je **Character** kwijt bent.

![Camera Lock](https://github.com/LeonBoussen/Burrow/assets/70941003/b7fea3e4-ea43-4fb5-905e-f40b301ad5e2)

### Camera Zoom 

Wij hebben met de camera lock een manier gevonden waarbij we 3 aangeven coördinaten mee geven het moment dat je uitzoomt. Je heb de standaard verte van de camera en dan daarna elke keer dat je `Mouse Wheel Down` doet dan zoom je per coördinaat uit op de aangegeven waarde. Je kan ook opnieuw weer inzoomen door `Mouse Wheel Up` te doen en dan word je weer met dezelfde waarde die aangegeven zijn ingezoomd. Wij hebben deze Mechanic toegevoegd omdat de 3th Person dan de hele map kan zien en de FirstPerson hiermee kan helpen. 

![Zoom1](https://github.com/LeonBoussen/Burrow/assets/70941003/c77b8691-011b-4ccd-a3d5-b8c830159d76) 

## Melee
Voor de melee hadden we een aantal opties waaronder: ```Hit/Triggerbox``` of ```Line Trace```. Wij hebben gekozen voor de ```Line Trace``` omdat er gewoon in 1 rechte lijn wordt gekeken en dan checkt of er een speler in zit met een `playertag`. Je slaat door op je `linker muisknop` te drukken. Als er een speler in de lijn zit, wordt de speler verwijderd uit de wereld en wordt weer terug gezet bij hun startpunt. De lijn grote wordt bepaald door ******2 ontzichtbare arrows****** die voor de camera van de speler staan, waarvan het begin en eindpunt wordt gebruikt voor de lengte. Ook werkt het consistenter dan een ```hit/triggerbox``` omdat de code uitgebreider is en omdat dat met een animatie werkt die de speler moet raken waardoor het soms lijkt dat je de speler wel raakt maar dat je dat eigenlijk niet doet.

![Melee code](https://github.com/LeonBoussen/Burrow/assets/70941003/23fc979b-ec4f-4c88-966c-6b81acd0cf0a)

## Pickup
Bij het pickup systeem hebben wij gekozen om een trigger box te gebruiken, deze triggerbox zit rondom het item wat je zou kunnen oppakken met de keybind `E`. Wij hebben dit gemaakt met een blueprint systeem waarbij als de blueprint in de scene sleept je de item op de lege static mesh kan invullen en hij altijd opgepakt kan worden maakt niet uit wat voor item.

Wij hebben het pickup systeem gebouwd met een `For Each Loop` waarin wij een `Array` maken die linked staat aan de `PickUp` functie, wij hebben het object gelinked als `Target Actor` en dus wanneer het true is dan pakt hij de item op. Wij hebben vervolgens gemaakt dat je een `Static Mesh` heb die standaard leeg is op onze item blueprint zodat je niet elke keer het script opnieuw ergens op moet slepen maar je 1x in de scene je blueprint hoeft te plaatsen en dan daar altijd een item kan toevoegen en die je altijd kan oppakken, het enige wat je zelf wel steeds moet aanpassen is de triggerbox dat die evengroot is als het item die je wilt oppakken. Vervolgens checken wij welke item model gelinked staat aan de `Target` en dat is het item die je dan in je hand ziet als je het vasthoudt. Vervolgens doen we waarbij we de item `Setten` een check met `SetVisibility` of je het item vast heb, als deze op true staat dan destroyed hij het object wat je net heb opgepakt 

![Pickup](https://github.com/LeonBoussen/Burrow/assets/70941003/b5b37cf8-deae-4bd0-b148-5143e5a0e790)

## DropSystem

Bij ons **DropSystem** heb wij gedaan het moment dat je op `E` klikt dan laat de player het item los, dit doen we door de het `Equiped Item` te herkennen vervolgens gebruiken wij een Spawn system van Unreal om de locatie te checken wanneer en waar hij dropt, Daarnaast zorgen we ervoor dat hij wanneer je dropt nog steeds de goeie Team Id heeft en zetten we de **Pyhsics** ook opnieuw aan want die zetten we uit wanneer je oppakt anders Collide je er tegen aan. Daarnaast zit er ook in de code dat het moment dat je dood word geslagen je de Item dropt en dat runt hij met dezelfde code.

![Drop](https://github.com/LeonBoussen/Burrow/assets/70941003/9c52f12c-ff63-42e1-8b8e-610d38972ce9)

## OutOfBounce System
`BP_OutBounds` is een blueprint met een **triggerbox**. Wanneer een **GameObject** in deze **triggerbox** komt probeert hij als dit object te casten naar `BP_Item`, wanneer het object geen `BP_item` is zal de cast falen en gebeurd er niks, wanneer het object wel een `BP_item` is zal hij de static mesh van de item opvragen, aan de hand van welk item het is zal hij terug teleporteren naar het orginele spawn point. 

![OutOfBounce System](https://github.com/LeonBoussen/Burrow/assets/70941003/6d9d4d88-8380-4540-887d-32249ce8ba44)

## Win/Lose System

In onze Win/Lose system casten wij als eerst naar het script `BP_Item`. Daarna kunnen wij dus de items gebruiken en laten herkennen met het `PickUp` systeem. Vervolgens doen we voor elke item een check of het item is ingeleverd. Het moment dat een Item is ingeleverd dan weet hij dat en checked hij voor elk item die gelinked staat per team. Het moment dat 1 van de teams dus alle 3 de Items heb ingeleverd dan runt hij door naar een andere code waarbij wij aangeven van is alles ingeleverd dan word je locatie veranderd naar een win map. Het moment dat je dus niet alle items heb ingeleverd maar het andere team wel dan word je locatie aangepast na de Lose map.

![Win/Lose System](https://github.com/LeonBoussen/Burrow/assets/70941003/00e7f79c-98f4-41c9-82dc-6955c42bd2d0)

## UI

### Start/Pause/Quit

Onze Start is gemaakt met wanneer je op een button clicked dan removed hij eerst alle **widget** wat horen bij het startmenu en vervolgens daarna kan je de teams kiezen welke character wie word, dit herkent hij door `Player Controller` op te vragen en dan zijn er maximaal 4 players dus hij vraagt ze voor alle 4. Dan assigned hij elk **character** die gekozen is door de host en spawned hij die characters in de map. Daarna klik je op start en dan removed hij nog eens alle **widgets** en dan begint de game.

![Start](https://github.com/LeonBoussen/Burrow/assets/70941003/8baa9440-310c-4271-ac7f-994b151a6589)

Ons **Pause Menu** werkt op het moment dat je op ESC drukt dan klik je op pauze en dan kan je na controls gaan of je kan op **Quit** game drukken. Als je op ESC drukt dan opent hij een widget die aangegeven staat als **Pause Menu** Daarna cast hij naar het script van **Pause menu** waarin wij als eerst checken of je **Hunter** of **Defender** bent. Want de Hunter en Defender hebben 2 verschillende controls settings. Daarnaast kan je ook op **Resume** klikken en dan gaat de game verder voor je en removed hij de widget van je beeld. Ook maken wij het moment dat je op **Quit** klikt dat de game afsluit. Het moment dat de host dit doet dan sluit het voor iedereen af.

![Pause](https://github.com/LeonBoussen/Burrow/assets/70941003/4bcff6dc-f4e8-4313-8d8e-b7080f7d0ba6)

### Tab Widget
De Firstperson die heeft een **Tab menu** en wat er dus gebeurt is wanneer je op tab drukt checked hij in welk team je zit en spawned hij de **widget** in die aangegeven is aan je team id. In elk menu bevat dan informatie waar staat welke items er gestolen moeten worden en welk items je zelf moet verdedigen
Hieronder zie je hoe we de Tab menu hebben gemaakt.
De FirstPerosn die heeft een **Tab Menu** en wij hebben dus een `bool` gemaakt het moment dat hij item in menu heb dan zet hij de `bool` op `true` en gaat hij eerst nog je `Team id` checken en dan je widget spawnen van welke team je bent, wij linken team **widgets** via een **custom event** en daar geeft hij dus aan welk team je bent en dan moment dat je weer op tab klikt dan zet hij de `bool` weer `false` en gaat je menu weg.

![Tab1](https://github.com/LeonBoussen/Burrow/assets/70941003/ad462751-019c-4fb5-9f5e-bc29847b6394)

Hieronder zie je dat het moment dat 1 van items word opgepakt in de map dan past hij de `widget` aan met dat de item opgepakt is en krijg  je in het **Tab menu** een andere aangegeven foto te zien waardoor er duidelijk is dat je item is opgepakt. Wij doen dit door in een `Loop` te checken welke item is opgepakt en hij gaat langs elk item in de `widget` tot hij herkent welke mesh dan is opgepakt en geeft hij die in de **Tab menu** aan welk item dat was.

![Tab2](https://github.com/LeonBoussen/Burrow/assets/70941003/e0a23303-2153-4827-bc01-06d2a44551cd)



