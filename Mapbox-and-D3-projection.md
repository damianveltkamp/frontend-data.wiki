Met het voorbeeld van [Ian Johnson](http://bl.ocks.org/enjalot/0d87f32a1ccb9a720d29ba74142ba365) ben ik aan de slag gegaan om Mapbox en D3 te gaan combineren om mijn visualisatie te maken.

## initialiseren van een Mapbox
Voordat ik aan de slag kan met het initialiseren van een Mapbox kaart moet ik een api-key bemachtigen, dit doe ik door een account te registreren op hun website. 

Vervolgens kan ik de map gaan initialiseren en kan ik properties eraan mee geven. In de properties geef ik aan dat de map het id map moet krijgen, in de properties geef ik dat aan door container mee te geven. Ook geef ik het focus punt, een zoom-level en een kaart stijl die ik in [Mapbox studio](https://studio.mapbox.com/) gemaakt heb.
```javascript
mapboxgl.accessToken = 'pk.eyJ1IjoiZGFtaWFudmVsdGthbXAiLCJhIjoiY2szNGdvcTA1MG0zYzNibnlyNW1nZWZreSJ9.fUYUVFTp1_PjhZ6HkC0SDQ'
const mapBox = new mapboxgl.Map({
    container: 'map',
    style: 'mapbox://styles/damianveltkamp/ck372eqvz19fl1ctfeghxifun',
    center: [0,40],
    zoom: 1.8
})
```

Voor mijn visualisatie is het niet nodig om de kaart te kunnen kantelen, daarom zet ik de Mapbox rotatie uit.
```javascript
mapBox.dragRotate.disable();
mapBox.touchZoomRotate.disableRotation();
```

## D3 projectie over Mapbox plaatsen
Nu ik mijn Mapbox kaart heb ingesteld moet ik een d3 projectie over de kaart heen maken. Ik begin met het invullen van een paar settings voor mijn d3 projectie.
```javascript
const d3settings = {
    projection: getD3(mapBox),
    path: d3.geoPath(),
    svg: d3.select(mapBox.getCanvasContainer()).append('svg')
}
```

De d3 projection bereken ik met de getD3 functie, hieraan geef ik de mapbox kaart mee. Dit stuk code heb ik verkregen van de tutorial van [Ian Johnson](http://bl.ocks.org/enjalot/0d87f32a1ccb9a720d29ba74142ba365).

### getBoundingClientRect
Hiermee kan je de grote, breedte en positie ten opzichte van de viewport van de Mapbox ophalen, dit hebben we nodig zodat we de projectie breedte en hoogte kunnen gaan omrekenen.

### Formule voor berekenen van de projectie
In de formule worden 2 math functies gebruikt namelijk Math.PI en Math.pow

#### Math.PI
Hiermee krijg je de waarde van PI terug

#### Math.pow
Met math pow kan je herhaalbare vermenigvuldigingen van dezelfde "Basis" waarde berekenen. Denk bijvoorbeeld aan
```
 3*3*3*3 = 3⁴
``` 
en de uitkomst van deze berekening is dan 243.

#### Gehele berekening
Waarom deze berekening precies werkt heb ik niet kunnen achterhalen, echter weet ik wel waar het antwoord te vinden zou moeten zijn. Zoals aangegeven in de tutorial is deze berekening aan de hand van [de viewport-mercator-project](https://github.com/uber-common/viewport-mercator-project) code ontwikkeld.

```javascript
function getD3(mapBox) {
    const bbox = document.body.getBoundingClientRect();
    const center = mapBox.getCenter();
    const zoom = mapBox.getZoom();

    // 512 is hardcoded tile size, might need to be 256 or changed to suit your map config
    const scale = (512) * 0.5 / Math.PI * Math.pow(2, zoom);

    const d3projection = d3.geoMercator()
        .center([center.lng, center.lat])
        .translate([bbox.width/2, bbox.height/2])
        .scale(scale);
    return d3projection;
}
```

## Plotten van data op de D3 projectie
Nu ik een Mapbox kaart heb en daaroverheen een D3 projectie heb geplaatst kan ik aan de slag gaan met het plotten van mijn "Bubbles" op de kaart. In het volgende stuk code haal ik mijn data op en roep ik de renderD3 functie aan. Aan deze functie geef ik de volgende waardes mee
* d3 Projection
* d3 Path
* d3 Svg
* Mapbox kaart
* Data

```javascript
async function init(mapBox) {
    const d3settings = {
        projection: getD3(mapBox),
        path: d3.geoPath(),
        svg: d3.select(mapBox.getCanvasContainer()).append('svg')
    }
    const data = await getFeatures('/data/output/geoJsonData_0.json')
    renderD3(d3settings.projection,d3settings.path,d3settings.svg,mapBox,data)
}
```

### Render
Render wordt 1 keer aangeroepen, deze functie plaatst dus de inital "Bubbles" op de kaart.
Om te beginnen zeg ik dat ik voor elk land in data de functie plotBubbles wil aanroepen. Deze functie heeft de svg, country en de d3 projectie nodig.
```javascript
data.forEach(country => {
            plotBubbles(svg,country,projection)
        })
```

In de plotBubbles functie begin ik met het toewijzen van de projectie aan path.projection, vervolgens stel ik een radius in die ik later ga gebruiken om de grote van de "Bubbles" te bepalen. In de radius geef ik aan dat er gerekend moet worden voor 10000 waardes en dat de grote moet schalen tussen 10 en 50 pixels.
```javascript
path.projection(projection)
var radius = d3.scaleLinear()
    .domain([0, 10000])
    .range([10, 50]);
```
Vervolgens ga ik voor elk data punt in variable data een circle apenden

#### Belangrijke takeaways
Om de locatie van de "Bubble" in te stellen moet ik de cx en cy waarde aan de circle mee geven. Ook geef ik 3 mouse events mee aan de circles: mouseover, mouseleave en click. Met deze event kan ik later ervoor zorgen dat de circles van kleur veranderen wanneer er met de muis mee wordt geinteracteerd.

Om bij te kunnen houden welke circle bij welk land hoort geef ik een data attribuut mee aan het html element, de waarde van dit attribuut stel ik in op de naam van het land, dit zorgt ervoor dat ik later tijdens het schrijven van mijn update functie makkelijker de circles kan updaten.
```javascript
svg
    .selectAll('circles')
    .data([data])
    .enter()
    .append('circle')
    .attr('class', 'country-circle')
    .attr('data-country', (d) => {
        return d.featureObj.country
    })
    .attr('cx', (d) => { return projection(d.featureObj.coordinates)[0] })
    .attr('cy', (d) => { return projection(d.featureObj.coordinates)[1]; })
    .attr('r', (d) => { return radius(d.featureObj.amount); })
    .on('mouseover', mouseoverHandler)
    .on('mouseleave', mouseleaveHandler)
    .on('click', mouseclickHandler)
```

### Update
Wanneer de gebruiker interacteert met de mapbox view moeten de "Bubbles" geupdate worden. Om te zien of de view aangepast is zeg ik dat op de map gekeken moet worden of er een viewreset of viewmove plaats vind. Wanneer dit het geval is roept hij de update functie aan. 
```javascript
map.on('viewreset', function() {
    update()
})
map.on('move', function() {
    update()
})
render()
```
Omdat de view van de kaart aangepast is begin ik met het opnieuw berekenen van de D3 projectie door gebruik te maken van de getD3 functie. En vervolgens koppel ik de nieuwe projection weer aan de path.projection. Nu de projectie weer klopt ga ik beginnen met het aanroepen van de updateBubles functie voor elk item in mijn variable data. Vervolgens selecteer ik elke circle en ga kijken welke circle bij het huidige geloopte datapunt hoort. Dit doe ik dus door te kijken of het data attribuut country overeenkomt met country name uit mijn data item. Wanneer hij de juiste circle tegenkomt past hij de cx en cy waarde aan zodat de circle weer goed op de projectie wordt vertoond.
```javascript
function update() {
    data.forEach(country => {
        updateBubles(svg,country,projection)
    })
    function updateBubles(svg, data, projection) {
        projection = getD3(map);
        path.projection(projection)
        const selection = d3.selectAll('.country-circle')
        selection._groups[0].forEach(circle => {
            (data.featureObj.country == circle.dataset.country) &&
                d3.select(circle)
                    .data([data])
                    .attr('cx', (d) => { return projection(d.featureObj.coordinates)[0] })
                    .attr('cy', (d) => { return projection(d.featureObj.coordinates)[1] })
        })
    }
}
```

### Mouse events
Nu ik een werkende kaart heb met geplotte "Bubbles" waarvan de locatie aangepast wordt wanneer de gebruiker interacteert met de kaart kan ik beginnen met het schrijven van de mouse events.

De volgende events moeten uitgewerkt worden
* Mouseover
* Mouseleave
* Mouseclick

#### mouseoverHandler & mouseleaveHandler functie
Met de mouseoverHandler functie geef ik aan dat de circle waar overheen wordt gehoverd een class hovered toegevoegd moet krijgen aan zijn class list, hierdoor kan ik met css de fill van de circle aanpassen. De mouseleaveHandler functie verwijdert de hovered functie uit de class list wanneer de gebruiker met zijn muis van de circle af gaat.
```javascript
function mouseoverHandler() {
    d3.select(this).classed('hovered',true)
}
function mouseleaveHandler() {
    d3.select(this).classed('hovered',false)
}
```

#### mouseclickHandler
Nu moet ik gaan fixen dat er een tooltip vertoond wordt wanneer er op een circle geklikt wordt. Ook moet de fill van de geklikte circle aangepast worden. Ik begin met het kijken of er al een tooltip geopend is, wanneer dit het geval is wordt de tooltip uit de dom verwijdert.

##### flagen van circles die geklikt zijn
Om bij te kunnen houden welke circles geklikt zijn wanneer de view wordt geupdate heb ik aan mijn data een property flag mee gegeven. Wanneer een gebruiker op een circle klikt wordt voor dat land de flag property op true gezet. Bij het uitvoeren van de mouselickHandler ga ik dus eerst kijken of er een item geflagd is en of dat item overeenkomt met het zojuist aangeklikte land, wanneer dit niet het geval is wordt er voor die items de property flag op false gezet. Wanneer hij een item tegenkomt waarvan de flag op true staat en het zojuist aangeklikte land hetzelfde land is blijft de flag op true staan.

##### Tooltip aanmaken
Voor het zojuist aangeklikte land append ik een tooltip div, hierin ga ik een piechart vertonen met daarin de soorten wapens die gevonden zijn in dat land. Ik gebruik 4 functies om de tooltip in elkaar te zetten
* constructTooltipHeader
  * Met deze functie bouw ik de h2 heading in de div op
* constructTooltipParagraph
  * Hierin bouw ik de paragraaf tekst voor onder de header op
* constructWeaponChart
  * Hierin bouw ik de piechart met d3 en append de svg aan de tooltip div
* constructWeaponList
  * Hierin bouw ik een lijst op met alle wapen categorieën en het aantal wapens uit die bepaalde categorie
```javascript
function mouseclickHandler(item) {
    removeTooltip()
    data.forEach((d) => {
        (d.featureObj.flag == true && this.dataset.country != d.featureObj.country) ? d.featureObj.flag = false :
            (d.featureObj.flag == true && this.dataset.country == d.country) ? d.featureObj.flag = true : ''
    })
    if(item.featureObj.flag == false) {
        d3.select(this).classed('clicked',true)
        const div = d3.select('#view-container').append('div')
        div
            .attr('class', 'country-tooltip')
        constructTooltipHeader(item,div)
        constructTooltipParagraph(item,div)
        constructWeaponChart(item,div)
        constructWeaponList(item,div)
        setTimeout(function(){ div.classed('loaded',true) }, 100);
        item.featureObj.flag = true
    } else {
        d3.select(this).classed('clicked', false)
        d3.select('.country-tooltip').remove().exit()
        item.featureObj.flag = false
    }
}
```
##### Piechart opbouwen
Aan de hand van het voorbeeld op [D3 graph gallery](https://www.d3-graph-gallery.com/graph/pie_annotation.html) heb ik mijn pie chart opgebouwd.
```javascript
function constructWeaponChart(item,div) {
    const width = 350
    const height = 350
    const margin = 0
    const radius = Math.min(width, height) / 2 - margin

    // Add svg to the tooltip div
    const piechartSvg = div
        .append('svg')
        .attr('class', 'pie-svg')
        .attr('width', width)
        .attr('height', height)
        .append('g')
        .attr('transform', 'translate(' + width / 2 + ',' + height / 2 + ')');

    const pie = d3.pie()
        .value(function(d) {return d.value; })
    const data_ready = pie(d3.entries(item.weaponObj))

    const arcGenerator = d3.arc()
        .innerRadius(0)
        .outerRadius(radius)

    piechartSvg
        .selectAll('slices')
        .data(data_ready)
        .enter()
        .append('path')
        .attr('d', arcGenerator)
        .attr('fill', function(d){
            return d.data.key == 'unknown' ? '#FF757B' :
            d.data.key == 'vuurwapens' ? '#499DCC' :
            d.data.key == 'spangeschut' ? '#B33037' :
            d.data.key == 'werpwapen' ? '#FFFC8F' : console.log('Cultural object has not been placed in a category', d.data)
        })
        .attr('stroke', '#fff')
        .style('stroke-width', '2px')

    piechartSvg
        .selectAll('slices')
        .data(data_ready)
        .enter()
        .append('text')
        .text(function(d){
            return d.data.key
        })
        .attr('transform', function(d) { return 'translate(' + arcGenerator.centroid(d) + ')';  })
        .style('text-anchor', 'middle')
        .style('font-size', 17)

    return div
}
```

##### Header, paragraaf en weapon list opbouwen
In de constructTooltipHeader bind ik een h2 element met als text het land, voor de paragraaf doe ik hetzelfde alleen append ik dan en P element aan de div met daarin een tekst.

De constructWeaponList functie append een UL en gaat voor elk wapen type een LI met daarin de wapen categorie tekst + aantal apenden in de UL.
```javascript
function constructTooltipHeader(item,div) {
    div
        .append('h2')
        .text(item.featureObj.country)
    return div
}

function constructWeaponList(item,div) {
    const entries = Object.entries(item.weaponObj)
    const ul = div.append('ul')
    entries.map(weapon => {
        // TODO List bouwen met wapen type en aantal
        ul.append('li').text(weapon[0] + ' ' + weapon[1])
    })
    return div
}

function constructTooltipParagraph(item,div) {
    const output = 'Hier ziet u de wapen collectie van ' + item.featureObj.country + '.'
    div.append('p').text(output)
    return div
}
```