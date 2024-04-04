[_**Home**_](https://github.com/LeonBoussen/Burrow/wiki)
## Team Selector

## Lan Server

## 3th Person Camera

## Melee
Voor de melee hadden we een aantal opties waaronder: Sphere, Hit/Triggerbox of Line Trace. Wij hebben gekozen voor de Line Trace omdat hij de speler dan alleen rekening hoeft te houden. Ook werkt het consistenter dan een hit/triggerbox omdat je dan vaker kan missen en met een line is het wat acurater. (moet veel duidelijker en meer uitbreiden + Gifs en screenshots voor duidelijkheid)

## Pickup
Bij het pickup systeem hebben wij gekozen om een trigger box te gebruiken, deze triggerbox zit rondom het item wat je zou kunnen oppakken met de keybind **E**. Wij hebben dit gemaakt met een blueprint systeem waarbij als de blueprint in de scene sleept je de item op de lege static mesh kan invullen en hij altijd opgepakt kan worden maakt niet uit wat voor item.

Wij hebben het pickup systeem gebouwd met een **`For Each Loop`** waarin wij een **Array** maken die linked staat aan de **PickUp** functie, wij hebben het object gelinked als **Target Actor** en dus wanneer het true is dan pakt hij de item op. Wij hebben vervolgens gemaakt dat je een **Static Mesh** heb die standaard leeg is op onze item blueprint zodat je niet elke keer het script opnieuw ergens op moet slepen maar je 1x in de scene je blueprint hoeft te plaatsen en dan daar altijd een item kan toevoegen en die je altijd kan oppakken, het enige wat je zelf wel steeds moet aanpassen is de triggerbox dat die evengroot is als het item die je wilt oppakken. Vervolgens checken wij welke item model gelinked staat aan de **Target** en dat is het item die je dan in je hand ziet als je het vasthoudt. Vervolgens doen we waarbij we de item **Setten** een check met **SetVisibility** of je het item vast heb, als deze op true staat dan destroyed hij het object wat je net heb opgepakt 

