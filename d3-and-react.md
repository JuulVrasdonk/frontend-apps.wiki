# Woensdag 24 November

## Goede structuur. 
Vandaag ben ik begonnen met het nabouwen van het ontwerp dat ik 
gister heb gemaakt. 

Ik wilde er eerst voor zorgen dat ik een goede mappenstructuur had zodat 
gestructureerd te werk kon gaan.
Ik besloot in mijn ```src``` map een ```component``` map aan te maken. 
Hierin kan ik al mijn components kwijt. Verassing.
Voor iedere component maak ik een map waarin mijn .js file en mijn .sass file komt. 
Ik maak dus voor iedere component een sass file aan. 


*** 
## Beginnen met de header.

Nu ik een goede mappen structuur heb opgebouwd kon ik eindelijk beginnen aan het 
coderen van mijn frontend-app. 

De header was vrijwel allemaal normale html en css. Alleen dan in JSX en Sass. 
Maar toch wilde ik React haar functionaliteit wel een beetje gebruiken. 
Ik besloot om een Nav component in te laden in mijn Header component. 
Mijn Header ziet er nu zo uit: 
```jsx
function Header() {
  return (
      <header className="App-header" id="header">
        <Nav />
        <div>
          <section>
            <h1>Destinations of <span>Schiphol</span> Airport</h1>  
          </section>
          <article>
            <ul>
              <li><p>Flight data of</p><strong>WED 17</strong><p>November</p></li>
              <li><p>Total of</p><strong>990</strong><p>Flight destinations</p></li>
              <li>Hello! &#128075; Welcome to my schoolproject in which I build a datavisualisation using React, D3 and Mapbox. 
                  In a period of 6 weeks, I cleaned the data of the Schiphol flights API, 
                  converted it to coordinates and rendered it to a Mapbox map. 
              </li>
            </ul>
          </article>
        </div>
      </header>
  );
}
```
Nog niet heel spannend maar toch een beetje React gebruikt. 
De rest van de dag ben ik bezig geweest met het stylen van deze code in Sass. 
Morgen ga ik beginnen aan mijn kaart.