# Maandag 29 November

## Een frisse blik helpt
Je wilt het niet geloven maar ik heb vandaag het probleem waar ik Vrijdag de hele middag mee heb 
zitten kloten opgelost binnen een uur. 

Ik zette eerst mijn D3 code buiten de ```useEffect()``` hook. 
Maar nu gebruik ik de D3 code binnen de ```useEffect()``` hook.

Op deze manier: 
```jsx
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

      // Ik maak een container variable en selecteer 
      // hierin de container waar mijn Mapbox map zich in bevindt
      const container = d3Map.getCanvasContainer();
    
    
      // Nu wil ik deze container koppelen aan D3. 
      // Dit moet om zometeen mijn SVG's op de kaart
      // te kunnen tekenen. Ik zet ook de z-index op 2
      // omdat de Mapbox anders boven de D3 graphics 
      // worden gezet. 
      const svg = d3
          .select(container)
          .append("svg")
          .attr("width", "100%")
          .attr("height", "100%")
          .style("position", "absolute")
          .style("z-index", 2)
        

      const data = input.default


      // In deze project functie zeg ik tegen Mapbox wat de coörinaten 
      // zijn uit mijn data array. 
      function project(d) {
          return d3Map.project(new mapboxgl.LngLat(d[0], d[1]));
      }
    
      // Hier geef ik aan hoe de data gevisualiseerd moet worden.
      const dots = svg
        .selectAll("circle")
        .data(data)
        .enter()
        .append("circle")
        .classed("dot", true)
        .attr("r", 5)
        .style("fill", "#1B60DB")
    
      // Nu render ik de dots SVG's naar de kaart door ze door de 
      // project functie heen te halen. Via cx en cy hieraan te 
      // koppelen verteld  mapbox via de project functie waar
      // de dots moeten komen. Fucking vet. 
      function render() {
          dots
            .attr("cx", d => {
                return project(d).x;
            })
            .attr("cy", d => {
                return project(d).y;
            });
      }
    
    
      // Hier voeg ik een kleine staggering animation toe met GSAP.
      const dotTl = gsap.timeline();
    
      dotTl.from(".dot", {
        duration: 1,
        opacity: 0
      })
      .from(".dot", {
          opacity: 0,
          scale: 0
      })
    
      .to(".dot", {
          scale: 1, 
          opacity: .7,
          stagger: .007, 
      })
    
        // Hier vertel ik wat dots moeten als ik in- of uitzoom of beweeg.
      render();
        d3Map.on("viewreset", render);
        d3Map.on("move", render);
        d3Map.on("moveend", render);
    });
``` 

Daarna maakte ik mijn kaart op in Sass en besloot ik verder te gaan.
***
## Eventlisteners in React

In de middag heb ik me bezig gehouden met het maken van een knop om 
de kaarten fullscreen te maken. Ik kwam er hier alleen heel snel achter dat
React echt wel anders is dan javascript. Vooral op het gebied van eventlisteners. 

In mijn vanilla javascript gedachte wilde ik een eventlistener gebruiken om een class toe te voegen aan de
kaart. Heel simpel. 

Maar niet in React. 
Het is me vandaag niet gelukt om de kaart in te zoomen. 