## Introductie
Om te beginnen met het maken van een visualisatie moet ik ervoor zorgen dat ik de data uit de api kan ophalen, en vervolgens moet deze data opgeschoond worden zodat ik het in d3 kan stoppen.

## Gebruikte packages
* Node fetch
* fs

## Query
In mijn "sprql-playground" heb ik de query geschreven die ik ga gebruiken voor het ophalen van mijn data, onderstaande query haalt alle wapens op met de long/lat van het parentcountry.
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX gn: <http://www.geonames.org/ontology#> 
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>

SELECT ?cho ?title ?typeLabel ?long ?lat ?landLabel WHERE {

  <https://hdl.handle.net/20.500.11840/termmaster12435> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .
  ?foobar skos:exactMatch/wgs84:lat ?lat .
  ?foobar skos:exactMatch/wgs84:long ?long .
  ?foobar skos:exactMatch/gn:parentCountry ?land .
  ?land gn:name ?landLabel .
  ?cho edm:object ?type .
  ?cho dc:title ?title .
} LIMIT 10000
```

## Data fetchen
Doormiddel van de query en de url naar de api kan ik de data gaan ophalen. Deze data ga ik vervolgens verwerken in de processData functie.
```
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
```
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
            country: item.landLabel.value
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

## Landen samenvoegen en entries tellen
Wat ik nu nog moest doen is de landen in een set toevoegen, dit doe ik omdat ik elk land 1x in mijn array wil hebben. Voor elk land maak ik een object aan en ga ik vervolgens loopen over de opgehaalde data.features. In deze loop kijk ik of het huidige geloopte data.feature overeenkomt met het land uit de array, wanneer dit het geval is wordt er +1 gedaan om de amount en kan ik dus bij gaan houden hoe vaak een land voorkomt.

Wanneer ik de data verwerkt heb push ik het vervolgens in een array en return ik die zodat ik deze in mijn export kan gaan gebruiken als return waarde.
```
function processData(data) {
    const everyCountry = [...new Set(data.features.map(feature =>
        feature.properties.country
    ))]
    const featureArray = []
    everyCountry.forEach(land => {
        let newObj = new Object()
        data.features.filter(data => {
            if(data.properties.country === land) {
                if(newObj.country) {
                    newObj.amount += 1
                } else {
                    newObj.country = data.properties.country
                    newObj.amount = 1
                    newObj.coordinates = data.geometry.coordinates
                }
            }
        })
        featureArray.push(newObj = {
            featureObj: newObj,
        })
    })
    return featureArray
}
```