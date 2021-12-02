# Vrijdag 26 November

## Gister was frustrerend? Vandaag is het niet beter. 

Gister had ik aan het einde van de dag een artikel gevonden 
in de documentatie van GSAP. Hierin werd uitgelegd hoe je met React 
Hooks een normale Mapbox kaart in React kon krijgen. 

Zie hier het artikel: [https://docs.mapbox.com/help/tutorials/use-mapbox-gl-js-with-react/](https://docs.mapbox.com/help/tutorials/use-mapbox-gl-js-with-react/)

Hierin moest ik een aantal hooks installeren. 
Dat deed ik zo: 
```jsx
import React, { useRef, useEffect, useState } from 'react'
```

Daarna moest ik deze hooks gaan gebruiken. Dit was makkelijker gezegd dan gedaan. 
Dit betekende namelijk dat ik de code die ik al had moest ombouwen naar deze hooks. 

Het gedeelte van het renderen van de kaart was al beschreven in het artikel. Dat kon ik overnemen
en aanpassen naar mijn accesstoken en styling. 
```jsx
   mapboxgl.accessToken = 'pk.eyJ1IjoianV1bHZyYXNkb25rIiwiYSI6ImNrdnRnbW8ydjByZGgyb205ZmZvZWJjYW4ifQ.1kI6XuFZQ1JkxTAjgzjcrA'; 


export default function Map() {
    const mapContainer = useRef(null);
    const map = useRef(null);
    const [lng] = useState(10.5854738679537563);
    const [lat] = useState(25.83355015464672);
    const [zoom] = useState(1.8);


    useEffect(() => {
      if (map.current) return; // initialize map only once
      let d3Map = map.current;
      d3Map = new mapboxgl.Map({
        container: mapContainer.current,
        style: 'mapbox://styles/juulvrasdonk/ckw1xzwxt4kum14mprcvnfxq8', 
        center: [lng, lat], 
        zoom: zoom,
        minZoom: .5
      });
```
Nu moest ik alleen nog het D3 gedeelte in laden in mijn Mapbox kaart. 
Dit is me vandaag niet gelukt... Ik ga er Maandag maar weer met een frisse blik 
naar kijken. 
