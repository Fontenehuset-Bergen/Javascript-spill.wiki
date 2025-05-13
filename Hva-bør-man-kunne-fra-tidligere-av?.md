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