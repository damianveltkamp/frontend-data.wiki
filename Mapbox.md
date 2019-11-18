Met het voorbeeld van [Ian Johnson](http://bl.ocks.org/enjalot/0d87f32a1ccb9a720d29ba74142ba365) ben ik aan de slag gegaan om Mapbox en D3 te gaan combineren om mijn visualisatie te maken.

## initialiseren van een Mapbox
Voordat ik aan de slag kan met het initialiseren van een Mapbox kaart moet ik een api-key bemachtigen, dit doe ik door een account te registreren op hun website. 

Vervolgens kan ik de map gaan initialiseren en kan ik properties eraan mee geven. In de properties geef ik aan dat de map het id map moet krijgen, in de properties geef ik dat aan door container mee te geven. Ook geef ik het focus punt, een zoom-level en een kaart stijl mee.
```
mapboxgl.accessToken = 'pk.eyJ1IjoiZW5qYWxvdCIsImEiOiJjaWhtdmxhNTIwb25zdHBsejk0NGdhODJhIn0.2-F2hS_oTZenAWc0BMf_uw'
const map = new mapboxgl.Map({
    container: 'map',
    style: 'mapbox://styles/enjalot/cihmvv7kg004v91kn22zjptsc',
    center: [-0.1,51.5119112],
    zoom: 13.5
})
```