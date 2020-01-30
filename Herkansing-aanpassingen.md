Bij de eerste beoordeling bleek dat ik niet een ver genoeg update script voor mijn d3 had geschreven, ik had namelijk alleen een script die de locatie van de bolletjes op de kaart aanpaste wanneer de mapbox kaart gesleept werd. Maar dit was niet een update script voor waneer er met de data geïnteracteerd wordt.

Tijdens de beoordeling werd mij dus verteld dat ik bijvoorbeeld mijn pie chart interactief kon maken door wanneer er geklikt werd op een slice je 1 niveau dieper in de data kon gaan om te zien wat voor items er in een overkoepelende categorie zitten.

Ik ben begonnen door eerst onder het overkoepelende wapen categorie de individuele wapens op te slaan en te gaan tellen. Dit heb ik op dezelfde manier gedaan als het tellen van de overkoepelende categorie.

## Uitkomst
```json
"weaponObj": [
            {
                "categoryname": "spangeschut",
                "amount": 4459,
                "weaponnames": [
                    {
                        "weaponname": "boog",
                        "amount": 351
                    },
                    {
                        "weaponname": "pijl",
                        "amount": 4108
                    }
                ]
            },
            {
                "categoryname": "vuurwapens",
                "amount": 2906,
                "weaponnames": [
                    {
                        "weaponname": "kanon",
                        "amount": 720
                    },
                    {
                        "weaponname": "pistool",
                        "amount": 1160
                    },
                    {
                        "weaponname": "geweer",
                        "amount": 430
                    },
                    {
                        "weaponname": "donderbus",
                        "amount": 596
                    }
                ]
            }
        ]
```

## Update script
Door te klikken op een slice wordt de updatePie functie uitgevoerd, deze functie gebruikt de volgende parameters.
```javascript
    const piechartSvg = d3.select('g')
    const pie = d3.pie()
        .value(function(d) { return d.value.amount })
    const data_ready = pie(d3.entries(item.data.value.weaponnames))
    const arcGenerator = d3.arc()
        .innerRadius(0)
        .outerRadius(pieSettings.radius)
    const max = item.data.value.weaponnames.reduce(function(current, previous) {
        return {amount: Math.max(current.amount, previous.amount)}
    })
    const min = item.data.value.weaponnames.reduce(function(current, previous) {
        return {amount: Math.min(current.amount, previous.amount)}
    })
```

De max en min parameters gebruik ik om de hoogste en de laagste amount's te vinden zodat ik een normalize functie kan aanspreken om later de fill van de slices te bepalen aan de hand van het aantal gevonden items.

Vervolgens selecteer ik alle paden in de group en bind ik de nieuwe data. Ik pad de arc aan voor de slices en geef ze een andere kleur. Wanneer er meer data punten in de nieuwe data array zitten dan dat er paden zijn append ik voor die data punten extra paden.

Wanneer er te veel paden zijn voor de data punten verwijder ik de overgebleven met de functies .exit .remove
```javascript
    piechartSvg
        .selectAll('path')
        .data(data_ready)
        .attr('d', arcGenerator)
        .attr('fill', function(d){
            if(item.data.value.categoryname == 'vuurwapens' && !(min.amount == max.amount)) {
                return `rgba(73,157,204,${normalize(d.data.value.amount, min.amount,max.amount)})`
            } else if(item.data.value.categoryname == 'vuurwapens' && (min.amount == max.amount)) {
                return `rgb(73,157,204)`
            } else if(item.data.value.categoryname == 'spangeschut' && !(min.amount == max.amount)){
                console.log('heeeeeeey 1 ', min.amount, max)
                return `rgba(179,48,55,${normalize(d.data.value.amount, min.amount,max.amount)})`
             } else if (item.data.value.categoryname == 'spangeschut' && (min.amount == max.amount)) {
                return `rgb(179,48,55)`
            }
        })
        .enter()
        .append('path')
        .attr('d', arcGenerator)
        .attr('fill', function(d){
            if(item.data.value.categoryname == 'vuurwapens' && !(min.amount == max.amount)) {
                return `rgba(73,157,204,${normalize(d.data.value.amount, min.amount,max.amount)})`
            } else if(item.data.value.categoryname == 'vuurwapens' && (min.amount == max.amount)) {
                return `rgb(73,157,204)`
            } else if(item.data.value.categoryname == 'spangeschut' && !(min.amount == max.amount)){
                console.log('heeeeeeey 2')
                return `rgba(179,48,55,${normalize(d.data.value.amount, min.amount,max.amount)})`
            } else if (item.data.value.categoryname == 'spangeschut' && (min.amount == max.amount)) {
                return `rgb(179,48,55)`
            }
        })
        .attr('stroke', '#fff')
        .style('stroke-width', '2px')

    piechartSvg
        .selectAll('path')
        .data(data_ready)
        .exit()
        .remove()
```

Hetzelfde doe ik voor de text die bij de slices horen.
```javascript
    piechartSvg
        .selectAll('text')
        .data(data_ready)
        .text(function(d){
            return d.data.value.weaponname
        })
        .attr('transform', function(d) { return 'translate(' + arcGenerator.centroid(d) + ')';  })
        .enter()
        .append('text')
        .text(function(d){
            return d.data.value.weaponname
        })
        .attr('transform', function(d) { return 'translate(' + arcGenerator.centroid(d) + ')';  })
        .style('text-anchor', 'middle')
        .style('fill', '#fff')
        .style('font-size', 17)

    piechartSvg
        .selectAll('text')
        .data(data_ready)
        .exit()
        .remove()
```