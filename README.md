# BandoRadar · JESAP Gestione Bandi

**Guida all’utilizzo · Trova, valuta e gestisci i bandi più adatti a JESAP**\
🌐 **Sito web:** <https://calabresedamiano66-glitch.github.io/BandoRadar/>

---

## 1. Cos’è BandoRadar

BandoRadar è il radar condiviso di JESAP per intercettare i bandi giusti. Raccoglie le opportunità di finanziamento, calcola automaticamente un punteggio di pertinenza da **0 a 100** per JESAP e permette a tutto il team di fare screening collaborativo in tempo reale su stati, valore atteso e note.

Con BandoRadar puoi:

* vedere a colpo d’occhio quanti bandi sono monitorati, quali sono più pertinenti e quali stanno per scadere;
* filtrare, ordinare e confrontare i bandi per punteggio, scadenza, budget, valore atteso e rendimento per ora;
* aggiornare stato e note di ogni bando, con salvataggio e sincronizzazione automatici per tutto il team e registro delle **Attività recenti**;
* consultare il testo di un bando in PDF affiancato al modulo di inserimento e importare/esportare l’elenco in formato CSV.

---

## 2. Accesso

BandoRadar è ad accesso riservato al team.

1. Apri il sito dal link indicato in testa a questa guida.
2. Nella schermata **Accedi** inserisci l’**Email** e la **Password** che ti ha dato il team.
3. Premi **Accedi**. Per uscire usa il pulsante **Esci** in alto a destra.

> **Nota:** accanto a **Esci** compare l’indicatore `● Sincronizzato`: significa che le tue modifiche sono salvate e allineate con quelle dei colleghi.

---

## 3. Come è organizzato il sito

Il menu in alto ha tre voci (**Home**, **Elenco Bandi** e **Guida**), più una barra di azioni rapide.

| Elemento | A cosa serve |
| :--- | :--- |
| **Home** | Panoramica: contatore Live, metriche chiave, bandi più caldi e urgenti, spiegazione del punteggio e attività recenti del team. |
| **Elenco Bandi** | L’elenco completo con filtri, ordinamenti, vista Tabella, vista 📡 Radar e pannelli di configurazione (CSV, punteggio, valore atteso). |
| **Guida** | Apre la finestra modale con la guida completa all’utilizzo. |
| **+ Nuovo bando** | Apre il modulo per inserire un bando a mano, con possibilità di affiancare il testo di un PDF. |
| **Carica CSV** | Importa molti bandi insieme da un file CSV (scegliendo se aggiungere o sostituire). |
| **📄 Carica PDF** | Apre direttamente il modulo di inserimento con il pannello di lettura PDF affiancato, per consultarlo mentre compili i campi. |
| **Esporta CSV** | Scarica tutti i bandi attuali, completi di stati, note, ore stimate e probabilità. |
| **Svuota elenco** | Cancella tutti i bandi presenti: usalo con attenzione. |

---

## 4. La Home

La Home ti dà il quadro immediato della situazione. In alto trovi i pulsanti rapidi **Vai ai bandi** e **Apri Vista Radar**, insieme al badge `Live · X bandi monitorati`.

### I contatori

* **Totale bandi:** tutti i bandi in elenco (clic su *"Vedi tutto l’elenco →"*).
* **Alta pertinenza (70+):** i bandi con punteggio da 70 in su (clic su *"Ordina per punteggio →"*).
* **Bandi idonei:** quelli con stato Idoneo (clic su *"Filtra per stato Idoneo →"*).
* **In scadenza (entro 14 gg):** i bandi prossimi alla chiusura (clic su *"Ordina per urgenza →"*).

Cliccando su un contatore si apre direttamente l’elenco già filtrato o ordinato di conseguenza.

### Bandi più caldi e urgenti

Mostra le opportunità attive più rilevanti per pertinenza e scadenza ravvicinata. Clicca su un bando per aprire subito la sua scheda.

---

## 5. Il punteggio di pertinenza (0–100)

Ogni bando viene valutato in automatico combinando tre fattori chiave per JESAP:

| Fattore | Come funziona | Punti |
| :--- | :--- | :--- |
| **Area tematica** | Affinità del bando con i servizi JESAP | `+60` / `+30` / `0` |
| **Concetti chiave** | Parole chiave trovate nel bando (+10 ciascuna) | `max +40` |
| **Scadenza** | Urgenza sotto i 14 giorni; un bando già scaduto vale 0 | `−20` |

**Lettura del punteggio:** `70+` Alta pertinenza · `40–69` Media · `<40` Bassa

---

## 6. L’Elenco Bandi

### Riepilogo e filtri

In cima alla pagina vedi sei indicatori sintetici: **Bandi in elenco**, **Alta pertinenza (70+)**, **Idonei**, **In scadenza (entro 14 giorni)**, **Bandi scaduti** e il **Valore atteso dei bandi in lavorazione (In analisi + Idonei)**.

Subito sotto puoi filtrare e ordinare tramite:

* **Cerca:** per trovare un bando per parola chiave.
* **Stato:** Tutti, Nuovo, In analisi, Idoneo, Scartato, oppure Scaduti (data passata).
* **Area:** Tutte oppure una specifica area tematica.
* **Ordina per:** Punteggio (dal più alto), Scadenza (dalla più vicina), Budget (dal più alto), Valore atteso (dal più alto), Rendimento per ora (dal più alto) o Codice ID.
* **Azzera filtri:** per tornare rapidamente alla vista completa.

### Vista Tabella e vista 📡 Radar

* **Tabella:** l’elenco classico, una riga per bando. I bandi scaduti sono evidenziati con una riga rossa chiara.
* **📡 Radar:** una mappa visiva in cui i bandi sono disposti per area tematica; più sono vicini al centro, più la scadenza è ravvicinata (cerchi a 14, 30, 60 e 90 giorni; oltre i 90 giorni i punti stanno sul bordo). Il colore indica la pertinenza:
  * 🟢 **verde** = alta pertinenza
  * 🟡 **giallo** = media pertinenza
  * ⚪ **grigio** = bassa pertinenza

---

## 7. La scheda di un bando

Cliccando su un bando si apre la sua scheda di dettaglio, con:

* ente erogatore, area tematica, scadenza, budget massimo e valore atteso;
* descrizione, parole chiave e concetti rilevati;
* il dettaglio del calcolo del punteggio;
* le **Azioni rapide**: cambio di **Stato** (Nuovo, In analisi, Idoneo, Scartato) e **Nota del team**.

> **Importante:** stato e note vengono salvati automaticamente e sincronizzati in tempo reale con il team. Non serve premere “salva”. Per correggere i dati del bando (ore stimate, probabilità, budget…) usa **✎ Modifica bando**; per uscire premi **Chiudi**.

---

## 8. Aggiungere un bando a mano

1. Premi **+ Nuovo bando** (oppure **📄 Carica PDF** nella barra in alto).
2. Compila almeno i campi obbligatori **Titolo \*** e **Scadenza \***.
3. Se vuoi, completa gli altri campi: **Ente erogatore**, **Area tematica** (scegliendo tra le 8 aree JESAP o *Altro*), **Budget massimo (€)**, **Ore stimate per preparare la domanda**, **Probabilità di vincere** (*Non ancora stimata* · *Bassa 10%* · *Media 30%* · *Alta 60%*), **Parole chiave (separate da virgola)** e **Descrizione breve**.
4. Premi **Aggiungi bando**.

### Consultare un PDF mentre compili

Nel modulo, il pulsante **📄 Importa da PDF** apre il testo del bando nel pannello **Testo del PDF caricato** accanto ai campi (con navigazione tra le occorrenze tramite i controlli `‹` `›`), così puoi consultarlo e compilare i campi manualmente in sicurezza. Per chiudere il pannello usa **Chiudi pannello PDF**. Il PDF serve solo alla consultazione: i campi vanno compilati a mano.

---

## 9. Importare bandi da CSV

Il modo più semplice: apri il riquadro **Come preparare il file CSV** nell’Elenco Bandi, scarica il modello con **Scarica modello CSV**, aprilo con Excel, sostituisci la riga di esempio con i tuoi bandi (una riga per bando) e salvalo sempre come **CSV**. Poi caricalo con **Carica CSV**.

| Colonna | Obbligatoria | Come scriverla | Esempio |
| :--- | :--- | :--- | :--- |
| `ID` | no | Se è vuota o già usata, il tool assegna un codice libero | `BND-01` |
| `Titolo` | **sì** | Testo libero. Le righe senza titolo vengono saltate | `Voucher digitalizzazione PMI` |
| `Ente_Erogatore` | no | Testo libero | `Regione Lazio` |
| `Area_Tematica` | consigliata | Una di queste: *Consulenza Aziendale, Innovazione Digitale & AI, Formazione & Competenze, Terzo Settore & Sociale, Marketing & Export, Sostenibilità & Energia, Agricoltura, Sicurezza & Edilizia*. Altre aree valgono 0 punti | `Consulenza Aziendale` |
| `Budget_Max_EUR` | no | Solo il numero, in euro | `50000` |
| `Scadenza` | **sì** | `AAAA-MM-GG` (va bene anche `GG/MM/AAAA`). I bandi già scaduti o con la data scritta male non vengono importati | `2027-06-30` |
| `Parole_Chiave` | no | Separate da virgola | `consulenza, analisi dati` |
| `Descrizione_Breve` | no | Una o due frasi | `Contributi per servizi di consulenza...` |
| `Stato` | no | `Nuovo`, `In analisi`, `Idoneo` o `Scartato`. Se vuoto: `Nuovo` | `Nuovo` |
| `Note` | no | Testo libero |  |
| `Ore_Stimate` | no | Ore di lavoro previste per preparare la domanda (solo il numero) | `40` |
| `Probabilita` | no | `Bassa`, `Media` o `Alta` | `Media` |

La prima riga del file deve contenere i nomi delle colonne. Maiuscole, spazi e ordine delle colonne non contano (es. `Area tematica` va bene come `Area_Tematica`). Le colonne possono essere separate da virgola o da punto e virgola.

### Aggiungi o Sostituisci?

Dopo aver scelto il file con **Carica CSV** compare una finestra con due modalità:

* **Aggiungi:** tiene i bandi attuali (con stati e note) e aggiunge solo quelli nuovi, saltando i doppioni (stesso titolo e stessa scadenza).
* **Sostituisci:** cancella i bandi attuali e tiene solo quelli del file.

> **Attenzione:** in caso di dubbio scegli **Aggiungi**, che non fa perdere stati e note già inseriti. Prima di **Sostituire** o usare **Svuota elenco**, esporta un CSV di backup.

---

## 10. Esportare e svuotare

**Esporta CSV** scarica tutti i bandi attuali, completi di stati e note: utile per condividere l’elenco o fare un backup. **Svuota elenco** elimina i bandi presenti.

---

## 11. Il valore atteso

Nel riquadro **Valore atteso: come si calcola** dell’Elenco Bandi trovi lo strumento che risponde alla domanda *“ne vale la pena?”*:

$$
\text{Valore atteso} = (\text{Budget} \times \text{Probabilità di vincere}) - (\text{Ore stimate} \times \text{Costo di un'ora di lavoro})
$$

* **Probabilità:** Bassa = `10%`, Media = `30%`, Alta = `60%`.
* **Rendimento per ora:** è il valore atteso diviso le ore; dice quanto “rende” ogni ora spesa sul bando.
* **Costo orario:** si imposta nel campo *“Costo (o valore) di un’ora di lavoro di un socio (€/ora)”* e si conferma con **Salva e ricalcola**.
* **Ore e probabilità:** si inseriscono dal modulo di creazione o con la matita **✎** di ogni bando.

> **Da ricordare:** si usa il budget massimo del bando, quindi è una stima ottimistica: serve a confrontare i bandi tra loro, non a prevedere l’incasso.

---

## 12. Personalizzare i criteri di punteggio

Nel riquadro **Criteri di punteggio** dell’Elenco Bandi puoi modificare i concetti cercati nei bandi. Scrivi un concetto per riga, nel formato `Nome: variante, variante, ...`. Puoi scrivere solo l’inizio di una parola (es. `consulen` trova *consulenza*, *consulente*…); maiuscole e accenti non contano.

Con **Salva criteri e ricalcola** il punteggio di tutti i bandi viene aggiornato; con **Ripristina criteri iniziali** torni alla configurazione di partenza.

---

## 13. Consigli rapidi

* **Parti dalla Home:** guarda i *“Bandi più caldi e urgenti”*, i bandi in scadenza entro 14 giorni e le *“Attività recenti”* del team.
* **Usa gli stati con coerenza:** `Nuovo → In analisi → Idoneo` oppure `Scartato`, così il valore atteso dei bandi in lavorazione (`In analisi + Idonei`) resta affidabile.
* **Compila ore stimate e probabilità:** senza queste, valore atteso e rendimento per ora non sono significativi.
* **Lascia una nota del team su ogni bando analizzato:** motivo della scelta, referente, prossimi passi.
* **Esporta periodicamente un CSV di backup.**

---

## 14. Architettura e Stack Tecnico

L’applicazione è realizzata come **single-file web app** (`index.html`) per mantenere semplice la distribuzione e l’aggiornamento senza dipendere da un server applicativo o da un build step complesso[cite: 3, 4].

* **Frontend (`index.html`):** raccoglie struttura HTML, fogli di stile CSS (con variabili centralizzate in `:root`) e logica JavaScript nativa[cite: 3, 4].
* **Hosting (GitHub Pages):** ospita il file `index.html` sul branch `main` (cartella `/ (root)`) e lo distribuisce via web, senza conservare i dati dell’applicazione[cite: 4, 7].
* **Backend / BaaS (Supabase):** gestisce il database PostgreSQL, la Data API, l’autenticazione tramite email e password e gli aggiornamenti in tempo reale tramite la libreria ufficiale Supabase (v`2.119.2`)[cite: 4, 7].
* **Dataset di partenza:** `dataset_bandi_jesap.csv` (12 bandi)[cite: 4].

Il calcolo dei punteggi, i filtri, gli ordinamenti e i controlli sui dati vengono eseguiti nel browser dell’utente, mentre Supabase funge da archivio centralizzato, controllo d’accesso e canale di sincronizzazione realtime tra le sessioni attive[cite: 4]. La scelta di Supabase rispetto ad alternative come Neon è legata alla disponibilità integrata di login, collegamento sicuro e realtime senza dover realizzare una componente server aggiuntiva[cite: 6].

## 15. Database, Regole sui Dati e Sicurezza

* **Tabelle e impostazioni condivise:** il database su Supabase è configurato tramite `setup_supabase.sql` (regione Europa, Data API attiva e RLS abilitata) con le tabelle principali `bandi` e `impostazioni` (per i criteri di punteggio condivisi)[cite: 6, 7].
* **Controlli e sanificazione:** il tool verifica la presenza di titolo e scadenza, blocca l’inserimento di nuovi bandi già scaduti, evita duplicati sulla coppia titolo + scadenza, assegna il primo codice libero (`BND-13`, `BND-14`…) quando necessario e normalizza formati CSV (separatori `,` o `;`, date `GG/MM/AAAA` → `AAAA-MM-GG`, importi come `"€ 50.000"` → `50000`)[cite: 6].
* **Sicurezza e permessi:** le policy **Row Level Security (RLS)** limitano lettura e scrittura ai soli utenti autenticati; le registrazioni libere (*Allow new users to sign up*) sono disattivate e gli account vengono creati dal pannello **Authentication → Users**[cite: 6, 7]. Nel codice pubblico compaiono solo *Project URL* e *Publishable key*, mentre *secret key* / `service_role` e password del database restano riservate; i testi inseriti dagli utenti vengono trattati come testo semplice per prevenire problemi legati a caratteri come `<` o `"`[cite: 7].

## 16. Verifiche e Collaudo

Prima del rilascio, l’applicazione è stata testata in browser (inclusa una configurazione con due finestre aperte per simulare più membri del team) e verificata sull’istanza live su GitHub Pages[cite: 7, 8]:
* accesso con credenziali valide e non valide e protezione dei dati per utenti non autenticati[cite: 7];
* importazione CSV con duplicati, bandi scaduti, date non valide, colonne disallineate o salvate da Excel[cite: 7];
* propagazione realtime (< 1 secondo) di modifiche, stati, note ed eliminazioni tra sessioni aperte[cite: 7];
* preservazione di cursore e testo durante la scrittura di una nota mentre un altro utente modifica un bando[cite: 7];
* inserimento simultaneo di bandi senza generazione di ID duplicati[cite: 8];
