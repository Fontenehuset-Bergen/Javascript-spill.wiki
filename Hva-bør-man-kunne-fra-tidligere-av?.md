Her kommer mer informasjon om hva man trenger å vite for å kunne begynne med koding av spillene. 
Alle teknikkene bygger på at du har dette som tidligere kunnskap, og vi skal prøve å lage en god oversikt gjennom denne Wikien, om hva du burde vite før du begynner å lære noe nytt.


# HTML kunnskaper

## Grunnleggende

### Hva som må være med

Vi går ut ifra at du starter med en template som inneholder det grunnleggende, som vist rett under. 

Det eneste du trenger å vite her, er hvordan du linker opp til css og javascript filene dine. 

    <!DOCTYPE html>
    <html lang="nb">
      <head>
        <title>Tittel på siden</title>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width" />
        <link rel="stylesheet" href="styles.css" />
        <script type="module" src="script.js"></script>
      </head>
    </html>

### Oppdeling av siden

Deretter må man ha en forståelse for hvordan man deler inn siden i forskjellige deler for å gi nettsiden struktur.

`<body>` er hele området til den synlige nettsiden, og ligger rett etter `</head>` og slutter rett før `</html>`

`<header>` er som oftest kun navigasjonsbar (`<nav>`) og annet du vil ha øverst på siden. Det kan også inkludere tittel på siden, logo eller knapper

`<main>` er det som er etter navigasjonsbaren, og inneholder resten av det som skal være på siden

`<section>` blir gjerne brukt for å dele opp de større delene på siden, som for eksempel mellom en del som viser produkter, og en del som du kan sende inn en bestilling

`<div>` blir brukt for alt annet som må deles inn i egne biter. Her kan du for eksempel ha en div som inneholder et h2 og et p element, og så ha ett bilde utenfor div elementet, som gjør at du enkelt kan sette de ved sidene av hverandre med å for bruke videre CSS funksjoner.

Sånt ser et vanlig oppsett ut:

    <body>
      <header>
      </header>
      <main>
        <section>
          <div>

          </div>
        </section>
      </main>
      <footer>
      </footer>
    </body>

Og man må kunne legge til klasser og id på elementer

     <div class="example">
     </div>

     <div id="example">
     </div>


## CSS Kunnskaper

### Selectors

Selectors er det man bruker for å velge hva man skal endre style/utseende på. Man kan velge for eksempel velge alle h2 elementer og endrer farge til oransje:

    h2 {
      color: orange;
    }

Eller man kan velge alle med klassenavnet eksempelKlasseNavn, og endre fargen til grønn:

     .eksempelKlasseNavn {
      color: green;
    }


Eller velge det ene elementer med ID eksempelIdNavn og endre farge til blå

    #eksempelIdNavn {
      color: blue;
    }


Det kan også være lurt å ha en forståelse for å velge elementer innenfor elementer. Her velger denne kun alle h2 elementer som er under klassen . eksempelKlasseNavn

    .eksempelKlasseNavn h2 {
      color: yellow;
    }

### Vanlig styling

Det er flere hundre forskjellige styling man kan gjøre, men her er eksempler på hva vi kommer til å bruke mest:

color

background-color

display 

  flex
  * justify-content
  * align-items
  * flex-direction
  * flex-wrap

padding

margin

width

height

border

animation

## Javascript kunnskaper

Dette dekker bare det vi har vært innom på det første Kodeloftet kurset.

### Definere variabler - let og const

Grunnleggende for Javascript, er å bruke og vite forskjellen på let og const, og vite hvilken typer dataformer vi har.

const brukes til å definere noe som ikke kommer til å endre seg gjennom koden. Det kan for eksempel være størrelsen på et hinder, eller farten på figuren du skal spille

let brukes til å definere noe som kommer til å endre seg. Dette kan for eksempel være hva poengsummen din er, hvor høyt du kan hoppe eller om du har tapt spillet.

### datatyper

Det er forskjellige datatyper som fungerer på egne måter, og har sine egne regler

String eller ord er informasjon som lagres som det blir skrevet. Man skriver string innenfor hermetegn.

 Dette kan være en melding som du kan hente fram når du taper, eller bruke det i console.log for å undersøke om en knapp fungerer.

Tall er bare verdier skrevet som tall, og du kan endre denne verdien med å bruke for eksempel pluss, minus, dele og ganging. Det kan brukes til å for eksempel følge med på hvor mye penger du har, eller hvor mange liv du har igjen.

Arrays

### arrays

### loops

### if/else

### setTimeout/setInterval




### koble sammen med HTML

### koble sammen med CSS



