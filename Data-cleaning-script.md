## Introductie
Om te beginnen met het maken van een visualisatie moet ik ervoor zorgen dat ik de data uit de api kan ophalen, en vervolgens moet deze data opgeschoond worden zodat ik het in d3 kan stoppen.

## Gebruikte packages
* Node fetch
* fs

## Query
In mijn "sprql-playground" heb ik de query geschreven die ik ga gebruiken voor het ophalen van mijn data, onderstaande query haalt alle wapens op met de long/lat van het parentcountry.
```javascript
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?cho ?wapenType ?landName ?lat ?long WHERE {
   <https://hdl.handle.net/20.500.11840/termmaster12435> skos:narrower* ?type .
   ?cho edm:object ?type .
   ?cho dc:type ?wapenType .
   ?cho dct:spatial ?place .
   ?place skos:exactMatch/gn:parentCountry ?land .
   ?land gn:name ?landName . 
   ?land wgs84:lat ?lat .
   ?land wgs84:long ?long
} limit 50000
```

## Data fetchen
Doormiddel van de query en de url naar de api kan ik de data gaan ophalen. Deze data ga ik vervolgens verwerken in de processData functie.
```javascript
fetchdata(settings.apiUrl, settings.query)
.then(data => processData(data))

async function fetchdata(apiUrl, query) {
    const rawData = await fetch(apiUrl + '?query=' + encodeURIComponent(query) + '&format=json')
    const json = await rawData.json()
    return json
}
```

## Processdata
Als eerst begin ik met het opbouwen van een feature object, hierin geef ik de long/lat value aan mee. Ook geef ik een propertie country mee, dit zodat ik later kan kijken hoevaak een land voorkomt.

Vervolgens push ik de feature objects in een array, en vervolgens schrijf ik deze array weg naar een file in mijn data output folder. Dit doe ik zodat ik niet elke keer de api hoef aan te spreken, je kan dan bijvoorbeeld zeggen dat je met een cron om het uur of aan het begin van een dag de data wilt ophalen en de file wilt overschrijven.
```javascript
function processData(data) {
    data.results.bindings
        .map(convertToFeatureObject)
        .map(pushFeatures)
    writeData(geoJson)
}

function convertToFeatureObject(item) {
    const feature = {
        type: 'Feature',
        properties: {
            // Add extra properties to the feature here i.e. Popups
            country: item.landName.value,
            weapontype: filterWeaponTypes(item)
        },
        geometry: {
            type: 'Point',
            coordinates: [
                parseFloat(item.long.value),
                parseFloat(item.lat.value)
            ]
        }
    }
    return feature
}

function pushFeatures(item) {
    try {
        geoJson.features.push(item)
    } catch(err) {
        console.log(err)
    }
}
```

## Wapen categorieën opbouwen
In deze functie check ik voor elk opgehaalde data entry of de weapontype string een bepaald stukje tekst heeft, en aan de hand van dat stukje tekst in de string schrijf ik de weapontype string om naar een wapen categorie die ik als overkoepelende categorie heb verzonnen.
```javascript
function filterWeaponTypes(item) {
    let string = item.wapenType.value.toLowerCase().trim()

    string.includes('bundel')
    || string.includes('model')
    || string.includes('werktuig')
    || string.includes('slinger')
    || string.includes('kostuum')
    || string.includes('vlechtwerk')
    || string.includes('landbouwgereedschap')
    || string.includes('kostuumset bruidegom')
    || string.includes('speelgoed')
    || string.includes('tempelattribuut')
    || string.includes('koker') ? string = 'unknown' : ''

    string.includes('pijl')
    || string.includes('katapult')
    || string.includes('boog') ? string = 'spangeschut' : ''

    string.includes('knots')
    ||    string.includes('schild')
    ||    string.includes('steen')
    ||    string.includes('degen')
    ||    string.includes('stok')
    ||    string.includes('staf')
    ||    string.includes('dolk')
    ||    string.includes('kris')
    ||    string.includes('drietand')
    ||    string.includes('bijl')
    ||    string.includes('knuppel')
    ||    string.includes('schede')
    ||    string.includes('mes')
    ||    string.includes('zijtand')
    ||    string.includes('zwaard')
    ||    string.includes('ploertendoder') ? string = 'handwapens' : ''

    string.includes('speer')
    ||    string.includes('harpoen')
    ||    string.includes('werp')
    ||    string.includes('lans')
    ||    string.includes('assegaai')
    ||    string.includes('lasso')
    ||    string.includes('bola') ? string = 'werpwapen' : ''

    string.includes('geweer')
    ||    string.includes('donderbus')
    ||    string.includes('pistool')
    ||    string.includes('draaibas')
    ||    string.includes('kanon')
    ||    string.includes('wapen')
    ||    string.includes('revolver')? string = 'vuurwapens' :  ''

    return string
}javascript
```

## Landen en wapens samenvoegen en entries tellen
Wat ik nu nog moest doen is de landen in een set toevoegen, dit doe ik omdat ik elk land 1x in mijn array wil hebben. Voor elk land maak ik een wapen en feature object aan en ga ik vervolgens loopen door de unieke landen array. In deze loop ga ik vervolgens over mijn opgehaalde data heen loopen en ga ik in die loop kijken of het land overeenkomt met het land die ik behandel uit de unieke landen array. Wanneer dit het geval is check ik of in mijn aangemaakte featureObj het land al voor komt, wanneer dit niet het geval is geeft hij het land, coordinaten, flag en een amount mee aan het object. Als ik wel in het featureObj dat land tegenkom telt hij bij amount 1 op. Hetzelfde trucje doe ik voor het weaponObj.

In deze loop ga ik checken of het land uit de data overeenkomt met het huidige geloopte land uit de set. Wanneer dit het geval is ga ik kijken of ik voor dat land al een wapen object heb aangemaakt voor het wapentype die ik nu in de loop behandel. Als dit het geval is tel ik bij de amount 1 op. Het zelfde doe ik voor het feature object.

```javascript
.then(() => {
        const everyCountry = [...new Set(geoJson.features.map(feature =>
            feature.properties.country
        ))]
        const featureArray = []
        everyCountry.map(country => {
            // Create new new objects for feature and weapons
            let weaponObj = new Object()
            let featureObj = new Object()

            geoJson.features.map(data => {
                if(data.properties.country === country) {
                    // TODO shorthand schrijven
                    if (weaponObj[data.properties.weapontype] != null) {
                        weaponObj[data.properties.weapontype] += 1
                    } else {
                        weaponObj[data.properties.weapontype] = 1
                    }

                    if(featureObj.country) {
                        featureObj.amount += 1
                    } else {
                        featureObj.country = data.properties.country
                        featureObj.amount = 1
                        featureObj.coordinates = data.geometry.coordinates
                        featureObj.flag = false
                    }
                }
            })
            featureArray.push(bundledObj = {
                featureObj: featureObj,
                weaponObj: weaponObj
            })
        })
        writeData(featureArray)
    })
```