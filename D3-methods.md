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

## .attr
Met deze functie kan je een atribuut en een waarde toevoegen aan een html element, je kan dus bijvoorbeeld met de .attr functie een class met als value "country-circle" mee geven.
```javascript
.attr('class', 'country-circle')
```

## .style
Met deze functie kan je een bepaalde stijl met een waarde meegeven aan een html element, hier kan je dus bijvoorbeeld een font-size aanpassen.
```javascript
.style('font-size', 17)
```

## .on
Met deze functie kan je events koppelen aan de html elementen, je kan bijvoorbeeld voor een mouseover instellen dat je een bepaalde functie moet aanspreken. Hieronder een voorbeeld van welke .on events ik gebruik heb gemaakt.
```javascript
.on('mouseover', mouseoverHandler)
                .on('mouseleave', mouseleaveHandler)
                .on('click', mouseclickHandler)
```

## .classed
Met deze functie kan je een class toevoegen of verwijderen aan de class list van een html element. Om een class te verwijderen doe je het volgende
```javascript
.classed('donkey',false)
```
Om een class toe te voegen doe je het volgende
```javascript
.classed('donkey',true)
```

## .text
Deze functie voegt een text toe aan het geselecteerde html element. Hiermee kan je dus bijvoorbeeld wanneer je een h2 geappend hebt aan de dom de tekst waarde van de h2 instellen.

