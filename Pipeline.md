[_**Home**_](https://github.com/LeonBoussen/Burrow/wiki)
# Pre Production

## Afspraken

### Engine 

Wij hebben als team gekozen om in Unreal Engine te gaan werken omdat het een krachtiger engine is en het uiteindelijk ook beter helpt om een mooiere game neer te zetten. Ook werken de Developers liever in deze engine omdat het wat stabieler is dan Unity. 

### Onze rolverdeling bestaat uit:
### Developers

* **Scrum Master**: Damon Jellema
* **Lead Developer**: Leon Boussen 
* **Developer**: Timo Zandbergen

### Artist
* **Notulist**: Nisa Mese
* **Product Owner**: Luca Vermeulen
* **Artlead**: Julia Immink

### Github

Wij werken met Github om ons werk te delen en te merge. Wij werken hierbij met pull requests die goedgekeurd moeten worden door de Lead Developer. De reden waarom wij werken met pull requests werken is omdat je duidelijker kan zien als je merge conflicts heb en het hierdoor ook makkelijker op te lossen is zodat je geen problemen krijgt binnen in de game. Ook is hiermee werken overzichtelijker voor het hele team. 

Als de taak (Userstory) af is dan gaat de developer een pull request aanmaken om te merge met de Main branch. Wij bespreken meestal samen wanneer we een pull request willen goedkeuren omdat we die vaak gelijk nodig zijn of in de game willen hebben om te laten zien. Het moment dat de bestanden in de pull request niet gemerged kunnen worden, dat kan dan liggen aan dat er teveel errors zijn die niet opgelost kunnen worden binnen deze request, dan gaan de Lead Developer en de Developer die deze request heeft aangemaakt samen zitten om te bespreken om te kijken voor een oplossing. 

### Trello
Om overzichtelijk onze taken te bekijken gebruiken wij als team Trello. In onze Trello zetten wij: 
* Product Backlog
* Sprint Backlog
* To Do's
* Doing
* Done
* Pull Requests
* Merged
* Sprint Retrospective 

In onze product backlog staan alles Userstories die wij voor onze game willen gaan maken. Onze Userstories bestaan uit globale onderdelen van ons project. In onze sprint backlog zetten wij alle Userstories in die we in de huidige sprint maken. Deze Userstories bespreken wij aan het begin van een nieuwe sprint samen met het team. Ook kiezen wij aan het begin van de sprint aan welke Userstory je zou willen werken, wij maken hier vervolgens To Do's van. In onze Doing zetten wij onze gemaakte To Do's waarmee we op dat moment mee bezig zijn. Het moment dat je een To Do af heb zet je deze in Done.

Als een Userstory af is maak je een Pull Request aan op git en zet je de Userstory in Trello in het mapje Pull Request. Als de Pull Request is goedgekeurd is en gemerged is word het in het mapje Merged gegooid. Aan het einde van elke sprint gaan wij reflecteren over hoe de sprint is verlopen en dat vullen wij vervolgens in onze het mapje Sprint Retrospective.

### Standup/Standdown

Wij hebben besproken als team om elke ochtend om 09:15 een standup te houden in ons examen lokaal. Wij bespreken hier alles samen wat we gaan doen voor deze dag, en het moment dat er vragen zijn bespreken we dat ook meestal tijdens dit moment. 1 van onze teamgenoten noteert dit elke ochtend in onze Github bij de wiki in de standup file [**Standup**](https://github.com/LeonBoussen/Burrow/wiki/Standup). Ook doen wij aan het eind van de dag een stand down dit is meestal rond 15:30 en hier vertellen wij wat we de dag hebben gedaan en hebben we hier ook genoeg tijd om ons werk te laten zien wanneer we iets moois gemaakt hebben of feedback nodig hebben. 

# Production

## Afspraken

### Besprekingen tijdens Productie
Wij zijn tijdens de productie achter gekomen dat we soms niet helemaal begrijpen waar ieder mee bezig is. Wij hebben dus als team uiteindelijk besloten om dan wanneer er iets af is het te laten zien. Bij developers valt dit onder features, wanneer wij het werk samen merge hoe het er dan uitziet of bijvoorbeeld wanneer we art werk in de game zetten dat de artist kunnen zien wat wij ermee doen/hebben gedaan. 

Bij de Artist laten ze ook tijdens onze productie vaker hun werk zien, denk bijvoorbeeld aan wanneer ze schetsen hebben gemaakt van iets in de game dat ze feedback vragen voordat ze het gaan 3d modellen. Ze laten ook hun werk zien wanneer ze het 3d model hebben gebouwd en vragen ons ook hiervoor feedback. Daarna word het uiteindelijk in ons Unreal project gegooid om te kijken hoe het er dan uitziet en wat er mee gedaan kan worden.

### Art

Productie afspraken
- Thumbnails zijn vlug gemaakt en bedoeld om een idee over te brengen
- Concept art volgt de styleguide en wordt altijd gecheckt onder alle artists
- Vragen worden direct gesteld en onduidelijkheden direct aangegeven
- 2D art wordt gemaakt op een 1920x1080 canvas en volgen de ‘Naming Conventions’

### Modeling

Productie afspraken
- In Blender gebruik je scale op meters, en apply je al je transformations voor het exporteren
- In Blender gebruiken we de Crease-Modeling workflow
- 3D assets bevatten geen N-gons, geen dubbele faces, geen flipped normals en volgen de ‘Naming Conventions’
- In Substance Painter wordt de zelfgemaakte Smart Materials en export preset gebruikt, en de afgesproken baking settings toegepast
- Textures zijn 2048x2048 en volgen de ‘Naming Conventions’
- In Unreal worden de assets met een x 100 scale geïmporteerd en blijven de mappen schoon en overzichtelijk


### Scripting 

Wij hebben besloten als team te werken in blueprint system ( visual scripting ) van Unreal Engine. Wij werken met het blueprint system omdat wij hier meer ervaring in hebben en het is voor ons ook daardoor makkelijker is om in te werken. Omdat we met deze manier van coderen werken is er een probleem waar we tegen aan lopen. Voor dit probleem hebben wij samen een oplossing bedacht om dit te voorkomen.

Het moment dat als wij ons werk gaan mergen op Github krijgen wij merge problemen wanneer we in dezelfde script werken/hebben gewerkt. Dit lossen we op door niet tegelijkertijd in dezelfde file te werken, dit voorkomen we door goeie communicatie te hebben tussen de developers en dus duidelijk aangeven waaraan we gaan werken. Hieronder in onze Conventies zie je hoe wij werken in Unreal.

[_**Code Conventies**_](https://github.com/LeonBoussen/Burrow/wiki/Code-Conventions)

# Problemen
Tijdens het maken van onze game zijn wij tegen een aantal problemen aangelopen.

Wij zijn later in de productie achter gekomen om dedicated server te maken inplaats van dat een speler de host is dat had ons veel Replication problemen kunnen voorkomen die we uiteindelijk niet allemaal hebben kunnen fixen. Wij zijn hier te laat mee gekomen maar dit is wel een les geweest voor de volgende keer als we nog een Multiplayer game zouden willen maken.

### Hunter host
Aan het begin van het project bij het maken van multiplayer met 2 verschillende rollen kwamen wij er achter dat de host van de game niet de Hunter role (third Person) kon spelen omdat hij dan niet kon bewegen. Als host kon je wel als Defender role (First Person) spelen. Maar alle clients konden wel als beide rollen spelen. Wij hebben dit in de laatste week opgelost. Dit is gelukt door de third person movement inputs toe te voegen aan de first person `IMC default`. De `IMC default` is de movement code van unreal engine zelf. Door dit aan te passen kan je als host beide rollen weer spelen.

### Replication Items PickUp/Drop

Wij hadden een probleem dat de items opeens niet meer multiplayer based was met het droppen. Wij konden de items wel nog zien in de map en oppakken als elke speler, het moment dat je hem oppakte ging nog steeds alles goed, maar bij het droppen verdween de mesh van de item. Je kon wel nog colliden met de Item terwijl je hem niet zag. Het hele project hadden we hier geen last van tot het einde toen we iets nieuws hadden toegevoegd. Wij hadden een **Text** toegevoegd om duidelijk te geven bij de item. Maar door deze **Text** verdween de Items voor de clients. Wij zijn hier een hele dag mee bezig geweest en snapte er niks van. Op een gegeven moment realiseerde we dat het aan de Text code lag. Maar omdat we aan het einde van ons Project zaten hadden we niet genoeg tijd om dit op te lossen dus besloten we die **Text** weg te halen en de duidelijkheid van de `PickUp/Drop` items maar in de controls uit te leggen.

### Animatie Melee
Bij het implementeren van animaties voor de melee feature werkten de animatie replication niet op de clients. Ook wilt de first person player niet terug gaan naar de default animatie sequence na het afspelen van de melee animatie. Dat hebben wij niet kunnen vinden waar het probleem zit dus wij hebben een een andere optie gebruikt waardoor na het afspelen van de melee animatie gaat hij naar een wandel animatie op loop waardoor het lijkt alsof je een beetje loopt. Deze animatie kan alleen gezien worden door de first person player omdat de replication niet werkt. Andere spelers kunnen ook de melee animatie niet zien en alleen de ren en idle animatie.

### Game Crash

Onze game Crashed het moment dat de host een item dropt in de map. Het crashen is niet heel consistent want heel soms doet hij het wel nog. De crash is niet alleen wanneer we de game builden maar ook met testen in de engine, op dat moment crashed onze hele engine. Unreal geeft aan dat het aan memory zou kunnen liggen maar het moment dat wij oplossingen gingen proberen die we hebben opgezocht bleef het alsnog crashen. Wij hebben dit tot de dag van vandaag niet kunnen fixen omdat het een Unreal crash is van hun zelf. Dit is wel jammer want hierdoor mist de host 1 belangrijk ding.

### Oplossing voor Lag
Eerste probleem hadden wij lag in de game zitten omdat we met 4 mensen op dezelfde hotspot zitten want school internet blokkeert de port van Unreal communicatie ( port 7777 ). Games runnen niet goed op een hotspot dus we wouden met een desktop switch alle computers connecten via een LAN kabel. Hiervoor hebben wij eerst alle 4 computers verbonden aan een netwerk switch, daarna hebben wij in het configuratiescherm het netwerk adapter van LAN netwerk, hier hebben we elke computer een eigen ip adres gegeven. Daarna hebben wij de firewall open gezet op elke computer om de range van de gemaakte IP adressen toe te laten op alle verbindingen van deze IP adressen. Nu kunnen alle computer elkaar pingen ( communiceren ) in en uitkomende data, maar in Unreal 5.2 is er een bug geintroduceerd in de online subsystem waardoor ookal staat Use Lan aan hij alsnog WLan ( wifi ) wilt gebruiken en ookal zijn de configuratie files aangepast doet hij het alsnog niet.





 





