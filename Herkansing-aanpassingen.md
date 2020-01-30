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