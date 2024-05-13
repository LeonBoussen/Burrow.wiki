[_**Home**_](https://github.com/LeonBoussen/Burrow/wiki)
## Team Selector

## Lan Server
Wanneer een speler een client start kom je in het start scherm, hier kan de speler kiezen of hij een game wilt hosten of joinen.
Host: 
Wanneer de speler op host klikt maakt hij een LAN (Local Access Network) session met de standaard Unreal engine Online Subsystem aan op port 7777.
Hierbij word mee gegeven dat elke sessie een maximaal van 4 spelers mag hebben.
De client word nu een host en laat de gamemap in in de load node word `?listen` gebruikt om aan te geven dat deze de clients die verbonden met de host ook de in gamemap gedropt worden inplaats van dat ze in de mainmenu blijven zitten of een eigen instance aanmaken van gamemap
wanneer je in gamemap zit zal je een widget zien waar een player count op staat. wanneer er 4 spelers in de lobby zitten zal dit scherm weg gaan en krijg je een character seletion screen

client:
Wanneer je op join klikt word de find sessions node aangeroepen, omdat we de standaard settings van Online Subsystem gebruiken hoeven we hier ook niks aan te passen en gewoon de standaard settings gebruiken. Hier zoekt hij naar alle sessies die gehosten worden op het zelfde LAN en met port 7777.
Als er geen sessies gevonden zijn zal de speler een error melding krijgen links in het scherm "Failed to find session"
Wanneer alle sessies gevonden zijn loopt hij door de sessies om de eerst mogelijke sessie te joinen, een sessie is joinbaar wanneer er minder dan 4 mensen verbonden zijn met die sessie, als de sessie 4 spelers heeft word hij geskipt en checked hij voor de volgende. Wanneer er geen sessies zijn om te joinen of alle gehosten sessies zitten vol kan de client niet joinen. Als de speler niet kan joinen zal hij links boven in het scherm te zien krijgen failed to join.
Ook wanneer een client outdated is en een updated host probeerd to joinen dan zal hij de sessie niet kunnen joinen.
Wanneer je een sessie joined krijg je een widget te zien met een speler count. wanneer er 4 mensen in de lobby zitten zal de server voor elke speler een team en een character / rol selecteren 


## 3th Person Camera 

### Camera Lock
Onze 3th Person **Camera Lock** werkt met `View Pitch Min/Max` en `View Yaw Min/Max`. Onze Code staat gelinked aan de zoom in en zoom out code waarbij wij ook een maximum hebben aangegeven voor hoe ver je kan inzoomen en uitzoomen. Met `View Pitch` en `View Yaw` kunnen wij een minimum en maximum **Rotation** aangeven tot hoe ver de camera kan roteren. Wij hebben dit gedaan zodat je niet door de hele map kan rondraaien en je dan je **Character** kwijt bent.

### Camera Zoom 

Wij hebben met de camera lock een manier gevonden waarbij we 3 aangeven coördinaten mee geven het moment dat je uitzoomt. Je heb de standaard verte van de camera en dan daarna elke keer dat je `Mouse Wheel Up` doet dan zoom je per coördinaat uit op de aangegeven waarde. Je kan ook opnieuw weer inzoomen door `Mouse Wheel Down` te doen en dan word je weer met dezelfde waarde die aangegeven zijn ingezoomd. Wij hebben deze Mechanic toegevoegd omdat de 3th Person dan de hele map kan zien en de FirstPerson hiermee kan helpen.  

## Melee
Voor de melee hadden we een aantal opties waaronder: ```Hit/Triggerbox``` of ```Line Trace```. Wij hebben gekozen voor de ```Line Trace``` omdat er gewoon in 1 rechte lijn wordt gekeken en dan checkt of er een speler in zit. Je slaat door op je `linker muisknop` te drukken. Als er een speler in de lijn zit, wordt de speler verwijderd uit de wereld en wordt weer terug gezet bij hun startpunt. De lijn grote wordt bepaald door ******2 ontzichtbare arrows****** die voor de camera van de speler staan, waarvan het begin en eindpunt wordt gebruikt voor de lengte. Ook werkt het consistenter dan een ```hit/triggerbox``` omdat de code uitgebreider is en omdat dat met een animatie werkt die de speler moet raken waardoor het soms lijkt dat je de speler wel raakt maar dat je dat eigelijk niet doet.

## Pickup
Bij het pickup systeem hebben wij gekozen om een trigger box te gebruiken, deze triggerbox zit rondom het item wat je zou kunnen oppakken met de keybind `E`. Wij hebben dit gemaakt met een blueprint systeem waarbij als de blueprint in de scene sleept je de item op de lege static mesh kan invullen en hij altijd opgepakt kan worden maakt niet uit wat voor item.

Wij hebben het pickup systeem gebouwd met een `For Each Loop` waarin wij een `Array` maken die linked staat aan de `PickUp` functie, wij hebben het object gelinked als `Target Actor` en dus wanneer het true is dan pakt hij de item op. Wij hebben vervolgens gemaakt dat je een `Static Mesh` heb die standaard leeg is op onze item blueprint zodat je niet elke keer het script opnieuw ergens op moet slepen maar je 1x in de scene je blueprint hoeft te plaatsen en dan daar altijd een item kan toevoegen en die je altijd kan oppakken, het enige wat je zelf wel steeds moet aanpassen is de triggerbox dat die evengroot is als het item die je wilt oppakken. Vervolgens checken wij welke item model gelinked staat aan de `Target` en dat is het item die je dan in je hand ziet als je het vasthoudt. Vervolgens doen we waarbij we de item `Setten` een check met `SetVisibility` of je het item vast heb, als deze op true staat dan destroyed hij het object wat je net heb opgepakt 

