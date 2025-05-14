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

    Her definerer vi først hva prisen på noe er med let, som gjør at vi kan endre prisen lengre nede i koden. 
    I dette eksempelet, så dobles prisen lengre nede i koden, ofte gjennom en funksjon. 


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

En annen viktig del av array er bruk av .length, som gir deg den totale lengden på arrayet. console.log(choices.length) skriver 3 i console, som ofte blir brukt sammen med loops.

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



### funksjoner

For å få ting til å skje på nettsiden, så må vi skrive en del funksjoner. Som regel skriver vi bare funksjonen rett på siden, og henter den fram på et seinere punkt i koden.

    function selectRock() {
        console.log("Du har valgt stein!")
    }

    selectRock()

    Her skriver vi først funksjonen for at når funksjonen selectRock() blir "aktivert", så skriver den `Du har valgt stein!` i console.
    Her blir funksjonen selectRock() "aktivert" lengre nede i koden. 
    I realiteten hadde selectRock() vært koblet til en knapp som brukeren kunne trykket på, som da gjør at funksjonen blir "aktivert"

Det som kommer rett etter function, altså i dette tilfelle selectRock() er navnet på selve funksjonen som du kan velge selv. Man må derimot alltid ha () på slutten av navnet.


### loops

Loops er noe som skjer gjentatte ganger, helt til et mål er nådd. Det kan for eksempel være at du vil gå igjennom hver verdi i en array, og legge til 5 på totalen.

En "for loop" er det som blir brukt mest, hvor man kan endre spesifikke verdier gjennom hver loop, ofte brukt sammen med array.



    let array = [2, 5, 7, 10]

    for (let i = 0; array.length > i; i++) {
        array[i] = array[i] + 5
    }

    console.log(array)    skriver arrayet som da har fått verdien [7, 10, 12, 15]
    console.log(array.length)   skriver 4 i console, ettersom det er 4 verdier i array.

    for loopen er delt inn i 3 deler. 
    * Første del bestemmer at vi begynner tellingen på 0. ("i" blir oftes referert til som index)
    * Andre del bestemmer hvor vi skal stoppe tellingen.
    * Tredje del bestemmer hvor mye i verdien skal endre seg etter hver loop.
    I dette tilfelle så begynner den tellingen på 0, og kjører helt til array.length er større enn i, som i dette tilfelle er 4. i++ betyr at den øker i 
    verdien med 1 for hver gang den looper igjennom.
    
    Gjennom hver loop så endrer den "i" til å være verdien som "i" er på den loopen.
    * Første loop: array[0] = array[0] + 5
    * Andre loop: array[1] = array[1] + 5
    * Tredje loop: array[2] = array[2] + 5
    * Fjerde loop: array[3] = array[3] + 5
    Og så stopper den fordi lengden på arrayet (4), ikke lengre er større enn i (som da har verdien 4)


### if/else

If/else er noe som ligger som regel i en funksjon, og blir brukt for å sjekke om noe har skjedd. Hvis den tingen har skjedd, så gjør den noe ekstra i koden.



### setTimeout/setInterval




### koble sammen med HTML

### koble sammen med CSS



