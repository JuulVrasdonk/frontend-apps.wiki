# Donderdag 25 November

## Frustratie, frustratie, frustratie

Vandaag ben ik begonnen met het ombouwen van mijn datavisualisatie zodat 
het binnen react werkbaar is. Van tevoren dacht ik het niet heel veel werk zou 
zijn. En wat had ik het mis. Ik heb van alles en nog wat geprobeerd. 

Ik neem je mee: 

Eerst kwam ik erachter dat je in react geen cdn kan gebruiken dit is een probleem voor 
mijn GSAP, D3 en Mapbox. Ik moest dit eerst installeren via de terminal. 
Gelukkig was de documentatie hier goed voor bij GSAP en D3.

Voor GSAP kon ik: 
```yarn add gsap```
gebruiken.

En voor D3 kon ik: 
```yarn add d3```
gebruiken.

Maar voor Mapbox was dit niet goed te vinden.
Ik besloot toch: 
``` yarn add mapboxgl```
te proberen. 
En ja hoor het werkte. 

Na het installeren moest ik de GSAP, D3 en Mapboxgl alleen nog even importeren. 
Voor GSAP lukte dit simpelweg door: 
```jsx
import { gsap } from "gsap";
```
te gebruiken.

Voor D3 moest ik deze notatie: 
```jsx
import * as d3 from "d3";
```
gebruiken. 

Maar bij Mapbox ging het mis. 
In de documentatie van Mapbox stond dat ik: 
```jsx
import  mapboxgl  from '!mapbox-gl'; // eslint-disable-line import/no-webpack-loader-syntax
```
moest gebruiken. 
 
Dit werkte niet. 
React bleef maar aangeven dat ```Mapbox.accesstoken``` geen functie was. 
Ik denk dat het importen toch niet helemaal goed is gegaan.