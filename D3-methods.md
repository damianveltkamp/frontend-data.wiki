## .selectAll en .select
Met deze 2 functies kan je html elementen uit je dom selecteren om er vervolgens mee te kunnen werken.

## .data
In deze functie geef je de data mee waarmee je wilt gaan werken. Deze functie zal de data gaan koppelen aan de geselecteerde html elementen. 

## .enter
Deze functie gebruik je wanneer je met selectAll html elementen hebt proberen te selecteren en daar data aan gaat koppelen. Met de enter functie zal er door elk data punt die je toewijst in de .data functie waar nog geen html element voor is te vinden in de dom doorheen geloopt worden. Na de .enter functie kan je dus nieuwe html elementen gaan appenden aan de dom voor elk resterende data punt.

## .append
Voegt een html element toe aan de dom

## .exit
Deze functie gaat kijkt of er html elementen in de selectie zijn die niet een koppeling hebben met een data punt die je mee geeft in je .data functie. Over de html elementen die geen koppeling hebben zal een loop uitgevoerd worden, nu kan je ze bijvoorbeeld met de .remove functie kunnen verwijderen.

