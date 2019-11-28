Met het voorbeeld van [Ian Johnson](http://bl.ocks.org/enjalot/0d87f32a1ccb9a720d29ba74142ba365) ben ik aan de slag gegaan om Mapbox en D3 te gaan combineren om mijn visualisatie te maken.

## initialiseren van een Mapbox
Voordat ik aan de slag kan met het initialiseren van een Mapbox kaart moet ik een api-key bemachtigen, dit doe ik door een account te registreren op hun website. 

Vervolgens kan ik de map gaan initialiseren en kan ik properties eraan mee geven. In de properties geef ik aan dat de map het id map moet krijgen, in de properties geef ik dat aan door container mee te geven. Ook geef ik het focus punt, een zoom-level en een kaart stijl die ik in [Mapbox studio](https://studio.mapbox.com/) gemaakt heb.
```
mapboxgl.accessToken = 'pk.eyJ1IjoiZGFtaWFudmVsdGthbXAiLCJhIjoiY2szNGdvcTA1MG0zYzNibnlyNW1nZWZreSJ9.fUYUVFTp1_PjhZ6HkC0SDQ'
const mapBox = new mapboxgl.Map({
    container: 'map',
    style: 'mapbox://styles/damianveltkamp/ck372eqvz19fl1ctfeghxifun',
    center: [0,40],
    zoom: 1.8
})
```

Voor mijn visualisatie is het niet nodig om de kaart te kunnen kantelen, daarom zet ik de Mapbox rotatie uit.
```
mapBox.dragRotate.disable();
mapBox.touchZoomRotate.disableRotation();
```

Nu ik mijn Mapbox kaart heb ingesteld moet ik een d3 projectie over de kaart heen maken. Ik begin met het invullen van een paar settings voor mijn d3 projectie.
```
const d3settings = {
        projection: getD3(mapBox),
        path: d3.geoPath(),
        svg: d3.select(mapBox.getCanvasContainer()).append('svg')
    }
```