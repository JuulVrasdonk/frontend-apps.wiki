# Donderdag 2 December

Vandaag was de laatste dag dat ik aan mijn frontend-app kon werken. 
Ik wilde graag nog in ieder geval mijn Tab section werkend krijgen. 

## Object meegeven 

Ik had in de ochtend bedacht dat ik de data van ieder continent in een object 
moest zetten zodat ik met ```setActiveContinent.Title``` de title van mijn Tabs kon renderen. 

Dat wilde ik op deze manier ongeveer doen: 
```jsx
<ButtonGroup>
        {continents.map(continent => (
          <Tab
            key={continent.Title}
            active={active === continent}
            onClick={() => setActiveContinent(continent.Title)}
          >
            {continent.Title}
          </Tab>
        ))}
</ButtonGroup>
```

Dit werkte alleen niet omdat je blijkbaar geen Object in een HTML mag gebruiken in React.
Toen bedacht ik dat ik de Title, Image (van het continent) en de hoeveelheid destinations misschien wel allemaal hun eigen 
useState kon geven. 
Dat deed ik op deze manier: 
```jsx
   const [activeTitle, setActiveTitle] = useState(titles[0]);
   const [activeImg, setActiveImg] = useState(images[0])
   const [activeDestination, setActiveDestination] = useState(destinations[0])
```

En vervolgens moest ik ze nog even in de return zetten.
Dat deed ik zo: 
```jsx
return (
      <div className="continentsWrapper">
        <ButtonGroup>
          {titles.map(title => (
            <Tab
              key={title}
              active={activeTitle === title}
              onClick={() => {setActiveTitle(title); setActiveImg(images[titles.indexOf(title)]);  
              setActiveDestination(destinations[titles.indexOf(title)])}}
            >
              {title}
            </Tab>
          ))}
        </ButtonGroup>
        <article>
            <div className="continentContainer">
                <img src={activeImg} alt="" />
            </div>
            <section>
                <h2>{activeTitle}</h2>
                <p>Destinations: {activeDestination}</p>
            </section>
        </article>
    
      </div>
)
```
En dit werkte gewoon! 
Op de valreep snap ik de useState hook (een beetje).