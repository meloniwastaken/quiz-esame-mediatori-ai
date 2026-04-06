# Spec: Quiz Mediatori — Applicazione HTML + JS

## Contesto

Applicazione **single-file** (`index.html`) per prepararsi all'esame di ammissione per Agenti di Affari in Mediazione (Camera di Commercio). Deve funzionare aprendo il file direttamente nel browser, senza server, senza build step, su qualsiasi dispositivo (desktop, tablet, mobile).

---

## Stack

- **Un solo file** `index.html` (HTML + CSS inline in `<style>` + JS inline in `<script>`)
- **Nessun file esterno**: le domande sono embedded direttamente nel file come variabile JS `const DOMANDE = [...]`
- Nessun framework, nessun bundler, nessun fetch, nessuna dipendenza di path. Vanilla JS ES6+
- Per le chiamate AI: **Google Gemini API** (modello `gemini-2.0-flash`, gratuito). La chiave API viene inserita dall'utente in un campo dedicato nell'interfaccia e salvata in `localStorage`
- Font da Google Fonts (CDN), icone da Lucide (CDN)

---

## Struttura dati

Le domande vivono in una variabile JS dichiarata all'inizio del `<script>`:

```js
const DOMANDE = [
  {
    "categoria": "Legislazione sulla Mediazione",
    "sottocategorie": [
      {
        "sottocategoria": "Legislazione sulla Mediazione I",
        "domande": [
          {
            "domanda": "L'interdetto giudiziale può ottenere l'iscrizione nel Registro Imprese con la qualifica di Agente di affari in mediazione?",
            "opzioni": [
              "Si",
              "No",
              "Sì, se è stata revocata l'interdizione giudiziale"
            ],
            "corretta": 2
          }
          // ... altre domande
        ]
      },
      {
        "sottocategoria": "Legislazione sulla Mediazione II",
        "domande": [ /* ... */ ]
      }
    ]
  },
  {
    "categoria": "Diritto",
    "sottocategorie": [ /* ... */ ]
  },
  {
    "categoria": "Estimo",
    "sottocategorie": [ /* ... */ ]
  }
];
```

Ogni domanda ha:
- `domanda` — testo della domanda
- `opzioni` — array di 3 stringhe
- `corretta` — indice 0/1/2 dell'opzione corretta

Non c'è un `id` per domanda: la posizione nella struttura è sufficiente a identificarla univocamente.

---

## Schermate / Flow

L'app è una **single-page application** con navigazione gestita via JS (nessun cambio di URL, nessun reload): si alternano due "viste" — Home e Quiz — mostrate/nascoste con JS.

### Vista 1 — Home

Ispirata visivamente alla pagina originale della Camera di Commercio:
https://www.rm.camcom.it/pagina918_quiz-esame-mediatori.html

Contenuto:
- Titolo della pagina
- Campo per inserire/modificare la **Gemini API Key** (tipo password, salvata in `localStorage` alla chiave `gemini_api_key`)
- **Link "Quiz casuale — 50 domande"** in evidenza, fuori dalle categorie, che avvia un test con 50 domande scelte casualmente da tutti gli argomenti di tutte le categorie
- Lista delle categorie, ognuna con le proprie sottocategorie. Per ogni sottocategoria: il nome e un link **"Esegui il test"** che avvia il quiz di quella sottocategoria

### Vista 2 — Quiz

Viene mostrata al click su "Esegui il test" o su "Quiz casuale". Contiene:

**Header:**
- Nome della sottocategoria (o "Quiz casuale" se random)
- Pulsante "← Torna alla home"

**Corpo — lista di tutte le domande del quiz, una dopo l'altra in verticale:**

Per ogni domanda:
- Testo della domanda (numerata: "1. ", "2. ", ecc.)
- Le 3 opzioni come radio button (una sola selezionabile)
- Pulsante **"Chiedi all'AI"**

**Comportamento del pulsante "Chiedi all'AI":**
1. Al click: tutti i pulsanti "Chiedi all'AI" in pagina vengono **disabilitati**, quello cliccato cambia testo in **"Attendi..."**
2. Viene inviata la chiamata a Gemini (vedi sezione AI)
3. Quando la risposta arriva: i pulsanti vengono **riabilitati**, quello cliccato torna a "Chiedi all'AI"
4. Sotto la domanda appare un **box blu chiaro** con il testo della risposta dell'AI
5. Se il box era già presente (chiamata precedente), il contenuto viene sostituito

**In fondo alla pagina:**
- Pulsante **"Invia"** che corregge il test:
  - Ogni opzione selezionata viene colorata: verde se corretta, rosso se sbagliata
  - Se una risposta è sbagliata, viene evidenziata in verde anche la risposta corretta
  - Le domande senza risposta vengono segnalate
  - Appare un riepilogo in cima: "Hai risposto correttamente a X domande su Y"
  - I radio button vengono disabilitati dopo l'invio

---

## Funzionalità AI (Gemini)

### Chiamata API

Endpoint:
```
https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=API_KEY
```

Metodo: `POST`, `Content-Type: application/json`

```json
{
  "contents": [
    {
      "parts": [
        { "text": "{{prompt}}" }
      ]
    }
  ]
}
```

### Prompt

```
La domanda è la seguente: {{domanda}}, la risposta corretta è {{risposta_corretta}}. Spiega perché la risposta corretta è questa.
```

Dove `{{risposta_corretta}}` è il testo dell'opzione corretta (non l'indice).

### Gestione errori

- API key mancante → messaggio nel box: "Inserisci la tua Gemini API Key nel campo in alto per usare questa funzione."
- Errore di rete o risposta non valida → messaggio: "Errore durante la chiamata all'AI. Riprova."
- Quota superata (HTTP 429) → messaggio: "Quota API esaurita. Riprova più tardi."

### UI del box risposta AI

- Appare direttamente sotto la domanda corrispondente
- Sfondo blu chiaro (`#e8f0fe` o simile), bordo blu, testo scuro
- I `**grassetti**` nella risposta di Gemini vengono convertiti in `<strong>`
- Gli `\n` vengono convertiti in `<br>`

---

## UX / UI

- **Mobile-first**, funziona bene su smartphone
- Dark mode automatica via `prefers-color-scheme: dark`
- Colori: palette professionale — verde per risposte corrette, rosso per errate, blu come colore primario
- Font leggibile da Google Fonts CDN
- Responsive: su desktop il layout è centrato con `max-width: 720px`

---

## Gestione stato

Tutto in memoria JS, nessun backend:

```js
const stato = {
  vistaCorrente: "home",   // "home" | "quiz"
  quiz: {
    titolo: "",            // nome sottocategoria o "Quiz casuale"
    domande: []            // array di oggetti domanda (flat, già estratti dalla struttura)
  },
  apiKey: ""               // caricata/salvata in localStorage
};
```

---

## File da consegnare

```
index.html    ← unico file, tutto dentro
```

---

## Note per Claude Code

- Il file è **uno solo**. Nessun file esterno, nessuna cartella.
- Inizia con un sottoinsieme di 10-15 domande reali nella variabile `DOMANDE` (distribuite su almeno 2 categorie e 3 sottocategorie) per poter testare subito il flusso completo.
- Non usare ES modules (`import`/`export`): il file viene aperto da `file://` e alcuni browser li bloccano in quel contesto.
- Commenta il codice in italiano.
