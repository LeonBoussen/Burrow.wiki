[_**Home**_](https://github.com/LeonBoussen/Burrow/wiki)
## Game Beschrijving

Onze game bestaat uit 4 players. Je speelt een 2 tegen 2 waarbij beide teams een Hunter en een Defender hebben. De bedoeling van het spel is om 3 items te collecten en terug te brengen naar jou base. Deze items Spawnen in aan het begin van het spel op een random locatie. 

De Defenders kunnen de items alleen zien via een Tab Menu waar de items met een logo zijn aangegeven, De Defenders moeten communiceren aan de Hunter hoe de Items eruit zien zodat de Hunter die kan gaan stelen en inleveren. De Hunter moet de Items goed zoeken want die zijn goed verstopt maar de Hunter kan deze items makkelijker zien omdat die een side view camera heeft dus de gehele map kan zien, de Hunter kan ook in en uit zoomen vanuit de camera view met scroll wheel. De Defender zit in First Person dus vandaar dat deze niet de map kan zien en hiervoor zorg je ervoor dat de communicatie een belangrijk onderdeel is van dit spel. Spraak communicatie gebeurt alleen binnen een team dat kan via een call of dat je naast elkaar zit in het echt. 

Voor de Hunter is het wel lastig maar als je de Items heb te horen gekregen van de Defender van jou team dan word het makkelijker. De Defender moet natuurlijk zijn eigen Items beschermen en ook die kan hij zien in zijn Tab Menu. Hierbij kan hij vragen of de Hunter kan doorgeven van zijn team waar die liggen of dat misschien de enemy Hunter de Items heeft te pakken. Op deze manier kan je de andere Hunter stoppen door hem te slaan met de schep die alleen de Defender heeft en word die Hunterteruggestuurd naar zijn spawn en dropt hij de item die hij dan bij zich had en kan jij als Defender de Item opnieuw verstoppen.

Je moet als Hunter dus 3 items inleveren in je inleverpunt die aangeven staat in de map. Het moment dat jij deze ingeleverd heb dan heb jij de game gewonnen en word je in een "You Won" map gebracht en de tegenstander in "You Lose" map. Hierna is de game dus voorbij en kan je nog een keer spelen.

***


### Game Interaction

* Actie:			**De Defender slaat de hunter (met de gegeven schep).**
* Gevolg: 	        **De Hunter gaat terug naar spawn en het item dropt.**
	
* Actie:			**De Defender slaat een Defender.**
* Gevolg:		**De geslagen Defender gaat terug naar spawn.**

![](https://github.com/LeonBoussen/Burrow/blob/master/DocumentatieFiles/Functioneel%20Ontwerp/Flowchart.png)

Hierboven zie je een flowchart van de bedoeling van onze characters in de game, dit hebben wij gemaakt zodat het voor ons als developers zelf ook duidelijker werd wat gemaakt moest worden per character.

## Core Gameplay
* Defender en de Hunter kunnen allebei lopen door de Burrow met `WASD`
* De Hunter en Defender kunnen items oppakken met `E`. Als Defender kan je alleen je eigen Items oppakken en Hunter alleen de Items oppakken die gestolen moeten worden. De Defender ziet dan in zijn Tab Menu dat de item opgepakt is.
* Bij het verzamelpunt kan de Hunter een item droppen die hij heb opgepakt en dat doet hij met `E`. De Defender hoeft natuurlijk niks in te leveren maar dropt ook de Items met `E` om ze neer te leggen tijdens het verstoppen.
* De Defender kan de Hunter slaan met een schep, dit doet hij met door zijn linker muis knop te klikken. Je kan slaan door 1x op je muis te drukken, de snelheid van het slaan duurt even lang als de animatie zodat het zo seamless werkt.
* Beide Characters hebben een Double Jump zodat je makkelijkere over de dingen heen komt die moeilijk te halen zijn en hierdoor variatie komt in de hoogtes. Dit doet hij door 2x `spatie` te klikken

## Melee
Als de Defender role heb je een schep waarmee je de tegenstanders kan slaan om ze weer terug te sturen naar hun startpunt. Om te slaan druk je op je linkermuisknop en je kan zien waar je slaat door middel van een crosshair in het midden van je scherm. Ook zit er een kleine delay op van 1 seconden zodat je niet slaan kan spammen. Als een tegenstander een item vast heeft en jij slaat hem met de schep wordt het item op de grond gegooit en de tegenstander wordt weer terug gezet naar hun startpunt. Slaan heeft ook een animatie om te laten zie dat je de actie uitvoerd.

![Visual Sheet Melee](https://raw.githubusercontent.com/LeonBoussen/Burrow/Documentatie_visualsheet/DocumentatieFiles/Functioneel%20Ontwerp/Visual%20sheet%20Melee.jpg) 

## Items
Wij hebben in totaal 6 verschillende items in onze game zitten die collected kunnen worden. Beide teams moeten 3 items collecten en inleveren. Het team die als eerste alle 3 de items bij het inlever punt heeft ingeleverd winnen het spel. De items die je moet verdedigen als team ligt aan je eigen kant van de map. Dit kan je duidelijk zien door het kleur thema van de map. De Defenders kunnen alleen hun eigen items oppakken om te verstoppen en de Hunters kunnen alleen de items oppakken van de tegenstanders. Als de Hunter een item van de tegenstander heeft opgepakt moet hij die inleveren bij zijn eigen inleverpunt aan de spawnside van je eigen team. Als je met een item in je hand wordt geslagen valt het item op de grond waar je voor het laatst was.
Als er een item is opgepakt of ingeleverd is kan de defender dit zien linksboven in zijn scherm door middel van widgets. Daar staat ook welke items het team moet stelen.

![Visual Sheet Pickup/Drop](https://raw.githubusercontent.com/LeonBoussen/Burrow/Documentatie_visualsheet/DocumentatieFiles/Functioneel%20Ontwerp/Visualsheetpickupdrop.jpg)


## Lan Server
Wanneer een speler een client start kom je in het start scherm, hier kan de speler kiezen of hij een game wilt hosten of joinen.

**Host:**

Wanneer de speler op host klikt maakt hij een LAN (Local Access Network) session met de standaard Unreal engine Online Subsystem aan op port 7777.
Hierbij word mee gegeven dat elke sessie een maximaal van 4 spelers mag hebben.
De client word nu een host en laat de gamemap in in de "load level" node. Hier word `?listen` gebruikt om aan te geven dat deze de clients die verbonden met de host ook de in gamemap gedropt worden inplaats van dat ze in de mainmenu blijven zitten of een eigen instantie aan te maken van gamemap.
Wanneer je in gamemap zit zal je een widget zien waar een player count op staat. Wanneer er 4 spelers in de lobby zitten zal dit scherm weg gaan en krijg je een character seletion screen.

**Client:**

Wanneer je op join klikt word de find sessions node aangeroepen, omdat we de standaard settings van Online Subsystem gebruiken hoeven we hier ook niks aan te passen en gewoon de standaard settings gebruiken. Hier zoekt hij naar alle sessies die gehost wordt op het zelfde LAN en met port 7777.
Als er geen sessies gevonden zijn zal de speler een error melding krijgen links in het scherm "Failed to find session"
Wanneer alle sessies gevonden zijn loopt hij door de sessies om de eerst mogelijke sessie te joinen, een sessie is joinbaar wanneer er minder dan 4 mensen verbonden zijn met die sessie, als de sessie 4 spelers heeft word hij geskipt en checked hij voor de volgende. Wanneer er geen sessies zijn om te joinen of alle gehosten sessies zitten vol kan de client niet joinen. Als de speler niet kan joinen zal hij links boven in het scherm te zien krijgen failed to join.
Ook wanneer een client outdated is en een updated host probeerd to joinen dan zal hij de sessie niet kunnen joinen.
Wanneer je een sessie joined krijg je een widget te zien met een speler count. wanneer er 4 mensen in de lobby zitten zal de server voor elke speler een team en een character / rol selecteren 

### Players joining:

![PlayerJoined](https://raw.githubusercontent.com/LeonBoussen/Burrow/Documentatie_visualsheet/DocumentatieFiles/Functioneel%20Ontwerp/PlayersJoined.jpg)

### Players Joined:

![PlayersJoined](https://raw.githubusercontent.com/LeonBoussen/Burrow/Documentatie_visualsheet/DocumentatieFiles/Functioneel%20Ontwerp/SelectionScreen.jpg)

## Win/Lose

Je hebt natuurlijk een Win/Lose condition in onze game. Het moment dat je alle 3 de items heb ingeleverd in de put dan heb je de game gewonnen en word je na een map gestuurd waarbij aangegeven staat dat je gewonnen heb. Het moment dat je het verliezende team bent word je naar een Lose map gebracht en daar word dus duidelijk dat je niet gewonnen heb. 

## Out of Bounce
Wij hebben een out of bounce gemaakt omdat onze map soms beetje glitches heeft met colliding van de map en character zelf. Hierdoor hebben we gedaan als de item uit de map valt dat hij terug spawned bij zijn spawn positie waar die verstopt was. Dus als je het item verliest ergens moet je wel helemaal terug bij de plek waar je hem heb gevonden.

## UI
### Start Scherm
In het startscherm staat een knop genaamt play. Als je daar op drukt ga je naar een ander startscherm met 2 opties. Je heb een knop met Host Session en een knop met Join Session. Als je op Host session drukt maak je een local server aan die door mensen op het zelfde netwerk in het spel kunnen joinen. En als je op Join Session drukt zoek je voor een locale server. Als er een is join je die en als er geen is aangemaakt of hij is al vol gebeurt en niks.

![Startscherm](https://github.com/LeonBoussen/Burrow/assets/70941003/d92e807b-aa23-471d-91c2-210bbc8c3db4)

### Team en Rol Selector
Wanneer er 4 spelers in een game zitten krijgt de server/host een scherm waar hij kan kiezen welke speler in welk team zit en welke rol ze krijgen. Dit bespreek je dan samen zodat je kan kiezen wie bij wie hoort en welke character je speelt. De 2 keuzes vallen onder **hunter** of **defender**. De hunter is hierbij dus degene die de spullen moet stelen waarbij de defender dus de items moet beschermen. Het moment dat alle 4 de spelers zijn aangegeven bij hun team dan kan de host op start klikken en dan spawn je in de map op de aangegeven spawn positie en begint de game.
 

### Pause Menu
Als je op de knop ESC drukt op je toetsenbord open je het pauze menu. In het pauze menu staan er 3 knoppen. De Resume knop, De Controls knop en de Quit knop. Als je op de Resume knop drukt sluit het Pauze Menu en dan kan je weer verder spelen. Als je op de Controls knop drukt, open je een ander menu met de controls voor jou rol/character die je speelt. En als je op de Quit knop drukt sluit het spel af.

### Tab Menu
Als Defender heb je een tab menu gekregen waarbij er items staan welke je moet stelen en welke je moet verdedigen. Je moet communiceren hierdoor naar jou Hunter welke Items hij moet pakken aangezien jij de enige bent die ze kan zien. Hieronder zie je hoe het eruit ziet in ons spel.

![tabMenu](https://github.com/LeonBoussen/Burrow/assets/70886377/60c2cbe2-d8dc-4594-a1b4-37bad0b62da9)
