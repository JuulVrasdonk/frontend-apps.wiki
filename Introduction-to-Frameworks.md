# Maandag 22 November

##Moeite met opzetten project

Als start van Frontend-apps kregen we een college waarin werd uitgelegd hoe je React makkelijk via 
je terminal kan installeren. 
Dit doe je door naar de juiste map te gaan: 

```jsx
cd documents/CMD/tech-track 
```

Als je vervolgens de juiste map hebt geselecteerd kan je: 

```jsx
npx create-react-app frontend-apps
```
gebruiken om een kant en klare aan te maken. 
***

Dit leek bij mij allemaal te werken. Maar toen ik met ```yarn start``` mijn react app wilde opstarten
kreeg ik een error. 
Er zou een oudere versie van de ```babel-loader``` zijn geïnstalleerd. 

Na heel wat zoeken op Google kon ik maar geen oplossing vinden voor mijn probleem. 
Ik besloot daarom hulp te vragen aan Robert. 
Na heel wat gedoe kwam Robert erachter dat ik ooit node-modules met daarin een ondertussen 
verouderde versie van  ```babel-loader``` had geïnstalleerd.
Dit had ik ook nog eens globaal gedaan, wat betekent dat alles in mijn computer in principe gebruik 
kan maken van die versie van node-modules. Zo ook mijn kersverse frontend-app. Na het verwijderen van
deze globale node-modules werkte mijn app eindelijk.

Na vandaag ben ik good-to-go om te starten met mijn web-app. 

