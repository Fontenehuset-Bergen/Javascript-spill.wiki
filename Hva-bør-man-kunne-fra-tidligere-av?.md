Her kommer mer informasjon om hva man trenger å vite for å kunne begynne med koding av spillene. 
Alle teknikkene bygger på at du har dette som tidligere kunnskap, og vi skal prøve å lage en god oversikt gjennom denne Wikien, om hva du burde vite før du begynner å lære noe nytt.


## HTML kunnskaper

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

`<div>` blir brukt for alt annet som må deles inn i mindre biter. Her kan du for eksempel ha en div som inneholder et h2 og et p element, og så ha ett bilde utenfor div elementet, som gjør at du enkelt kan sette de ved sidene av hverandre med å for bruke videre CSS funksjoner.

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

const brukes til å definere noe som ikke kommer til å endre seg gjennom koden. Det kan for eksempel være størrelsen på et hinder, eller koblingen til HTML.

    const times2 = document.querySelector("#times2")

    Denne kommer aldri til å endre, for vi vil at times2 alltid kommer til å koble til knappen med ID times2
    Vi får også en feilmelding med en gang vi prøver å endre denne lengre nede i koden.

let brukes til å definere noe som kommer til å endre seg. Dette kan for eksempel være hva poengsummen din er, hvor høyt du kan hoppe eller om du har tapt spillet.

    let pris = 20

        pris = pris * 2

    Dette kommer da til å gi verdien på pris til 40

    Her definerer vi først hva prisen på noe er med let, som gjør at vi kan endre prisen lengre nede i koden. I dette eksempelet, så dobles prisen lengre 
    nede i koden, ofte gjennom en funksjon. 


### datatyper

Det er forskjellige datatyper som fungerer på egne måter, og har sine egne regler

String eller ord er informasjon som lagres som det blir skrevet. Man skriver string innenfor hermetegn.

Dette kan være en melding som du kan hente fram når du taper, eller bruke det i console.log for å undersøke om en knapp fungerer.

    const drawMessage = "Its a draw!"

    Dette er en String variabel, som gjør at når vi henter fram drawMessage, så gir den oss teksten Its a draw! 

Tall er bare verdier skrevet som tall, og du kan endre denne verdien med å bruke for eksempel pluss, minus, dele og ganging. Det kan brukes til å for eksempel følge med på hvor mye penger du har, eller hvor mange liv du har igjen.

    let pris = 20

        pris = pris * 2

    Dette kommer da til å gi verdien på pris til 40

    Du kan kombinere tallet med +, -, * eller / for å gjøre de forskjellige regne metodene på tallet, som på en kalkulator.

Arrays er en kort fortalt en samling av data. Her kan du lagre mange verdier innenfor samme variabel, som kan blir lagt til, endret på eller fjernet gjennom koden.

    const choices = ["rock", "paper", "scissors"]


    Her er tekst for hver av valgene for stein, papir og saks blitt lagt til.

    Hvis man ønsker å kun hente fram første verdien, så kan man skrive choices[0], ettersom telling innenfor Javascript som regel begynner på 0.

    Man kan også legge til ting i array, med å bruke choices.push("bomb"), for å legge til bomb på slutten av arrayen.

### Feilsøking med console.log()

Den funksjonen vi kommer til å bruke mest, er console.log() for å sjekke hvor feilene ligger. Her må man vite hvordan man skal sjekke hva verdien til en variabel er, hvordan man skriver inn en melding, og hvordan vi kan sjekke om den samsvarer riktig med HTML.

    For å hente fram console på en side, så må først ha siden opp i en egen fane eller vindu, høyreklikke og velge inspect/inspiser, og velge console 
    oppe i høyre hjørne

    console.log("Velkommen til koden min!") kommer til å skrive Velkommen til koden min! i console.

    console.log(choices[2]) kommer til å skrive den tredje verdien i arrayen som heter choices.

    console.log(pris) kommer til å skrive verdien på hva prisen er.

I dette eksempelet så sjekker vi både prisen før og etter vi endrer på den for å sjekke om den stemmer

    let pris = 20
    
    console.log(pris)    gir oss 20 i console

        pris = pris * 2

    console.log(pris)    gir oss 40 i console

I dette eksempelet sjekker vi både om knappen henter riktig element fra HTML, og sjekker om noe skjer når vi trykker på knappen

    const times2 = document.querySelector("#times2")

    console.log(times2)      gir oss verdien `<button id="times2">x2</button>` som er elementet som har ID times2

    times2.addEventListener("click", () => {
        cost = cost * 2
        console.log("times2 knapp er trykket!")    
    })  
    
    gir oss verdien `times2 knapp er trykket!` i console. Hvis den ikke vises her, så er det noe som må endres i koden


### loops

### if/else

### setTimeout/setInterval




### koble sammen med HTML

### koble sammen med CSS



