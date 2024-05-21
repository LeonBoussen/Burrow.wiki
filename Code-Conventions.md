[_**Home**_](https://github.com/LeonBoussen/Burrow/wiki)

Overal Even nog schrijven hoe je het aanmaakt in de code
***


## Comments
De manier waarop wij commenten is dat wij 1 grote comment maken van wat de hele code is en in die algemene comment maken wij duidelijk wat de code doet zodat er geen verwarring komt tussen de developers

![Comments](https://github.com/LeonBoussen/Burrow/assets/70886377/004bd2b6-143f-4a1a-83bb-df833b1e4d71)


***

## Variabele

In Unreal heb je een **Components** tab waarbij je verschillende dingen kan toevoegen. Hieronder zie je bij de pijl hoe je een variabele aanmaakt. Als je die aanmaakt hoef je alleen een naam aan te geven.

![Overlay Variable](https://github.com/LeonBoussen/Burrow/assets/70886377/584934a5-0be9-47f7-a3a0-7f1d8fac3203)

Hieronder zie je de details van de variabele, om hier te komen hoef je alleen op de variabele te klikken in het **Components** tabje. Je kan bij de **Variabele Type** aanpassen wat voor type variabele je wil. Bij de Default Value kan je aangeven of het `True` of `False` is. Natuurlijk is dit een `Bool` maar bij een `Int` zou je hier een waarde kunnen meegeven.

![Bool_Variable ](https://github.com/LeonBoussen/Burrow/assets/70886377/f3c9625f-65ec-449f-a840-b0bb00612ea8)


***

## Function

Hieronder zie je bij de pijl hoe je een functie kan aanmaken. Ook dit maak je aan in de **Components** tab net zoals je de variabele toevoegd

![Overlay](https://github.com/LeonBoussen/Burrow/assets/70886377/e45bdf4e-6b45-4cbf-a402-7a469177dd97)

Als je dubbel klikt op de functie dan kom je in de functie. Deze functie kan je dan vervolgens gebruiken waar je wil. Meestal werk je in Unreal met een functie zodat de code er netter uitziet want in Unreal kan het moment dat je veel code gebruikt het nog weleens onduidelijk eruit zien.

![Function](https://github.com/LeonBoussen/Burrow/assets/70886377/fac40be5-7e04-4714-a755-5339da293f07)

## Replication

![Server_Multicast_Replication](https://github.com/LeonBoussen/Burrow/assets/70886377/36170318-d50c-46d0-9f5a-09ebe5e8df06)

![Client_RunOnServer_Replication](https://github.com/LeonBoussen/Burrow/assets/70886377/793da944-891e-4b2d-b878-81093ad18385)

![Replication_ToCode](https://github.com/LeonBoussen/Burrow/assets/70886377/811a33b7-0ee2-46c4-8df3-fb2d4bc019a7)

## Custom Events

`Event Tick` is een Custom Event van Unreal zelf die zich afspeelt elke frame per seconde in de game. Wij gebruiken `Event Tick` minimaal omdat wanneer je het te vaak gebruikt het performance based slechter wordt. In c# zie je dit als Update functie.

![Schermafbeelding 2024-05-13 092852](https://github.com/LeonBoussen/Burrow/assets/70886377/d91dff42-d151-46be-8c1b-6c45a4d75197)

Wij maken hieronder Custom Event aan die gelinked staat vanuit BPI Items, in die BPI Items maken wij een functie die linked staat aan de PickUp. En met deze event zorgen we voor dat elk moment dat de PickUp word gebruikt deze Custom Event afgaat en dan vervolgens deze code hieronder word afgespeeld.

![Schermafbeelding 2024-05-13 093813](https://github.com/LeonBoussen/Burrow/assets/70886377/f2d4766e-f376-4b53-bde5-475030ae09f8)


