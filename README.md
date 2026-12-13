# Organigramma della Scuola di Specializzazione in Fisica Medica – Università di Cagliari

Mappa interattiva delle strutture, delle unità e delle persone coinvolte nella formazione degli specializzandi.

Sito: https://avargiu77.github.io/ssfm-organigramma/

Il repository contiene tre file:

| File | Contenuto | Si modifica? |
|---|---|---|
| `dati.json` | tutti i dati: persone, strutture, unità, insegnamenti | **sì, è l'unico file da modificare** |
| `index.html` | grafica e funzionamento della pagina | no |
| `README.md` | queste istruzioni | solo se servono istruzioni nuove |

Dopo ogni modifica salvata, il sito si aggiorna da solo in 1–2 minuti. Se non vedi la modifica, ricarica la pagina.

---

## Due modi per modificare i dati

### A. Dalla pagina, senza toccare il codice (consigliato)

1. Apri il sito e premi **Modifica**.
2. Fai le modifiche con i pulsanti: "+ Struttura", "Modifica struttura", "+ Unità", "Modifica elenco" e così via.
3. Premi **Dati (JSON)** e poi **Copia**.
4. Su GitHub apri `dati.json` e premi l'icona della **matita** (Edit).
5. Seleziona tutto il contenuto (Ctrl+A, oppure Cmd+A su Mac), incolla quello copiato e premi **Commit changes**.

Finché non fai il passo 5, le modifiche restano solo nel tuo browser e gli altri non le vedono.

### B. Direttamente su GitHub

Apri `dati.json`, premi la **matita**, modifica il testo e premi **Commit changes**.
Prima di farlo leggi le regole di scrittura qui sotto: un solo errore di punteggiatura impedisce alla pagina di caricare i dati. In quel caso la pagina mostra un messaggio che indica la riga dell'errore.

---

## Regole di scrittura in `dati.json`

- I testi vanno sempre tra **virgolette dritte** `"…"`. Le virgolette tipografiche `“ ”`, che compaiono copiando da Word, non funzionano.
- Dentro un testo non si possono usare virgolette dritte `"`. Gli apostrofi `'` invece vanno bene.
- Tra due elementi di un elenco ci vuole una **virgola**, ma non dopo l'ultimo.
- **Non sono ammessi commenti** (`//`, `/* */`, `<!-- -->`). Per una nota che non deve comparire sul sito usa il campo `"nota_interna"` (vedi sotto).
- Un testo vuoto si scrive `""`, un elenco vuoto `[]`.

Esempio corretto:

```json
"desc": "Comprende anche l'Ospedale Oncologico A. Businco.",
```

---

## Com'è fatto il file

Il file contiene tre parti: `aggiornato` (la data mostrata in fondo alla pagina, da cambiare a ogni aggiornamento), `school` (la scheda della Scuola) e `structures` (le strutture sulla mappa).

### `school`: la scheda della Scuola (cerchio centrale)

- `name`, `dept`, `sede`, `url`: nome, dipartimento, sede e link alla pagina della Scuola.
- `groups`: le sezioni della scheda (Direzione, Comitato Didattico, Consiglio…). Ognuna ha:
  - `title`: il titolo della sezione;
  - `note`: una frase sotto il titolo (facoltativa);
  - `items`: l'elenco delle persone, una per voce, nella forma `"Nome Cognome — ruolo"`. Il ruolo è facoltativo, e il trattino lungo `—` separa il nome dal ruolo. Con un punto e virgola `;` si va a capo, per esempio con più insegnamenti.
- `courses`: il piano degli insegnamenti frontali. Ogni riga è
  `["anno", "insegnamento", "CFU", "docente", "appartenenza"]`.
  Con più docenti si separano nomi e appartenenze con ` / ` nello stesso ordine, per esempio
  `"Sara Piras / Piergiorgio Marini", "ARNAS Brotzu / AOU Sassari"`.

### `structures`: le strutture sulla mappa

| Campo | Significato |
|---|---|
| `id` | codice unico, senza spazi, per esempio `"brotzu"`. Non va cambiato. |
| `name` | nome completo, mostrato nella scheda |
| `short` | nome breve mostrato sulla mappa |
| `abbr` | sigla nel cerchio, al massimo 4 lettere |
| `cat` | categoria: `"rete"` (rete formativa), `"conv"` (convenzioni per tirocini), `"did"` (didattica frontale), `"adm"` (supporto amministrativo) |
| `city` | città |
| `url` | sito web (facoltativo) |
| `ref` | referente; `;` per andare a capo |
| `desc` | descrizione breve (può essere `""`) |
| `nota_interna` | nota che **non** compare sul sito (facoltativa) |
| `verify` | `true` mostra un pallino arancio "da verificare" (facoltativo) |
| `units` | elenco delle unità o delle persone della struttura |

Ogni elemento di `units` ha:

| Campo | Significato |
|---|---|
| `name` | nome dell'unità (per esempio `"Radioterapia"`) o della persona |
| `short` | nome breve sulla mappa (facoltativo) |
| `people` | elenco delle persone, per esempio `["Giuseppina Fadda", "Giovanna Massazza"]` |
| `acts` | attività, una per riga: `["anno", "attività", "CFU"]` |
| `info` | righe di testo libero: ruolo, email, telefono (facoltativo) |
| `verify` | `true` per il pallino "da verificare" (facoltativo) |

Per le categorie `"rete"` e `"conv"` le unità compaiono anche sulla mappa come piccoli cerchi. Per `"did"` e `"adm"` compaiono solo nella scheda.

---

## Aggiungere o togliere una struttura

- **Aggiungere:** il modo più semplice è il metodo A ("+ Struttura"). A mano, copia un blocco `{ … }` di una struttura simile, incollalo nell'elenco `structures`, cambia `id` e gli altri campi e controlla le virgole tra i blocchi.
- **Togliere:** cancella l'intero blocco `{ … }` della struttura e la virgola che lo separa dal blocco successivo.

## Se qualcosa va storto

Apri `dati.json` su GitHub, premi **History**, scegli l'ultima versione funzionante e ripristinala. Puoi anche correggere la riga indicata dal messaggio di errore sulla pagina.

## Provare la pagina sul proprio computer

Aperta con un doppio clic, `index.html` non riesce a leggere `dati.json`: è una restrizione di sicurezza dei browser. Per una copia da usare offline va usata la versione autonoma, un unico file HTML con i dati incorporati, che il curatore del repository può fornire.
