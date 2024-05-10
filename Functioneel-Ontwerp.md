[_**Home**_](https://github.com/LeonBoussen/Burrow/wiki)
## Game Beschrijving

Onze game bestaat uit 4 players. Je speelt een 2 tegen 2 waarbij beide teams een Hunter en een Defender hebben. De bedoeling van het spel is om 3 items te collecten en terug te brengen naar jou base. Deze items Spawnen in aan het begin van het spel op een random locatie. 

De Defenders kunnen de items niet zien maar de Hunters dus wel. De Hunter kan deze items zien omdat die een side view camera heeft dus de gehele map kan zien, de Hunter kan ook in en uit zoomen vanuit de camera view met scroll wheel. De Defender zit in First Person dus vandaar dat deze niet de map kan zien en hiervoor zorg je ervoor dat de communicatie een belangrijk onderdeel is van dit spel. Spraak communicatie gebeurt alleen binnen een team dat kan via een call of dat je naast elkaar zit in het echt. Verder is er een chat systeem waarin je tegen het andere team kan praten.

Als de Hunter van bijvoorbeeld team 1 niet verteld waar de items liggen word het lastiger voor de Defender van team 1 om de andere Hunter van team 2 te stoppen. Het moment dat je als Hunter een item heb opgepakt van de tegenstander moet je terug lopen na de verzamelpunt en heb je vervolgens 1 punt. Het eerste team dat alle 3 de items heb binnen gehaald wint het spel. 

De Defender kan de Hunter stoppen door hem te slaan met een schep, op het moment dat hij geslagen wordt dropt de item die hij vast had en word hij terug gestuurd naar het begin van de map. De Defender kan op dat moment de item die gedropt is oppakken en verstoppen. 

***


### Game Interaction

* Actie:			**De Defender slaat de hunter (met de gegeven schep).**
* Gevolg: 	        **De Hunter gaat terug naar spawn en het item dropt.**
	
* Actie:			**De Defender slaat een Defender.**
* Gevolg:		**De geslagen Defender gaat terug naar spawn.**

![](https://github.com/LeonBoussen/Burrow/blob/master/DocumentatieFiles/Functioneel%20Ontwerp/Flowchart.png)

Hierboven zie je een flowchart van de bedoeling van onze characters in de game, dit hebben wij gemaakt zodat het voor ons als developers zelf ook duidelijker werd wat gemaakt moest worden per character.

## Core Gameplay
* Defender en de Hunter kunnen allebei lopen door de Burrow met WASD
* De Hunter kan items oppakken met E vervolgens zie je linksboven op je beeldscherm dat je het item heb opgepakt en het verdwijnt ook in de wereld.
* Bij het verzamelpunt kan de Hunter een item droppen die hij heb opgepakt en dat doet hij met E. 
* De Defender kan de Hunter slaan met een schep, dit doet hij met door zijn linker muis knop te klikken. Je kan slaan door 1x op je muis te drukken, de snelheid van het slaan duurt even lang als de animatie zodat het zo seamless werkt.

## Melee
Als de Defender role heb je een schep waarmee je de tegenstanders kan slaan om ze weer terug te sturen naar hun startpunt. Om te slaan druk je op je linkermuisknop en je kan zien waar je slaat door middel van een crosshair in het midden van je scherm. Ook zit er een kleine delay op van 1 seconden zodat je niet slaan kan spammen. Als een tegenstander een item vast heeft en jij slaat hem met de schep wordt het item op de grond gegooit en de tegenstander wordt weer terug gezet naar hun startpunt. Slaan heeft ook een animatie om te laten zie dat je de actie uitvoerd.

![Visual Sheet Melee](https://raw.githubusercontent.com/LeonBoussen/Burrow/Documentatie_visualsheet/DocumentatieFiles/Functioneel%20Ontwerp/Visual%20sheet%20Melee.jpg) 

## Items
Wij hebben in totaal 6 verschillende items in onze game zitten die collected kunnen worden. Beide teams moeten 3 items collecten en inleveren. Het team die als eerste alle 3 de items bij het inlever punt heeft ingeleverd winnen het spel. De items die je moet verdedigen als team ligt aan je eigen kant van de map. Dit kan je duidelijk zien door het kleur thema van de map. De Defenders kunnen alleen hun eigen items oppakken om te verstoppen en de Hunters kunnen alleen de items oppakken van de tegenstanders. Als de Hunter een item van de tegenstander heeft opgepakt moet hij die inleveren bij zijn eigen inleverpunt aan de spawnside van je eigen team. Als je met een item in je hand wordt geslagen valt het item op de grond waar je voor het laatst was.
Als er een item is opgepakt of ingeleverd is kan de defender dit zien linksboven in zijn scherm door middel van widgets. Daar staat ook welke items het team moet stelen.

![Visual Sheet Pickup/Drop](https://raw.githubusercontent.com/LeonBoussen/Burrow/Documentatie_visualsheet/DocumentatieFiles/Functioneel%20Ontwerp/Visualsheetpickupdrop.jpg)

## UI
### Start Scherm

### Team en Rol Selector
* Wanneer er 4 spelers in een game zitten krijgt de server/host een scherm waar hij kan kiezen welke speler in welk team zit en welke rol ze krijgen. Dit bespreek je dan samen zodat je kan kiezen wie bij wie hoort en welke character je speelt. De 2 keuzes vallen onder **hunter** of **defender**. De hunter is hierbij dus degene die de spullen moet stelen waarbij de defender dus de items moet beschermen. Het moment dat alle 4 de spelers zijn aangegeven bij hun team dan kan de host op start klikken en dan spawn je in de map op de aangegeven spawn positie en begint de game.
 

### Pause scherm

### Game Over Scherm

