# js-dom

Esercizio da fare da soli sugli argomenti di sabato 28/11: la **manipolazione del DOM**. Selezionare gli elementi, cambiarne testo, classi e attributi, ascoltare i click, generare liste da un array e leggere i form. Servono anche i cicli, i metodi degli array (`forEach`, `filter`, `find`) e la lettura degli oggetti con il punto.

## Cosa devi fare

Nove tracce, ordinate dalla più facile alla più difficile, più due bonus. Ognuna è una piccola pagina vera: la libreria, il blog di cucina, la pizzeria, la palestra, il fruttivendolo…

Ogni traccia ha la sua pagina HTML, già scritta e già collegata al CSS e al suo file JavaScript. **Scrivi solo nel file `.js`** della traccia: HTML e CSS non si toccano (tranne quando una prova di "Come verifichi" te lo chiede, e poi rimetti com'era). Fai le tracce in ordine: non devi finirle tutte in una sera.

## Prima di cominciare

- **Suggerimenti AI di Antigravity spenti**, come a lezione: l'autocompletamento ti scriverebbe la riga intera.
- Apri la pagina della traccia con **Live Server** oppure con **doppio clic** sul file `.html`. Se si apre un browser diverso da Chrome: tasto destro sul file, **Apri con** e scegli Google Chrome.
- **Strumenti per sviluppatori sempre aperti**: F12 (su Mac Cmd+Opt+J). La scheda **Console** per gli errori, la scheda **Elements** per controllare classi e attributi.
- Dopo ogni modifica salva il file e premi **F5** nella pagina (con Live Server si aggiorna da sola).
- Se in console leggi `Cannot set properties of null`, la selezione non ha trovato l'elemento: controlla l'id nell'HTML.

## Cosa trovi qui

```
├── 01-benvenuto.html … 09-carrello.html     ← una pagina per traccia
├── bonus-1-caratteri.html, bonus-2-password.html
├── css/style.css                            ← già pronto: le classi da usare sono in fondo
├── img/                                     ← le immagini della traccia 04
├── js/
│   ├── 01-benvenuto.js                      ← qui scrivi il codice della traccia 1
│   ├── …
│   └── bonus-2-password.js
├── README.md                                ← questo file
├── AGENTS.md                                ← le istruzioni per il tutor AI
└── TUTOR.md                                 ← le note del docente sull'esercizio, per il tutor AI
```

## Come lavori su ogni traccia

Ogni file `.js` contiene già i dati della traccia (se ci sono) e lo scheletro dei commenti. Dentro:

1. **Guarda la pagina**: apri l'HTML della traccia e trova gli `id` degli elementi che ti servono.
2. **Scrivi gli STEPS**: i passi in italiano, uno per riga, prima del codice. Il primo è sempre la preparazione: quali elementi selezioni?
3. **Scrivi il codice.** Ogni elemento selezionato va in una costante con un nome parlante in italiano (`titoloNegozio`, `pulsanteLuce`, `listaBrani`).
4. **Apri la pagina** e fai **tutte** le prove di "Come verifichi": clicca, scrivi nei campi, guarda la pagina e la scheda Elements.
5. **Fai un commit** quando la traccia funziona. Una traccia, un commit.

Il **Suggerimento** è chiuso: aprilo solo se resti bloccato.

## Come consegnare

1. Fai il **fork** di questa repo: bottone **Fork** in alto a destra, lascia il nome `js-dom`. Il fork è la tua consegna: così il docente la vede.
2. Clona il **tuo** fork sul computer (`git clone` con l'indirizzo del tuo fork, non di questa repo) e apri la cartella in Antigravity.
3. Dopo ogni traccia: `git add`, `git commit` con un messaggio che dice quale traccia hai fatto, `git push` sul tuo fork.
4. Nessuna scadenza. Quando hai finito, incolla il link del tuo fork nel canale del corso.

---

## Le tracce

### 01 · Il benvenuto della libreria

*La libreria apre il suo sito: il nome e l'orario li scrive JavaScript.*

Pagina `01-benvenuto.html`, codice in `js/01-benvenuto.js`.

- **Obiettivo**: il titolo della pagina diventa il nome della libreria, preso da `nomeNegozio`. Nel paragrafo vuoto compare `Oggi apriamo alle 9:30`, con l'orario preso da `orarioApertura` e scritto **in grassetto**.
- **Come verifichi**:
  - nella pagina il titolo è `Libreria Pagine Sparse`;
  - nella pagina leggi `Oggi apriamo alle 9:30`, con `9:30` in grassetto e **senza** tag scritti;
  - nella scheda Elements il paragrafo contiene `<strong>9:30</strong>`;
  - cambia `orarioApertura` in `'10:00'` e ricarica: cambia anche la pagina. Poi rimettilo com'era.

<details>
<summary>Suggerimento</summary>

Prima selezioni i due elementi per id e li salvi in due costanti. Per il titolo basta il testo; per il grassetto serve una proprietà che scrive HTML, con un template literal. Dispensa [Selezionare e modificare il DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom-selector#contenuto), capitolo "Il contenuto".

</details>

### 02 · I libri in saldo

*Il cartellino rosso non basta: i libri in saldo vanno evidenziati.*

Pagina `02-saldi.html`, codice in `js/02-saldi.js`.

- **Obiettivo**: tutti i libri con la classe `in-saldo` prendono **anche** la classe `evidenziato`, che li colora di giallo. Sotto la lista, il paragrafo dice quanti sono: `Libri in saldo: 3`. Non contarli tu: il numero lo deve trovare JavaScript.
- **Come verifichi**:
  - nella pagina sono gialli *Il barone rampante*, *La storia* e *Se una notte d'inverno un viaggiatore*;
  - nella scheda Elements ognuno dei tre ha `class="libro in-saldo evidenziato"`: le classi di prima ci sono ancora;
  - sotto la lista leggi `Libri in saldo: 3`;
  - aggiungi `in-saldo` a un altro libro in `index.html` (solo per prova) e ricarica: diventa giallo e il conteggio dice 4. Poi togli la classe.

<details>
<summary>Suggerimento</summary>

Ti servono tutti gli elementi con una classe, non solo il primo: c'è un metodo che li prende tutti, e la lista che restituisce ha `length` e `forEach`. Per aggiungere una classe senza togliere le altre, `classList`. Dispensa [Selezionare e modificare il DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom-selector#selezionare), capitoli 2 e 4.

</details>

### 03 · Il tema scuro

*Di sera lo schermo bianco acceca: serve un interruttore.*

Pagina `03-tema-scuro.html`, codice in `js/03-tema-scuro.js`.

- **Obiettivo**: al click sul pulsante la pagina passa al tema scuro: il `body` prende la classe `tema-scuro` e il pulsante diventa `Tema chiaro`. Al click successivo torna tutto com'era, e così via.
- **Come verifichi**:
  - al caricamento la pagina è chiara e il pulsante dice `Tema scuro`;
  - primo click: pagina scura, pulsante `Tema chiaro`, e in Elements `<body class="tema-scuro">`;
  - secondo click: pagina chiara, pulsante `Tema scuro`;
  - terzo click: di nuovo scura. Nessun errore in console.

<details>
<summary>Suggerimento</summary>

Il `body` non ha un id, ma lo trovi già pronto in `document.body` (oppure con `querySelector('body')`). Una classe che a ogni click c'è e poi non c'è: `toggle`. Per il testo del pulsante chiedi con un `if` se la classe adesso c'è. È il cartello APERTO / CHIUSO della lezione. Dispensa [Selezionare e modificare il DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom-selector#eventi), capitolo "Gli eventi".

</details>

### 04 · La lampadina

*L'interruttore della lampadina di casa, in versione pagina web.*

Pagina `04-lampadina.html`, codice in `js/04-lampadina.js`.

- **Obiettivo**: al click su `Accendi` l'immagine diventa quella della lampadina accesa (`img/lampadina-accesa.svg`), il testo alternativo diventa `Lampadina accesa` e il pulsante `Spegni`. Al click successivo torna spenta, con `Lampadina spenta` e `Accendi`.
- **Come verifichi**:
  - primo click: lampadina gialla, pulsante `Spegni`; in Elements `src="img/lampadina-accesa.svg"` e `alt="Lampadina accesa"`;
  - secondo click: lampadina grigia, pulsante `Accendi`, `alt="Lampadina spenta"`;
  - terzo click: di nuovo accesa.

<details>
<summary>Suggerimento</summary>

`src` e `alt` si scrivono con il punto, come `innerText`. Per sapere se adesso la luce è accesa ti serve una variabile che **ricorda** lo stato tra un click e l'altro: dichiarala fuori dalla funzione, come il contatore dei caffè, e a ogni click cambiala. Dispensa [Selezionare e modificare il DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom-selector#attributi), capitoli 5 e 7.

</details>

### 05 · Il contatore dei "Mi piace"

*Una foto del concorso: ognuno può mettere fino a 10 "Mi piace" (è una prova, siamo generosi).*

Pagina `05-mi-piace.html`, codice in `js/05-mi-piace.js`.

- **Obiettivo**: tre passi.
  1. A ogni click su `Mi piace` il numero sale di 1.
  2. Quando arriva a `massimoLike` (10) il pulsante si disattiva e sotto compare `Hai raggiunto il massimo`.
  3. `Azzera` riporta il numero a 0, riattiva il pulsante e cancella il messaggio.
- **Come verifichi**:
  - tre click → `3`;
  - dieci click → `10`, pulsante grigio, messaggio `Hai raggiunto il massimo`; altri click non cambiano niente;
  - `Azzera` → `0`, pulsante di nuovo giallo, messaggio sparito;
  - un click dopo l'azzeramento → `1`, non `11`.

<details>
<summary>Suggerimento</summary>

Il conteggio sta in una variabile dichiarata **fuori** dalle funzioni: se fosse dentro ripartirebbe da 0 a ogni click. I due pulsanti hanno un ascoltatore ciascuno, che lavorano sulla stessa variabile. `disabled` è un attributo: si scrive con il punto, `true` o `false`. Dispensa [Selezionare e modificare il DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom-selector#eventi), il contatore.

</details>

### 06 · La playlist

*La playlist della festa sta in un array: la pagina la deve mostrare.*

Pagina `06-playlist.html`, codice in `js/06-playlist.js`.

- **Obiettivo**: la lista numerata della pagina mostra tutti i brani di `braniPlaylist`, uno per `<li>`, nell'ordine dell'array. Sopra, il paragrafo dice quanti sono: `5 brani`. La pagina va toccata **una volta sola** per la lista.
- **Come verifichi**:
  - nella pagina: 1. Azzurro, 2. Volare, 3. Felicità, 4. Sarà perché ti amo, 5. Vamos a la playa;
  - sopra la lista: `5 brani`;
  - nessuna scritta `undefined` prima del primo brano;
  - aggiungi un sesto brano all'array e ricarica: compare in fondo e il paragrafo dice `6 brani`.

<details>
<summary>Suggerimento</summary>

Un ciclo (`for` o `forEach`) che a ogni giro aggiunge un `<li>` a una stringa, e dopo il ciclo un solo `innerHTML`. La stringa deve partire vuota, non senza valore. Dispensa [Liste e form nel DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom#appoggio), capitolo "La variabile d'appoggio".

</details>

### 07 · Il menu della pizzeria

*Il menu cambia spesso: meglio tenerlo in un array e farlo scrivere a JavaScript.*

Pagina `07-pizzeria.html`, codice in `js/07-pizzeria.js`.

- **Obiettivo**: due passi.
  1. All'apertura della pagina la lista mostra tutte le pizze di `menuPizzeria`, ognuna con il nome e il prezzo con due decimali dentro uno `<span class="prezzo">`: `Margherita 6.00 €`.
  2. Al click su `Solo sotto i 7 €` nella lista restano solo le pizze che costano meno di 7 €.
- **Come verifichi**:
  - all'avvio cinque pizze, da `Margherita 6.00 €` a `Napoli 6.50 €`, con i prezzi allineati a destra;
  - dopo il click tre pizze: `Margherita 6.00 €`, `Marinara 5.00 €`, `Napoli 6.50 €`;
  - la Diavola costa 7.50 €: non c'è. Una pizza da 7.00 € esatti ci sarebbe? Rileggi la traccia.

<details>
<summary>Suggerimento</summary>

Ogni pizza è un oggetto: nome e prezzo si leggono con il punto, come gli studenti di giovedì. Il primo passo è la traccia 06 con il prezzo in più. Per il secondo ti serve un metodo che tiene solo alcuni elementi, e poi la stessa lista di prima su quell'array. Dispensa [Liste e form nel DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom#create), capitolo 3.

</details>

### 08 · La newsletter

*Iscriversi alla newsletter della palestra, senza che la pagina si ricarichi.*

Pagina `08-newsletter.html`, codice in `js/08-newsletter.js`.

- **Obiettivo**: all'invio del form la pagina **non** si ricarica. Se il nome o la email sono vuoti (anche solo spazi), sotto il form compare `Scrivi il nome e la email` in rosso, con la classe `errore`. Altrimenti compare in verde, con la classe `successo`, `Grazie Luca, ti scriveremo a luca@esempio.it`, e i due campi si svuotano.
- **Come verifichi**:
  - premi `Iscriviti` con il nome vuoto → messaggio rosso, la pagina non si ricarica e l'indirizzo non cambia;
  - nome di soli spazi → stesso messaggio rosso;
  - nome ` Luca ` (con gli spazi) e email `luca@esempio.it` → `Grazie Luca, ti scriveremo a luca@esempio.it` in verde, senza spazi intorno a Luca, e i campi vuoti;
  - prova anche a premere Invio dentro un campo: deve succedere la stessa cosa del pulsante.

<details>
<summary>Suggerimento</summary>

Si ascolta l'invio del **form**, non il click del pulsante, e per prima cosa si blocca il comportamento normale. I valori si leggono dentro la funzione, quando l'utente ha scritto. Per il colore cambia la classe del paragrafo: qui `className` va bene, perché il paragrafo ha una classe sola. Dispensa [Liste e form nel DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom#submit), capitoli 5, 6 e 7.

</details>

### 09 · Il carrello della frutta

*Il fruttivendolo prende gli ordini online: prodotto, chili e totale che cresce.*

Pagina `09-carrello.html`, codice in `js/09-carrello.js`.

- **Obiettivo**: tre passi.
  1. All'avvio la `select` vuota si riempie con le opzioni prese da `listinoFrutta`: il `value` è il nome del frutto, il testo è `Mele (2.20 €/kg)`.
  2. All'invio del form, senza ricaricare la pagina, in fondo al carrello compare una riga come `Mele, 2 kg: 4.40 €` e il totale sotto si aggiorna.
  3. Se i chili sono vuoti o meno di 1, non si aggiunge niente e compare `Scrivi quanti chili, da 1 in su`. Al prossimo ordine giusto il messaggio sparisce.
- **Come verifichi**:
  - la select ha quattro opzioni: `Mele (2.20 €/kg)`, `Arance (1.80 €/kg)`, `Cachi (3.00 €/kg)`, `Melograni (4.50 €/kg)`;
  - Mele, 2 kg → riga `Mele, 2 kg: 4.40 €`, totale `4.40 €`;
  - poi Melograni, 3 kg → riga `Melograni, 3 kg: 13.50 €`, totale `17.90 €`;
  - poi chili vuoti → messaggio di errore, carrello e totale come prima;
  - poi Arance, 5 kg → riga `Arance, 5 kg: 9.00 €`, totale `26.90 €`, messaggio sparito.

<details>
<summary>Suggerimento</summary>

Il primo passo è un ciclo che scrive le `option`, come le option del bar a lezione. Dentro l'ascoltatore: il `value` della select è il nome del frutto, e il prezzo lo trovi nel listino con il metodo che restituisce **il primo** elemento che corrisponde. Il totale deve ricordare gli ordini di prima: dove va dichiarato? Dispensa [Liste e form nel DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom#controllo), capitolo 7.

</details>

---

## Bonus (facoltativi)

Solo se hai finito le tracce. Stesse regole: STEPS, prove, un commit per bonus.

### Bonus 1 · I caratteri rimanenti

*Un commento sotto la ricetta: massimo 140 caratteri, e il conto si vede mentre scrivi.*

Pagina `bonus-1-caratteri.html`, codice in `js/bonus-1-caratteri.js`.

- **Obiettivo**: mentre scrivi nella `textarea`, a ogni lettera il numero sotto mostra quanti caratteri restano su 140. Se vai oltre, il numero diventa negativo e prende la classe `esaurito` (rosso); se torni sotto, la classe sparisce.
- **Come verifichi**:
  - scrivi `Buonissima!` → `129`;
  - 140 caratteri → `0`, ancora nero;
  - 145 caratteri → `-5`, rosso; in Elements `class="esaurito"`;
  - cancella fino a 100 caratteri → `40`, di nuovo nero.

<details>
<summary>Suggerimento</summary>

Qui non c'è un pulsante: ti serve l'evento che parte a ogni lettera scritta. Anche le stringhe hanno `length`. È una piccola **ricerca guidata**: l'evento l'abbiamo visto solo alla fine della lezione, nella dispensa [Liste e form nel DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom#controllo), "L'evento input".

</details>

### Bonus 2 · Mostra la password

*Chi scrive la password sul telefono vuole controllarla prima di inviare.*

Pagina `bonus-2-password.html`, codice in `js/bonus-2-password.js`.

- **Obiettivo**: al click su `Mostra` la password si legge in chiaro e il pulsante diventa `Nascondi`. Al click successivo torna nascosta, con `Mostra`. Quello che c'è scritto nel campo non deve cambiare.
- **Come verifichi**:
  - all'avvio vedi solo pallini;
  - primo click: leggi `pizza2026`, pulsante `Nascondi`, in Elements `type="text"`;
  - secondo click: di nuovo pallini, pulsante `Mostra`, `type="password"`.

<details>
<summary>Suggerimento</summary>

La differenza tra un campo con i pallini e un campo normale è un attributo dell'HTML, e gli attributi si leggono e si scrivono con il punto, come `src`. Dispensa [Selezionare e modificare il DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom-selector#attributi), capitolo 5.

</details>

---

## Per ripassare

- Dispensa [Selezionare e modificare il DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom-selector): selezione, contenuto, classi, attributi, eventi.
- Dispensa [Liste e form nel DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom): liste dai cicli, form, `.value`, `submit`.
- MDN: [querySelector](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector), [classList](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList), [addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener), [preventDefault](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault).
- Quando qualcosa non va: un `console.log` dell'elemento selezionato (è `null`?) e uno dentro la funzione dell'ascoltatore (parte davvero?).

Se usi l'AI, il file `AGENTS.md` la fa lavorare da tutor: ti fa domande e ti indica dove guardare, senza darti la soluzione.
