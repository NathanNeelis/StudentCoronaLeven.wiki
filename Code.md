## Frameworks
Ik heb gekozen om het framework ReactJS te gebruiken.  
De website bevat veel dezelfde componenten met net even iets andere content.  
Hier is React uitermate geschikt voor. Ook is er een grote kans dat ik met data ga werken.  
Het fetchen van data werkt heel goed in React, ook omdat als er iets geupdate wordt,  
React dat onderdeel van de code weer opnieuw laad in de live website.  
  
Ons concept bevat onze berichten die iets te maken hebben met het Corona onderwerp.  
Hieronder een voorbeeld van het gebruik van componenten met de berichten.

```Javascript
<div className="messageContainer">
  <Message src={AvatarArthur} name={Arthur} message={messageOne} side='messageRight' />
  <Message src={AvatarDenise} name={Denise} message={messageTwo} side='messageLeft' />
  <Message src={AvatarArthur} name={Arthur} message={messageThree} side='messageRight' />
  <Message src={AvatarDenise} name={Denise} message={messageFour} side='messageLeft' />
  <Message src={AvatarNathan} name={Nathan} message={messageFive} side='messageRight' />
  <Message src={AvatarArthur} name={Arthur} message={messageSix} side='messageLeft' />
  <Message src={AvatarNathan} name={Nathan} message={messageSeven} side='messageRight' />
  <Message src={AvatarArthur} name={Arthur} message={messageEight} side='messageLeft' />
  <MessageImage src={AvatarNathan} name={Nathan} message={messageNine} side='messageRight' image={MTB} alt="Mountainbike image" />
  <Message src={AvatarArthur} name={Arthur} message={messageTen} side='messageLeft' />
  <Message src={AvatarArthur} name={Arthur} message={messageEleven} side='messageRight' />
  <Message src={AvatarJustin} name={Justin} message={messageTwelve} side='messageLeft' />
  <Message src={AvatarJustin} name={Justin} message={messageThirteen} side='messageRight' />
  <Message src={AvatarNathan} name={Nathan} message={messageFourteen} side='messageLeft' />
</div>
```

## Libraries
Het plan was om de D3 library te gaan gebruiken om de datavisuals te maken waar dat kon.  
Maar uiteindelijk was het wel erg kort dag om alle visuals nog in de website te coderen dat dit niet helemaal mogelijk meer was.  
Toen bedacht ik dat ik in iedergeval een staafdiagram om wou gaan zetten in D3 met een update pattern.
Dit is me wel gelukt, hij staat op Vizub [link naar D3 visual](https://vizhub.com/NathanNeelis/bc153b9d08444164aa256e97a8a630a8?edit=files&file=index.html) maar omdat ik ons Menu op een 'alternatieve' manier gecodeerd heb krijg ik deze niet goed op de website.  
In het menu gebruik ik mouseEnter en MouseLeave om aan te geven waar je bent op de website. Hierdoor elke keer als je je muis beweegt voegt hij nieuwe D3 visuals toe. Dus de update functie werkt dan niet meer, en staan er zo 20 SVG objecten over elkaar heen.  
Dit is nog wel een punt wat ik later wil gaan oplossen, maar waarschijnlijk moet ik de consessie maken om het menu anders te maken.  
![vizhub](https://user-images.githubusercontent.com/55492381/105155102-80954980-5b0a-11eb-967b-b121da4d1fe5.gif)


## Code challenges
Het concept was om pagina's te hebben die altjd volledig in beeld waren. Hiervoor gebruik ik de CSS code:
```css
.scroll-container {
  height: 100vh;
  overflow-y: scroll;
  overflow-x:hidden;
  scroll-snap-type: y mandatory;
  scroll-behavior: smooth;
}

.introduction {
  scroll-snap-align: center;
}
```
Elk scherm snapt en we hebben een soort van kaarten structuur gekregen.  
Het design was ook dat we een menu hebben die aangeeft waar je bent. Dus als je bijvoorbeeld in de sport sectie zit, zou deze een andere kleur hebben dan de overige menu items. En hier begon het probleem.
Ik heb dagen lang gezocht naar een oplossing, maar op de een of andere manier wou alles scroll gerelateerd niet werken. Later kwam ik erachter dat dit kwam omdat ik de scroll-snap-type gebruikte. Vervelend! 
Ik ben ook opzoek geweest naar NPM packages die mij konden helpen om iets te coderen als iets in viewport was. Er zijn meerdere beschikbaar, maar ik kreeg er helaas maar één werkend, en die gebruikte de useRef hook van React. Maar dit werkte alleen op 1 sectie, en krijg ik niet werkend op verschillende secties.  

Uiteraard wou ik niet opgeven, en kwam ik na veel hoofdpijn op de oplossing om de `onMouseEnter` en `onMouseLeave` functies te gebruiken.
Hiermee heb ik het uiteindelijk werkend gekregen, niet wetende dat dit me later weer tot last zou zijn in het gebruik van D3 visuals.

```Javascript
const [intro, setIntro] = useState(false)
...

      function enterIntroduction(){
          setIntro(true)
      }

      function leaveIntroduction(){
        setIntro(false)
      }
      ...

       <Navigation 
          introduction={intro} 
          ...
       />

        <div onMouseEnter={enterIntroduction} onMouseLeave={leaveIntroduction}>
            <Intro />
        </div>
```

```Javascript
   <a href="#Start">
      <li className={props.introduction ? 'active' : 'notactive'}> <span>Introduction</span></li>
   </a>
```

In de gif hieronder zie je het menu aan de linker kant. We zitten nu in het introductie scherm, dit balkje is dan ook wit.  
![menu](https://user-images.githubusercontent.com/55492381/105156999-d23ed380-5b0c-11eb-9e46-ef1bb0c41ed4.gif)
