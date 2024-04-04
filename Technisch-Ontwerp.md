[_**Home**_](https://github.com/LeonBoussen/Burrow/wiki)
## Team Selector

## Lan Server

## 3th Person Camera

## Melee
Voor de melee hadden we een aantal opties waaronder: Sphere, Hit/Triggerbox of Line Trace. Wij hebben gekozen voor de Line Trace omdat hij de speler dan alleen rekening hoeft te houden. Ook werkt het consistenter dan een hit/triggerbox omdat je dan vaker kan missen en met een line is het wat acurater. (moet veel duidelijker en meer uitbreiden + Gifs en screenshots voor duidelijkheid)

## Pickup
Bij het pickup systeem hebben wij gekozen om een trigger box te gebruiken, deze triggerbox zit rondom het item wat je zou kunnen oppakken met de keybind **E**. 
Wij hebben het pickup systeem gebouwd met een for each loop waarin wij een array maken die linked staat aan de pick up functie, wij hebben het object gelinked als target actor en dus wanneer het true is dan pakt hij de item op. Vervolgens checken wij welke item model gelinked staat aan de target en dat is het item die je dan in je hand ziet als je het vasthoudt. Vervolgens doen we een waarbij we de item **setten**een check met **SetVisibility** of je het item vast heb, als deze op true staat dan destroyed hij het object wat je net heb opgepakt 

