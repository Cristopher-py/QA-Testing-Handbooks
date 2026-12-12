
## Panoramica

Le tecniche di Testing fondamentali applicate durante lo sviluppo di un prodotto Software possono essere catalogate come mostrato.


```mermaid
flowchart LR
    subgraph BB ["Tecniche black-box"]
        direction TB
        BB1["Partizionamento di equivalenza"]
        BB2["Analisi dei valori limite"]
        BB3["Testing della tabella delle decisioni"]
        BB4["Testing delle transizioni di stato"]
    end

    subgraph WB ["Tecniche white-box"]
        direction TB
        WB1["Testing delle istruzioni"]
        WB2["Testing dei rami"]
    end

    subgraph EB ["Tecniche basate sull'esperienza"]
        direction TB
        EB1["Error Guessing"]
        EB2["Testing esplorativo"]
        EB3["Testing Checklist-Based"]
    end

    style BB fill:none,stroke:#0284c7,stroke-width:2px,color:#0f172a
    style WB fill:none,stroke:#059669,stroke-width:2px,color:#0f172a
    style EB fill:none,stroke:#7e22ce,stroke-width:2px,color:#0f172a

    style BB1 fill:none,stroke:#0284c7,color:#0f172a
    style BB2 fill:none,stroke:#0284c7,color:#0f172a
    style BB3 fill:none,stroke:#0284c7,color:#0f172a
    style BB4 fill:none,stroke:#0284c7,color:#0f172a

    style WB1 fill:none,stroke:#059669,color:#0f172a
    style WB2 fill:none,stroke:#059669,color:#0f172a

    style EB1 fill:none,stroke:#7e22ce,color:#0f172a
    style EB2 fill:none,stroke:#7e22ce,color:#0f172a
    style EB3 fill:none,stroke:#7e22ce,color:#0f172a
```


- **Tecniche di Test black-box**: analisi funzionale e non funzionale dell'oggetto di Test senza fare riferimento o senza conoscere la sua istruzione interna.
	- <u>Partizionamento di equivalenza</u>: divisione degli input/output in classi (di equivalenza) che si comportano allo stesso modo. Verifica un valore per classe.
	- <u>Analisi dei valori limite</u>: Testing dei valori limite delle classi dove si concentrano solitamente i difetti.
	- <u>Testing della tabella delle decisioni</u>: rappresentazione di combinazioni di condizioni e azioni. Ogni regola diventa un caso di Test per logiche complesse.
	- <u>Testing delle transizioni di stato</u>: modellizzazione di stati/eventi/transizioni. Copre stati, transizioni valide e illecite, sequenze e cicli.
- **Tecniche di Test white-box**: analisi della struttura interna dell'oggetto di Test accedendo direttamente al codice sorgente.
	- <u>Testing delle istruzioni</u>: verifica di ogni istruzione di codice.
	- <u>Testing dei rami</u>: verifica di ogni flusso di codice.
- **Tecniche di Test basate sull'esperienza**: analisi dell'oggetto di Test senza conoscere la sua struttura interna come per le tecniche black-box, ma facendo uso di approcci euristici e facendo affidamento all'esperienza e conoscenza del Software Tester.
	- <u>Error Guessing</u>: ipotesi di difetti tipici e creazione di Test mirati.
	- <u>Testing esplorativo</u>: esplorazione, progettazione ed esecuzione insieme adattandosi ai risultati.
	- <u>Testing Checklist-Based</u>: uso di liste di controllo da standard/esperienza per coerenza e copertura di aspetti noti.

---

## Tecniche di black-box

### Partizionamento di equivalenza

**Classi di equivalenza**
Una classe di equivalenza è un sottoinsieme di inputs e outputs, ma più in generale anche valori interni, parametri ecc..., per il quale ci si aspetta che l'oggetto di Test si comporti allo stesso modo.

**Caratteristiche delle classi di equivalenza**
Le classi di equivalenza non possono sovrapporsi tra loro: se un input appartiene a una classe di equivalenza, allora non può appartenere a un'altra classe.
Una classe di equivalenza non può essere vuota, deve contenere almeno un elemento.
In generale le classi di equivalenza possono essere insiemi finiti o infiniti di elementi, ordinati o non ordinati, continue o discrete.

**Principio delle classi di equivalenza**
Tutti gli elementi di input che appartengono a una stessa classe di equivalenza vengono elaborati allo stesso modo, producendo outputs coerenti tra loro.
Per questo motivo, se un Test su un qualche valore della classe di equivalenza rileva un difetto, lo stesso difetto sarà rilevato da qualsiasi altro valore della stessa classe.
Per ogni classe di equivalenza, è sufficiente Testare un solo elemento rappresentativo.

**Classi di equivalenza valide e invalide**
Una classe di equivalenza è detta valida se contiene solo elementi validi.
Una classe di equivalenza è detta invalida se contiene solo elementi invalidi.
Una classe di equivalenza non può avere sia elementi validi che invalidi: o contiene solo elementi validi o solo elementi invalidi.

**Partizione in classi di equivalenza e copertura** 
L'attività del partizionamento consiste nell'identificare le classi di equivalenza degli inputs/outputs per l'oggetto sotto Test.
La copertura del 100% di tutte le classi di equivalenza è garantita se si Testa almeno un elemento per ogni classe, considerando le classi valide e anche quelle invalide.

**Each Choice**
Con più insiemi di partizioni, dove ad esempio quando l'oggetto di Test accetta come input più di un valore, il criterio minimo di copertura è la Each Choice: ogni partizione di ogni insieme esercitata almeno una volta garantisce la copertura al 100% senza considerare tutte le combinazioni.

#### Esempi di classi di equivalenza

Di seguito alcuni esempi di classi di equivalenza.

**1 - Input singolo con range numerico naturale**
L'oggetto sotto Test accetta come valori età comprese tra 18 e 65 anni inclusi. Rifiuta tutte le altre età.

- Classe valida: {18, 19, 20, ... , 63, 64, 65}
- Classe invalida (sotto 18): {..., 15, 16, 17}
- Classe invalida (sopra 65): {66, 67, 68, ...}

Su un'unica linea: {..., 15, 16, 17} {18, 19, 20, ... , 63, 64, 65} {66, 67, 68, ...}
Questo è un esempio di partizione ordinata delle classi valide e invalide.

**2 - Partizione discreta non ordinata**
L'oggetto di Test accetta solo 3 colori: rosso, verde, blu. Scarta tutti gli altri.

- Classe valida 1: {rosso}
- Classe valida 2: {verde}
- Classe valida 3: {blu}
- Classe invalida: {tutti gli altri colori}

La classe invalida è un esempio di partizione non ordinata in quanto non c'è un'ordine intrinseco alla classe. 

**3 - Input con vincolo sul tipo e formato**
L'oggetto sotto Test accetta codici fiscali di 16 caratteri alfanumerici.

- Classe valida: insieme di tutte le stringhe alfanumeriche di lunghezza 16.
- Classe invalida (sulla lunghezza): insieme di tutte le stringhe alfanumeriche di lunghezza diversa da 16.
- Classe invalida (sul tipo di carattere): insieme di tutte le stringhe che presentano almeno un carattere speciale (es. N/A, =, ?...) di lunghezza 16.

Da notare che le stringhe che contengono caratteri speciali e sono di lunghezza diversa da 16 appartengono ad entrambe le classi di equivalenza invalide.

**4 - Input booleano**
L'oggetto sotto Test accetta solo True o False

- Classe valida (vero): {True}
- Classe invalida (false): {False}
- Classe invalida: qualsiasi altra cosa.

L'insieme {True, False} non è una classe di equivalenza. Questo perché il comportamento dell'oggetto cambia in base all'input fornito.

**5 - Input multipli ed Each Choice**
L'oggetto di Test accetta 2 input contemporaneamente:
- Input viaggio: {Economy, Business} , partizioni valide
- Input bagaglio (booleano): {True, False}, partizioni valide

Classi di equivalenza per l'input viaggio:
- V1: {Economy}
- V2: {Business}
- I1: {Altro}, non valida

Classi di equivalenza per l'input bagaglio:
- V3: {True}
- V4: {False}
- I2: {Non booleano}, non valida

Visivamente, gli input possono essere organizzati in una matrice:


<table>
  <thead>
    <tr>
      <th>Matrice degli inputs</th>
      <th>True</th>
      <th>False</th>
      <th>Non booleano</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Economy</strong></td>
      <td style="background-color: rgba(46, 204, 113, 0.28);"><strong>Input valido</strong><br>{Economy, True}</td>
      <td style="background-color: rgba(52, 152, 219, 0.28);"><strong>Input valido</strong><br>{Economy, False}</td>
      <td style="background-color: rgba(241, 196, 15, 0.28);"><strong>Input invalido</strong><br>{Economy, Non booleano}</td>
    </tr>
    <tr>
      <td><strong>Business</strong></td>
      <td style="background-color: rgba(52, 152, 219, 0.28);"><strong>Input valido</strong><br>{Business, True}</td>
      <td style="background-color: rgba(46, 204, 113, 0.28);"><strong>Input valido</strong><br>{Business, False}</td>
      <td style="background-color: rgba(241, 196, 15, 0.28);"><strong>Input invalido</strong><br>{Business, Non booleano}</td>
    </tr>
    <tr>
      <td><strong>Altro</strong></td>
      <td style="background-color: rgba(230, 126, 34, 0.30);"><strong>Input invalido</strong><br>{Altro, True}</td>
      <td style="background-color: rgba(230, 126, 34, 0.30);"><strong>Input invalido</strong><br>{Altro, False}</td>
      <td style="background-color: rgba(231, 76, 60, 0.28);"><strong>Doppio invalido</strong><br>{Altro, Non booleano}</td>
    </tr>
  </tbody>
</table>


> Nota: le celle della matrice sono combinazioni dei 2 inputs, non classi di equivalenza.

*Each Choice* richiede che ogni partizione di ogni insieme sia esercitata almeno una volta. Con 2 insiemi da 2 partizioni valide bastano 2 Test cases: o si Testa la diagonale (celle verdi) oppure l'antidiagonale (celle blu).
Le partizioni invalide si Testano una alla volta con l'altro parametro su valore valido: è sufficiente Testare una delle 2 celle gialle e una delle 2 celle arancioni per coprire le classi di equivalenza invalide almeno una volta.

### Analisi dei valori limite

**Valori limite**
Per una classe di equivalenza ordinata, i suoi estremi sono detti valori limite.
Per classi di equivalenza non ordinate, non è possibile definire dei valori limite.

**Analisi dei valori limite**
L'analisi dei valori limite è la tecnica che esercita nei Test i limiti delle partizioni di equivalenza anziché valori interni, in quanto è più probabile che gli sviluppatori sbaglino proprio sui confini delle classi.
I difetti tipici rilevati sono appunto i limiti errati di posizione o mancanti.

Di seguito un diagramma a barre puramente qualitativo sulla probabilità di individuare un bug quando si esercita una classe di equivalenza ordinata. L'esempio mostrato è la classe di equivalenza valida x = {18, 19, 20, ..., 63, 64, 65}, dove i valori limite inferiore e superiore sono rispettivamente 18 e 65.


```mermaid
---
config:
    themeVariables:
        xyChart:
            plotColorPalette: "#E63946"
---
xychart-beta
    title "Analisi dei Valori Estremi - Probabilità di Bug"
    x-axis "Valori di input (Partizione valida: 18 - 65)" [13, 14, 15, 16, 17, 18, 19, 20, 23, 28, 35, 41.5, 48, 55, 60, 63, 64, 65, 66, 67, 68, 69, 70]
    y-axis "Probabilità qualitativa di bug" 0 --> 100
    bar [1, 2, 10, 60, 90, 90, 60, 10, 2, 1, 1, 1, 1, 1, 2, 10, 60, 90, 90, 60, 10, 2, 1]
```

Tendenzialmente i difetti vengono individuati con maggiore frequenza ai valori estremi della classe di partizione di riferimento e ai valori immediatamente adiacenti.

**Tecniche di analisi dei valori limite:**
L'ISTQB (Foundation Level) promuove 2 tecniche per la copertura dei valori limite:

- <u>Analisi a 2 valori</u>: per ogni valore limite, vengono Testati il valore limite e il suo adiacente più vicino nella partizione adiacente.
- <u>Analisi a 3 valori</u>: per ogni valore limite, vengono Testati il valore limite ed entrambi i valori adiacenti. Un valore appartiene alla partizione adiacente.

#### Esempio di analisi dei valori limite

**1 - Input singolo con range numerico naturale**
L'oggetto sotto Test accetta come valori età comprese tra 18 e 65 anni inclusi. Rifiuta tutte le altre età inviando un messaggio di rifiuto all'utente.

Vincoli:
- L'età deve essere un numero naturale
- Età minima: 0
- Età massima: 99

Il sistema si comporta diversamente se forniti input che non rispettano i vincoli (messaggio di errore a schermo per l'utente).

- Classe valida: {18, 19, 20, ... , 63, 64, 65}
- Classe invalida (sotto 18): {0, 1, 2, ..., 15, 16, 17}
- Classe invalida (sopra 65): {66, 67, 68, 97, 98, 99}
- Classe invalida (sotto 0): {..., -3, -2, -1}
- Classe invalida (sopra 99): {100, 101, 102, ...}
- Classe invalida (carattere come input): {insieme dei carattere}
- Classe invalida (numero decimale come input): {insieme dei numeri razionali}

Su un'unica linea: {..., -3, -2, -1} {0, 1, 2, ..., 15, 16, 17} {18, 19, 20, ... , 63, 64, 65} {66, 67, 68, ..., 97, 98, 99} {100, 101, 102, ...}

I valori limite sono di seguito identificati:

Valori limite: {-1, 0, 17, 18, 65, 66, 99, 100}

**Analisi a 2 valori**

Per ogni valore limite, si Testa il valore limite e il valore più vicino appartenente alla classe adiacente.

TC1:
- Input: {-1}
- Output previsto: messaggio di errore
TC2:
- Input: {0}
- Output previsto: messaggio di rifiuto dell'età
TC3:
- Input: {17}
- Output previsto: messaggio di rifiuto dell'età
TC4:
- Input: {18}
- Output previsto: età accettata
TC5:
- Input: {65}
- Output previsto: età accettata
TC6:
- Input: {66}
- Output previsto: messaggio di rifiuto dell'età
TC7:
- Input: {99}
- Output previsto: messaggio di rifiuto dell'età
TC8:
- Input: {100}
- Output previsto: messaggio di errore
TC9 (robustezza):
- Input: {a}
- Output: messaggio di errore
TC10 (robustezza):
- Input: {1.2}
- Output: messaggio di errore

**Analisi a 3 valori**

Per ogni valore limite, si Testa il valore limite e i 2 valori adiacenti di cui uno appartiene alla classe di equivalenza adiacente.

TC1:
- Input: {-2}
- Output previsto: messaggio di errore
TC2:
- Input: {-1}
- Output previsto: messaggio di errore
TC3:
- Input {0}
- Output previsto: messaggio di rifiuto dell'età
TC4:
- Input {1}
- Output previsto: messaggio di rifiuto dell'età
TC5:
- Input: {16}
- Output previsto: messaggio di rifiuto dell'età
TC6:
- Input: {17}
- Output previsto: messaggio di rifiuto dell'età
TC7:
- Input {18}
- Output previsto: età accettata
TC8:
- Input {19}
- Output previsto: età accettata
TC9:
- Input: {64}
- Output previsto: età accettata
TC10:
- Input: {65}
- Output previsto: età accettata
TC11:
- Input {66}
- Output previsto: messaggio di rifiuto dell'età
TC12:
- Input {67}
- Output previsto: messaggio di rifiuto dell'età
TC13:
- Input: {98}
- Output previsto: messaggio di rifiuto dell'età
TC14:
- Input: {99}
- Output previsto: messaggio di rifiuto dell'età
TC15:
- Input {100}
- Output previsto: messaggio di errore
TC16:
- Input {101}
- Output previsto: messaggio di errore
TC17 (robustezza):
- Input: {a}
- Output: messaggio di errore
TC18 (robustezza):
- Input: {1.2}
- Output: messaggio di errore

**L'analisi a 3 valori è più efficace**
L'analisi a 3 valori è più rigorosa rispetto a quella a 2 valori in quanto rileva difetti che l'analisi a 2 valori trascura.
Riprendendo l'esercizio precedente, se l'implementazione accettasse solo i valori limite, ad esempio `IF (età = 18 OR età = 65)` invece di `IF (età ≥ 18 AND età ≤ 65)` , l'analisi a 2 valori passerebbe senza rilevare nulla in quanto `18` e `65` sono accettati, `17` e `66` rifiutati.
L'analisi a 3 valori, Testando `19` e `64`, scoprirebbe che vengono rifiutati pur dovendo essere accettati, e il difetto emergerebbe.

### Testing della tabella delle decisioni

**Tabella delle decisioni**
Una tabella delle decisioni è uno strumento per Testare requisiti che specificano come diverse combinazioni di condizioni producono risultati differenti.
Una tabella delle decisioni permette di rappresentare in modo sistematico regole di Business complesse.

**Layout tabelle delle decisioni**
Una tabella delle decisioni si compone nel seguente modo:

- <u>Righe</u>: le righe contengono le condizioni (input) e le azioni risultanti (output).
- <u>Colonne</u>: le colonne contengono le regole decisionali, combinazioni uniche di condizioni con le azioni associate.

**Forme delle tabelle delle decisioni**
Una tabella delle decisioni può essere di due tipologie differenti:

- <u>Limited-entry</u>: le condizioni e le azioni sono puramente booleane.
- <u>Extended-entry</u>: le condizioni e azioni possono assumere valori multipli non necessariamente solo booleani.

**Notazione**
Nelle tabelle delle decisioni spesso si adotta la seguente simbologia:

- **T** $\to$ Condizione vera.
- **F** $\to$ Condizione falsa.
- **-** $\to$ Condizione/azione irrilevante.
- **N/A** $\to$ Condizione/azione non fattibile per quella regola.
- **X** $\to$ Azione da eseguire
Una cella vuota indica un'azione da non eseguire.

**Creare una tabella delle decisioni**
Per realizzare una tabella delle decisioni, si può procedere come descritto:

1. Identificare condizioni e azioni dai requisiti/regole di business. Esse diventano le righe della tabella.
2. Elencare le combinazioni di condizioni possibili. Ogni combinazione fattibile diventa una colonna della tabella.
3. Compilare i valori e marcare le azioni.
4. Semplificare la tabella eliminando le colonne con combinazioni non fattibili.
5. Minimizzare unendo in un'unica colonna le colonne in cui alcune condizioni non influiscono sul risultato.

**Copertura di una tabella delle decisioni**
Gli elementi di copertura sono le colonne contenenti le combinazioni fattibili di condizioni (le regole decisionali).
La copertura è misurata come il rapporto tra le colonne esercitate e il numero totale di colonne fattibili.
Le colonne non fattibili vengono eliminate e non contano mentre quelle minimizzate rappresentano più combinazioni con una sola colonna.
Per il 100% di copertura ogni Test case deve esercitare tutte le colonne fattibili, dunque ogni regola almeno una volta.

#### Esempi di una tabella delle decisioni

**1 - Tabella Limited-Entry**
Di seguito viene riportato un esempio di una tabella delle decisioni limited-entry che descrive l'approvazione o il rifiuto di un prestito di denaro in base all'età del soggetto e al reddito.

Regole di Business:
- Il prestito è approvato se l'età del richiedente è maggiore o uguale a 18 e ha un reddito maggiore o uguale a 1000.
- Il prestito è rifiutato in tutti gli altri casi.

Di seguito la tabella delle decisioni per questo scenario.

| Condizioni / Azioni  | R1  | R2  | R3  | R4  |
| -------------------- | :-: | :-: | :-: | :-: |
| Età ≥ 18             |  T  |  T  |  F  |  F  |
| Reddito ≥ 1000       |  T  |  F  |  T  |  F  |
| **Approva prestito** |  X  |     |     |     |
| **Rifiuta**          |     |  X  |  X  |  X  |

Le colonne R1, R2, R3 e R4 rappresentano le 4 casistiche possibili che si possono avere.

#### Esempio di Testing della tabella delle decisioni

Lo scenario è quello di una spedizione di un ordine online.
Di seguito vengono descritte le logiche di Business.

**Requisiti (regole di business):**
- Spedizione gratuita se l'ordine è maggiore o uguale a 50 € e il cliente è iscritto al programma fedeltà.
- Spedizione gratuita anche se l'ordine è maggiore o uguale a 100 €, indipendentemente dall'iscrizione.
- Altrimenti si paga la spedizione, che ha un costo di 5 €.
- Se l'indirizzo è fuori zona, si applica sempre un supplemento di 10 € in aggiunta a quanto sopra.

**Condizioni identificate:**
- C1: Ordine maggiore o uguale 50 € - Booleano
- C2: Cliente iscritto al programma fedeltà - Booleano
- C3: Ordine maggiore o uguale 100 € - Booleano
- C4: Indirizzo fuori zona - Booleano

**Azioni:**
- A1: Spedizione gratuita
- A2: Spedizione 5 €
- A3: Supplemento 10 €

La tabella delle decisioni (grezza, senza semplificazioni) è di seguito rappresentata:

| Condizioni / Azioni                         | R1  | R2  | R3  | R4  | R5  | R6  | R7  | R8  | R9  | R10 | R11 | R12 | R13 | R14 | R15 | R16 |
| ------------------------------------------- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **C1: Ordine maggiore o uguale a 50 €**  |  F  |  F  |  F  |  F  |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |  T  |  T  |  T  |  T  |
| **C2: Cliente iscritto**                    |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |
| **C3: Ordine maggiore o uguale a 100 €** |  F  |  F  |  T  |  T  |  F  |  F  |  T  |  T  |  F  |  F  |  T  |  T  |  F  |  F  |  T  |  T  |
| **C4: Fuori zona**                          |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |
| **A1: Spedizione gratuita**                 |     |     | N/A | N/A |     |     | N/A | N/A |     |     |  X  |  X  |  X  |  X  |  X  |  X  |
| **A2: Spedizione 5 €**                   |  X  |  X  | N/A | N/A |  X  |  X  | N/A | N/A |  X  |  X  |     |     |     |     |     |     |
| **A3: Supplemento 10 €**                 |     |  X  | N/A | N/A |     |  X  | N/A | N/A |     |  X  |     |  X  |     |  X  |     |  X  |

Alcune combinazioni sono impossibili, come evidenziato da N/A.
Infatti, le condizioni R3, R4, R7 e R8 evidenziano che l'ordine effettuato è maggiore o uguale a 100 € (T), dunque non è possibile avere la cella "ordine maggiore o uguale a 50 €" settata a False (F).

Eliminando le condizioni impossibili, si ha una tabella più semplice:

| Condizioni / Azioni                         | R1  | R2  | R3  | R4  | R5  | R6  | R7  | R8  | R9  | R10 | R11 | R12 |
| ------------------------------------------- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **C1: Ordine maggiore o uguale a 50 €**  |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |  T  |  T  |  T  |  T  |
| **C2: Cliente iscritto**                    |  F  |  F  |  T  |  T  |  F  |  F  |  F  |  F  |  T  |  T  |  T  |  T  |
| **C3: Ordine maggiore o uguale a 100 €** |  F  |  F  |  F  |  F  |  F  |  F  |  T  |  T  |  F  |  F  |  T  |  T  |
| **C4: Fuori zona**                          |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |  F  |  T  |
| **A1: Spedizione gratuita**                 |     |     |     |     |     |     |  X  |  X  |  X  |  X  |  X  |  X  |
| **A2: Spedizione 5 €**                   |  X  |  X  |  X  |  X  |  X  |  X  |     |     |     |     |     |     |
| **A3: Supplemento 10 €**                 |     |  X  |     |  X  |     |  X  |     |  X  |     |  X  |     |  X  |

Le colonne sono scese da 16 a 12.

Possiamo ora applicare delle semplificazioni alla tabella per ridurne la complessità, applicando solo le regole di Business.
Lasciando che un LLM (in *Reasoning mode*) effettui la semplificazione, si ottiene una tabella a 8 colonne.

Di seguito una possibile soluzione:

| Condizioni / Azioni                        | **R1** | **R2** | **R3** | **R4** | **R5** | **R6** | **R7** | **R8** |
| ------------------------------------------ | :----: | :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| **C1: Ordine maggiore o uguale a 50 €** |   T    |   T    |   F    |   T    |   T    |   T    |   F    |   T    |
| **C2: Cliente iscritto**                   | **–**  |   T    | **–**  |   F    | **–**  |   T    | **–**  |   F    |
| **C3: Ordine maggiore o uguale a 100 €**   |   T    |   F    |   F    |   F    |   T    |   F    |   F    |   F    |
| **C4: Fuori zona**                         |   F    |   F    |   F    |   F    |   T    |   T    |   T    |   T    |
| **A1: Spedizione gratuita**                |   X    |   X    |        |        |   X    |   X    |        |        |
| **A2: Spedizione 5 €**                  |        |        |   X    |   X    |        |        |   X    |   X    |
| **A3: Supplemento 10 €**                |        |        |        |        |   X    |   X    |   X    |   X    |

Per raggiungere il 100% di copertura della tabella delle decisioni, sono necessari solo 8 Tests, una per ogni colonna.

Un esempio di Test Suite è la seguente:

TC1:
- Ordine = 100 €
- Cliente iscritto: True
- Cliente fuori zona: False
- Output atteso: la spedizione è gratuita
TC2:
- Ordine = 50 €
- Cliente iscritto: True
- Cliente fuori zona: False
- Output atteso: la spedizione è gratuita
TC3:
- Ordine = 49 €
- Cliente iscritto: False
- Cliente fuori zona: False
- Output atteso: la spedizione costa 5 €
TC4:
- Ordine = 50 €
- Cliente iscritto: False
- Cliente fuori zona: False
- Output atteso: la spedizione costa 5 €
TC5:
- Ordine = 100 €
- Cliente iscritto: False
- Cliente fuori zona: True
- Output atteso: la spedizione è gratuita, ma viene applicato un supplemento di 10 € al prodotto
TC6:
- Ordine = 50 €
- Cliente iscritto: True
- Cliente fuori zona: True
- Output atteso: la spedizione è gratuita, ma viene applicato un supplemento di 10 € al prodotto
TC7:
- Ordine = 49 €
- Cliente iscritto: False
- Cliente fuori zona: True
- Output atteso: la spedizione costa 5 € e viene applicato un supplemento di 10 € al prodotto
TC8:
- Ordine = 50 €
- Cliente iscritto: False
- Cliente fuori zona: True
- Output atteso: la spedizione costa 5 € e viene applicato un supplemento di 10 € al prodotto

Di seguito la tracciabilità tra Test Case e condizione:

| Condizioni / Azioni / Test Case            | **R1**  | **R2**  | **R3**  | **R4**  | **R5**  | **R6**  | **R7**  | **R8**  |
| :----------------------------------------- | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: |
| **C1: Ordine maggiore o uguale a 50 €** |    T    |    T    |    F    |    T    |    T    |    T    |    F    |    T    |
| **C2: Cliente iscritto**                   |  **–**  |    T    |  **–**  |    F    |  **–**  |    T    |  **–**  |    F    |
| **C3: Ordine maggiore o uguale a 100 €**   |    T    |    F    |    F    |    F    |    T    |    F    |    F    |    F    |
| **C4: Fuori zona**                         |    F    |    F    |    F    |    F    |    T    |    T    |    T    |    T    |
| **A1: Spedizione gratuita**                |    X    |    X    |         |         |    X    |    X    |         |         |
| **A2: Spedizione 5 €**                  |         |         |    X    |    X    |         |         |    X    |    X    |
| **A3: Supplemento 10 €**                |         |         |         |         |    X    |    X    |    X    |    X    |
| **Test Case**                              | **TC1** | **TC2** | **TC3** | **TC4** | **TC5** | **TC6** | **TC7** | **TC8** |

**2 - Tabella Extended-Entry**
DI seguito viene riportato un esercizio su una tabella Extended-Entry. Lo scenario è il seguente: un sistema help desk che assegna i ticket e definisce il *Service Level Agreement (SLA)*: è il tempo massimo entro cui il ticket deve essere preso in carico/risolto.

Regole logiche:
- Se il tecnico non è disponibile, allora il ticket rimane sospeso con SLA "Nessuna"
- Se il tecnico è disponibile:
	- Se il cliente è "Standard":
		- Se la priorità del ticket è "Bassa", la gestione del ticket è "Automatica" e il livello SLA è "48h".
		- Se la priorità del ticket è "Media", la gestione del ticket è "Manuale" e il livello SLA è "24h".
		- Se la priorità del ticket è "Alta", la gestione del ticket è "Escalation" e il livello SLA è "4h".
	- Se il cliente è "Premium":
		- Se la priorità del ticket è "Bassa", la gestione del ticket è "Automatica" e il livello SLA è "24h".
			- Se la priorità del ticket è "Media", la gestione del ticket è "Manuale" e il livello SLA è "4h".
			- Se la priorità del ticket è "Alta", la gestione del ticket è "Escalation" e il livello SLA è "4h".

Si identificano di seguito le condizioni e azioni:

**Condizioni**
- C1 - Priorità: Bassa, Media, Alta.
- C2 - Tipo cliente: Standard, Premium.
- C3 - Tecnico disponibile: Si, No.

**Azioni**
- A1 - Gestione ticket: Automatica, Manuale, Escalation, Sospeso.
- A2 - SLA: 48h, 24h, 4h, Nessuno.

Di seguito la tabella delle decisioni (grezza):


| Condizioni / Azioni      | R1         | R2       | R3         | R4       | R5       | R6       | R7         | R8      | R9         | R10     | R11     | R12     |
| ------------------------ | ---------- | -------- | ---------- | -------- | -------- | -------- | ---------- | ------- | ---------- | ------- | ------- | ------- |
| C1 - Priorità            | Bassa      | Media    | Alta       | Bassa    | Media    | Alta     | Bassa      | Media   | Alta       | Bassa   | Media   | Alta    |
| C2 - Tipo cliente        | Standard   | Standard | Standard   | Standard | Standard | Standard | Premium    | Premium | Premium    | Premium | Premium | Premium |
| C3 - Tecnico disponibile | T          | T        | T          | F        | F        | F        | T          | T       | T          | F       | F       | F       |
| A1 - Gestione ticket     | Automatico | Manuale  | Escalation | Sospeso  | Sospeso  | Sospeso  | Automatico | Manuale | Escalation | Sospeso | Sospeso | Sospeso |
| A2 - SLA                 | 48h        | 24h      | 4h         | Nessuno  | Nessuno  | Nessuno  | 24h        | 4h      | 4h         | Nessuno | Nessuno | Nessuno |

Notiamo che se il tecnico non è disponibile, il ticket è sospeso e non viene applicata la SLA per qualunque tipo di cliente o priorità. La tabella può essere semplificata come mostrato:

| Condizioni / Azioni      | R1         | R2       | R3         | R4         | R5      | R6         | R7      |
| ------------------------ | ---------- | -------- | ---------- | ---------- | ------- | ---------- | ------- |
| C1 - Priorità            | Bassa      | Media    | Alta       | Bassa      | Media   | Alta       | -       |
| C2 - Tipo cliente        | Standard   | Standard | Standard   | Premium    | Premium | Premium    | -       |
| C3 - Tecnico disponibile | T          | T        | T          | T          | T       | T          | F       |
| A1 - Gestione ticket     | Automatico | Manuale  | Escalation | Automatico | Manuale | Escalation | Sospeso |
| A2 - SLA                 | 48h        | 24h      | 4h         | 24h        | 4h      | 4h         | Nessuno |

Mettiamo a confronto gli scenari R3 e R6, i quali producono le stesse identiche azioni:

| Condizioni / Azioni      | R3              | R6             |
| ------------------------ | --------------- | -------------- |
| C1 - Priorità            | Alta            | Alta           |
| C2 - Tipo cliente        | <u>Standard</u> | <u>Premium</u> |
| C3 - Tecnico disponibile | T               | T              |
| A1 - Gestione ticket     | Escalation      | Escalation     |
| A2 - SLA                 | 4h              | 4h             |

R3 e R6 differiscono solo per il tipo cliente. La tabella può essere ulteriormente minimizzata come mostrato:

| Condizioni / Azioni      | R1         | R2       | R3         | R4         | R5      | R6      |
| ------------------------ | ---------- | -------- | ---------- | ---------- | ------- | ------- |
| C1 - Priorità            | Bassa      | Media    | Alta       | Bassa      | Media   | -       |
| C2 - Tipo cliente        | Standard   | Standard | -          | Premium    | Premium | -       |
| C3 - Tecnico disponibile | T          | T        | T          | T          | T       | F       |
| A1 - Gestione ticket     | Automatico | Manuale  | Escalation | Automatico | Manuale | Sospeso |
| A2 - SLA                 | 48h        | 24h      | 4h         | 24h        | 4h      | Nessuno |

Per ottenere una copertura del 100% è necessario esercitare, almeno una volta, tutte le colonne. Di seguito una possibile Test Suite:

TC1:
- Priorità: Bassa.
- Tipo cliente: Standard.
- Tecnico disponibile: Si.
- Output atteso: Gestione ticket automatico e SLA 48h.
TC2:
- Priorità: Media.
- Tipo cliente: Standard.
- Tecnico disponibile: Si.
- Output atteso: Gestione ticket manuale e SLA 24h.
TC3:
- Priorità: Alta.
- Tipo cliente: Premium.
- Tecnico disponibile: Si.
- Output atteso: Gestione ticket Escalation e SLA 4h.
TC4:
- Priorità: Bassa.
- Tipo cliente: Premium.
- Tecnico disponibile: Si.
- Output atteso: Gestione ticket automatica e SLA 24h.
TC5:
- Priorità: Media.
- Tipo cliente: Premium.
- Tecnico disponibile: Si.
- Output atteso: Gestione ticket manuale e SLA 4h.
TC6:
- Priorità: Media.
- Tipo cliente: Premium.
- Tecnico disponibile: No.
- Output atteso: Ticket sospeso e nessuna SLA applicata.

Infine, la mappatura Test-Case vs tabella delle decisioni:

| Condizioni / Azioni      | R1         | R2       | R3         | R4         | R5      | R6      |
| ------------------------ | ---------- | -------- | ---------- | ---------- | ------- | ------- |
| C1 - Priorità            | Bassa      | Media    | Alta       | Bassa      | Media   | -       |
| C2 - Tipo cliente        | Standard   | Standard | -          | Premium    | Premium | -       |
| C3 - Tecnico disponibile | T          | T        | T          | T          | T       | F       |
| A1 - Gestione ticket     | Automatico | Manuale  | Escalation | Automatico | Manuale | Sospeso |
| A2 - SLA                 | 48h        | 24h      | 4h         | 24h        | 4h      | Nessuna |
| Test Case                | TC1        | TC2      | TC3        | TC4        | TC5     | TC6     |

### Testing delle transizioni di stato

**Stato del Software**
Uno stato è una condizione o situazione stabile in cui si trova un sistema Software in un dato momento determinata dai valori delle sue variabili, dalla memoria, dalle risorse allocate e dal conTesto di esecuzione.
Lo stato rappresenta la posizione del sistema nel suo ciclo di vita e influenza come reagirà agli eventi successivi.

**Transizione di stato**
Una transizione di stato è il passaggio da uno stato di partenza a uno stato di destinazione innescato da un evento, che può essere qualificato da una *guard condition* e può produrre un'azione.

La sintassi comune è:
	*evento (guard condition) / azione*

**Transizioni valide e invalide**
Una transizione valida è un passaggio consentito dalla specifica del sistema, mentre transizione invalida è un passaggio non consentito dalla specifica, cioè un evento che non dovrebbe causare alcun cambio di stato in quello stato.
Testare le transizioni invalide verifica che il sistema rifiuti correttamente eventi non ammessi (Testing di robustezza).

**Diagramma delle transizioni**
Un diagramma delle transizioni (*State Diagram*) è un modello grafico che descrive il comportamento di un sistema mostrando i suoi stati possibili (rappresentati come nodi/ovali), le transizioni valide tra stati (rappresentate come frecce orientate).
Una transizione è iniziata da un evento, eventualmente qualificato da una guard condition; le transizioni sono assunte istantanee e talvolta possono causare un'azione nel Software; le guard conditions e azioni possono essere omesse se non esistono o sono irrilevanti per il Tester;
il diagramma mostra solo le transizioni valide mentre le transizioni invalide non sono rappresentate esplicitamente.

**Tabella delle transizioni**
Un tabella delle transizioni (*State Table*) è un modello equivalente al diagramma delle transizioni, ma in forma tabellare.
È particolarmente utile perché, a differenza del diagramma, mostra esplicitamente anche le transizioni invalide.

Una tipica tabella delle decisioni presenta questa struttura:
- Le righe rappresentano gli stati del sistema. Ogni riga è uno stato.
- Le colonne rappresentano gli eventi (insieme alle guard conditions, se esistono). Ogni colonna è un evento.
- Le celle sono le transizioni che contengono lo stato di destinazione e le azioni risultanti (se definite). Ogni cella è una transizione che contiene lo stato e azione risultante. Le celle vuote sono le transizioni invalide, gli eventi non ammessi in quello stato).

**Realizzazione di una tabella delle transizioni**
Per realizzare una tabella delle transizioni si possono eseguire i seguenti passaggi:
1. Identificare gli stati del sistema e disporli come righe.
2. Identificare gli eventi rilevanti con eventuali guard conditions e disporli come colonne.
3. Compilare ogni cella incrociando stato di partenza ed evento:
    - Se l'evento è ammesso in quello stato, inserire stato di destinazione e azione (se prevista).
    - Se l'evento non è ammesso, lasciare la cella vuota (transizione invalida).
4. Verificare la coerenza con il diagramma degli stati (se disponibile). Ogni freccia del diagramma deve corrispondere a una cella non vuota, e viceversa.

**Elementi di copertura nel Testing delle transizioni di stato**
I principali elementi di copertura nel Testing delle transizioni di stato sono 3:
- <u>Copertura di tutti gli stati</u>: l'elemento di copertura è lo stato. La copertura si misura come il rapporto tra gli stati esercitati e il numero totale di stati.
- <u>Copertura delle transizioni valide</u>: l'elemento di copertura è la transizione valida. La copertura si misura come il rapporto tra le transizioni valide esercitate e il numero totale di transizioni valide possibili.
- <u>Copertura di tutte le transizioni</u>: l'elemento di copertura è la transizione, valida o invalida. La copertura si misura come il rapporto tra le transizioni valide e invalide esercitate e il numero totale di transizioni di stato.

La copertura di tutti gli stati è più debole di quella delle transizioni valide in quanto non implica la copertura delle transizioni valide, mentre il viceversa è vero: la copertura completa delle transizioni valide garantisce la copertura completa di tutti gli stati.
La copertura completa di tutte le transizioni, valide e invalide, garantisce entrambe le precedenti ed è raccomandata come requisito minimo per Software Mission-Critical e Safety-Critical.

#### Esempi di Testing delle transizioni di stato

**1 - Transizioni di uno sportello automatico (no guard conditions)**
Il Software di uno sportello automatico può essere in 3 stati: "Chiuso", "Aperto" o "Bloccato". Gli eventi trigger sono: "apri", "chiudi", "ostruisci", "sblocca".

Le azioni associate a ogni evento sono riportate di seguito:
- apri: motoreAvanti.
- chiudi: motoreIndietro.
- ostruisci: inversione.
- sblocca: reset.

Le transizioni valide sono riportate di seguito (le azioni sono indicate dopo `/`):
- Chiuso --apri / motoreAvanti $\to$ Aperto.
- Aperto --chiudi / motoreIndietro $\to$ Chiuso.
- Aperto --ostruisci / inversione $\to$ Bloccato.
- Bloccato --sblocca / reset $\to$ Chiuso.

**Diagramma delle transizioni di stato**
Il diagramma delle transizioni di stato dello sportello automatico è riportato di seguito:

```mermaid
stateDiagram-v2
    [*] --> Chiuso
    Chiuso --> Aperto: apri / motoreAvanti
    Aperto --> Chiuso: chiudi / motoreIndietro
    Aperto --> Bloccato: ostruisci / inversione
    Bloccato --> Chiuso: sblocca / reset
```

Il diagramma mostra solo le transizioni valide. Le transizioni invalide non compaiono.

**Tabella delle transizioni di stato**
La tabella delle transizioni di stato dello sportello è riportata di seguito:

| Stato \ Evento | apri                  | chiudi                  | ostruisci             | sblocca        |
| -------------- | --------------------- | ----------------------- | --------------------- | -------------- |
| **Chiuso**     | Aperto / motoreAvanti |                         |                       |                |
| **Aperto**     |                       | Chiuso / motoreIndietro | Bloccato / inversione |                |
| **Bloccato**   |                       |                         |                       | Chiuso / reset |

Le righe sono gli stati, le colonne gli eventi. Ogni cella contiene stato di destinazione / azione.
Le celle vuote rappresentano transizioni invalide (vantaggio rispetto al diagramma degli stati per il Testing).

**Testing della tabella delle transizioni**
Di seguito si riportato 3 Test Suites  per ogni criterio di copertura della tabella delle transizioni:

**1 - Copertura degli stati**
Il criterio di copertura degli stati chiede di esercitare almeno una volta tutti gli stati. Per questo è sufficiente un solo Test case che esegue un ciclo completo.

TC1:
	1. Dallo stato "Chiuso", eseguire il trigger "apri".
		- Azione attesa: "motoreAvanti".
		- Stato di destinazione atteso: "Aperto".
	2. Dallo stato "Aperto", eseguire il trigger "ostruisci".
		- Azione attesa: "inversione".
		- Stato di destinazione atteso: "Bloccato".
	3. Dallo stato "Bloccato", eseguire il trigger "sblocca".
		- Azione attesa: "reset".
		- Stato di destinazione atteso: "Chiuso".

**2 - Copertura delle transizioni valide**
Il criterio di copertura delle transizioni valide chiede di esercitare almeno una volta tutte le transizioni valide. Per questo occorrono 2 Test Cases.

TC1:
	1. Dallo stato "Chiuso", eseguire il trigger "apri".
		- Azione attesa: "motoreAvanti".
		- Stato di destinazione atteso: "Aperto".
	2. Dallo stato "Aperto", eseguire il trigger "chiudi".
		- Azione attesa: "motoreIndietro".
		- Stato di destinazione atteso: "Chiuso".

TC2:
	1. Dallo stato "Chiuso", eseguire "apri".
	    - Azione attesa: "motoreAvanti".
	    - Stato di destinazione atteso: "Aperto".
	2. Dallo stato "Aperto", eseguire "ostruisci".
	    - Azione attesa: "inversione".
	    - Stato di destinazione atteso: "Bloccato".
	3. Dallo stato "Bloccato", eseguire "sblocca".
	    - Azione attesa: "reset".
	    - Stato di destinazione atteso: "Chiuso".

**3 - Copertura di tutte le transizioni**
Il criterio di copertura di tutte le transizioni chiede di esercitare almeno una volta tutte le transizioni valide e forzare quelle invalide. Per questo occorrono 10 Test Cases: 2 per le transizioni valide e 8 per quelle invalide.

**Transizioni valide**
TC1:
	1. Dallo stato "Chiuso", eseguire il trigger "apri".
		- Azione attesa: "motoreAvanti".
		- Stato di destinazione atteso: "Aperto".
	2. Dallo stato "Aperto", eseguire il trigger "chiudi".
		- Azione attesa: "motoreIndietro".
		- Stato di destinazione atteso: "Chiuso".

TC2:
	1. Dallo stato "Chiuso", eseguire "apri".
	    - Azione attesa: "motoreAvanti".
	    - Stato di destinazione atteso: "Aperto".
	2. Dallo stato "Aperto", eseguire "ostruisci".
	    - Azione attesa: "inversione".
	    - Stato di destinazione atteso: "Bloccato".
	3. Dallo stato "Bloccato", eseguire "sblocca".
	    - Azione attesa: "reset".
	    - Stato di destinazione atteso: "Chiuso".

**Transizioni invalide**
TC3:
1. Dallo stato "Chiuso", eseguire il trigger "apri".
    - Azione attesa: "motoreAvanti".
    - Stato di destinazione atteso: "Aperto".
2. Dallo stato "Aperto", eseguire il trigger "apri".
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Aperto".

TC4:
1. Dallo stato "Chiuso", eseguire il trigger "apri".
    - Azione attesa: "motoreAvanti".
    - Stato di destinazione atteso: "Aperto".
2. Dallo stato "Aperto", eseguire il trigger "sblocca".
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Aperto".

TC5:
1. Dallo stato "Chiuso", eseguire il trigger "chiudi".
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Chiuso".

TC6:
1. Dallo stato "Chiuso", eseguire il trigger "ostruisci".
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Chiuso".

TC7:
1. Dallo stato "Chiuso", eseguire il trigger "sblocca".
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Chiuso".

TC8:
1. Dallo stato "Chiuso", eseguire il trigger "apri".
    - Azione attesa: "motoreAvanti".
    - Stato di destinazione atteso: "Aperto".
2. Dallo stato "Aperto", eseguire il trigger "ostruisci".
    - Azione attesa: "inversione".
    - Stato di destinazione atteso: "Bloccato".
3. Dallo stato "Bloccato", eseguire il trigger "apri".
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Bloccato".

TC9:
1. Dallo stato "Chiuso", eseguire il trigger "apri".
    - Azione attesa: "motoreAvanti".
    - Stato di destinazione atteso: "Aperto".
2. Dallo stato "Aperto", eseguire il trigger "ostruisci".
    - Azione attesa: "inversione".
    - Stato di destinazione atteso: "Bloccato".
3. Dallo stato "Bloccato", eseguire il trigger "chiudi".
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Bloccato".

TC10:
1. Dallo stato "Chiuso", eseguire il trigger "apri".
    - Azione attesa: "motoreAvanti".
    - Stato di destinazione atteso: "Aperto".
2. Dallo stato "Aperto", eseguire il trigger "ostruisci".
    - Azione attesa: "inversione".
    - Stato di destinazione atteso: "Bloccato".
3. Dallo stato "Bloccato", eseguire il trigger "ostruisci".
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Bloccato".

**2 - Transizioni per l'accesso a un'area riservata (con guard conditions)**
Un Software permette l'accesso a un'area riservata quando l'utente esegue correttamente il login. Di seguito le informazioni sugli stati:

**Stati:**
- "NonAutenticato" (N).
- "Autenticato" (A).

**Eventi:**
- "login".
- "logout".

**Guard conditions su login:**
- "pwdOk": password corretta.
- "!pwdOk": password errata.

**Azioni:**
- "mostraHome" dopo login riuscito.
- "mostraErrore" dopo login fallito.
- "pulisciSessione" dopo logout.

**Transizioni valide**:
1. N --login pwdOk / mostraHome $\to$ A.
2. N --login !pwdOk / mostraErrore $\to$ N (*self-loop*).
3. A --logout / pulisciSessione $\to$ N.

Il diagramma degli stati è di seguito riportato:

```mermaid
stateDiagram-v2
    [*] --> NonAutenticato
    NonAutenticato --> Autenticato: login [pwdOk] / mostraHome
    NonAutenticato --> NonAutenticato: login [!pwdOk] / mostraErrore
    Autenticato --> NonAutenticato: logout / pulisciSessione
```

La tabella delle transizioni è di seguito riportata:

| Stato \ Evento         | login pwdOk              | login !pwdOk                  | logout                           |
| ---------------------- | ------------------------ | ----------------------------- | -------------------------------- |
| **NonAutenticato (N)** | Autenticato / mostraHome | NonAutenticato / mostraErrore |                                  |
| **Autenticato (A)**    |                          |                               | NonAutenticato / pulisciSessione |

**Testing della tabella delle transizioni**

**Copertura degli stati**

TC1:
- Dallo stato "NonAutenticato" eseguire il login correttamente.
	- Azione attesa: "mostraHome".
	- Stato di destinazione atteso: "Autenticato".

**Copertura delle transizioni valide**

TC1:
1. Dallo stato "NonAutenticato" eseguire il login correttamente.
	- Azione attesa: "mostraHome".
	- Stato di destinazione atteso: "Autenticato".
2. Dallo stato "Autenticato" eseguire il logout correttamente
	- Azione attesa: "pulisciSessione".
	- Stato di destinazione atteso: "NonAutenticato".
3. Dallo stato "NonAutenticato" eseguire il login inserendo una password errata.
	- Azione attesa: "mostraErrore".
	- Stato di destinazione atteso: "NonAutenticato".

**Copertura di tutte le transizioni**

TC1:
1. Dallo stato "NonAutenticato" eseguire il login correttamente.
    - Azione attesa: "mostraHome".
    - Stato di destinazione atteso: "Autenticato".
2. Dallo stato "Autenticato" eseguire il logout correttamente
    - Azione attesa: "pulisciSessione".
    - Stato di destinazione atteso: "NonAutenticato".
3. Dallo stato "NonAutenticato" eseguire il login inserendo una password errata.
    - Azione attesa: "mostraErrore".
    - Stato di destinazione atteso: "NonAutenticato".

**Transizioni invalide**

TC2:
1. Dallo stato "NonAutenticato" eseguire il logout.
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "NonAutenticato".

TC3:
1. Dallo stato "NonAutenticato" eseguire il login correttamente
    - Azione attesa: "mostraHome".
    - Stato di destinazione atteso: "Autenticato".
2. Dallo stato "Autenticato" eseguire il login correttamente
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Autenticato".

TC4:
1. Dallo stato "NonAutenticato" eseguire il login correttamente
    - Azione attesa: "mostraHome".
    - Stato di destinazione atteso: "Autenticato".
2. Dallo stato "Autenticato" eseguire il login inserendo una password errata.
    - Azione attesa: nessuna.
    - Stato di destinazione atteso: "Autenticato".

---

## Tecniche white-box

### Testing delle istruzioni

**Istruzione di codice**
Un'istruzione è l'unità elementare di esecuzione di un programma: una singola riga o comando di codice che il processore o l'interprete esegue.
Esempi di istruzione includono un'assegnazione di una variabile, una chiamata a una funzione, un'istruzione di *return* o un incremento di una variabile.
Non tutte le righe di codice sono istruzioni eseguibili: dichiarazioni di variabili puramente descrittive, commenti, direttive al preprocessore, righe vuote, firme di funzioni senza corpo... non contano come istruzioni eseguibili.

**Esempio di codice**
Si consideri il seguente codice scritto in linguaggio C. Analizziamolo per individuare le sue istruzioni eseguibili:

```c
#include <stdio.h>

int max(int a, int b) { // Restituisce il massimo tra 2 interi
    int m;
    if (a > b) {
        m = a;
    } else {
        m = b;
    }
    return m;
}

int main(void) {
    int x;
    int y;
    int z;
    x = 3;
    y = 5;
    z = max(x, y);
    printf("%d\n", z);
    return 0;
}
```

Le istruzioni eseguibili sono individuate nella tabella seguente.

| Istruzione           | Tipo                                | Note                                                        |
| -------------------- | ----------------------------------- | ----------------------------------------------------------- |
| *if (a > b)*         | Controllo                           | Valuta la condizione                                        |
| *m = a;*             | Assegnazione                        | Ramo vero                                                   |
| *m = b;*             | Assegnazione                        | Ramo falso                                                  |
| *return m;*          | Ritorno                             | Restituisce il valore massimo tra *a* e *b*                 |
| *x = 3;*<br>*y = 5;* | Assegnazione                        | *x* e *y* valgono rispettivamente 3 e 5                     |
| *z = max(x, y);*     | Assegnazione e chiamata di funzione | Invoca *max()*                                              |
| *printf("%d\n", z);* | Chiamata di funzione                | Invoca *printf()*                                           |
| *return 0;*          | Ritorno                             | Restituito dal *main()*, fine dell'esecuzione del programma |
Non tutte le istruzioni contenute all'interno del codice sono istruzioni eseguibili.
Di seguito le istruzioni NON eseguibili nella tabella seguente.

| Elemento                                                                                    | Tipo                                 | Note                                                                      |
| ------------------------------------------------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| *# include <stdio.h>*                                                                       | Direttiva al preprocessore           | Risolta in fase di pre-processing, non genera codice eseguibile a runtime |
| *int max(int a, int b)*                                                                     | Intestazione di funzione             | Dichiarazione della firma; non produce azione a runtime                   |
| *int m;*<br>*int x;*<br>*int y;*<br>*int z;*                                                | Dichiarazione senza inizializzazione | Alloca la variabile ma non esegue un’azione osservabile                   |
| *{ ... }* (apertura e chiusura corpo *max*)<br>*{ ... }* (apertura e chiusura corpo *main*) | Delimitatore di blocco               | Struttura sintattica, nessuna esecuzione                                  |
| *} else {*                                                                                  | Delimitatore + parola chiave         | *else* è parte della struttura dell’*if*, non un’istruzione a sé          |
| *int main(void)*                                                                            | Intestazione di funzione             | Firma della funzione, non eseguibile                                      |
| righe vuote                                                                                 | Spaziatura                           | Nessun contenuto                                                          |
| *// Restituisce il massimo tra 2 interi*                                                    | Commento                             | Ignorati dal compilatore                                                  |

Alcuni tools di analisi statica del codice conteggiano le dichiarazioni con inizializzazione come istruzioni, mentre altri no.
Per questo è buona norma nel Testing delle istruzioni definire esplicitamente cosa si considera “istruzione eseguibile”.

**Elemento di copertura nel Testing delle istruzioni**
Nel Testing delle istruzioni, l'elemento di copertura è la singola istruzione eseguibile.
La copertura si misura come il rapporto tra il numero di istruzioni eseguite e il numero totale di istruzioni eseguibili all'interno del programma sotto Test.
Per raggiungere una copertura del 100% è necessario eseguire almeno una volta tutte le istruzioni del programma.

**Limiti del Testing delle istruzioni**
Il Testing delle istruzioni presenta 3 limiti teorici notevoli da sottolineare:

1. <u>Ottenere una copertura del 100% delle istruzioni non significa necessariamente rilevare tutti i difetti del codice</u>. Eseguire un'istruzione contenente un difetto può causare un failure, ma non è detto: difetti dipendenti dai dati possono non manifestarsi.
		Esempio classico: una divisione per zero fallisce solo quando il denominatore vale zero; se i Test cases non usano mai zero, il difetto resta latente pur con copertura 100%.
2. <u>Ottenere una copertura del 100% delle istruzioni non significa Testare tutta la logica decisionale</u>. Infatti, la copertura delle istruzioni non garantisce di aver esercitato tutti i rami delle decisioni.
3. <u>La copertura delle istruzioni è relativamente debole rispetto ad altri criteri strutturali</u>: è semplice da misurare e utile come base, ma non basta da sola per Software Safety-Critical.

#### Esempi di Testing delle istruzioni
Consideriamo il seguente codice in linguaggio C evidenziando le istruzioni contenute al suo interno:

```c
#include <stdio.h>

int max(int a, int b) {
    int m;
    if (a > b) { // I1
        m = a; // I2
    } else {
        m = b; // I3
    }
    return m; // I4
}

int main(void) {
    int x;
    int y;
    int z;
    scanf("%d", &x); // I5
    scanf("%d", &y); // I6
    z = max(x, y); // I7
    printf("%d\n", z); // I8
    return 0; // I9
}
```

L'insieme delle istruzioni eseguibili è riportato nella tabella seguente:

| N.  | Istruzione           | Note                 |
| --- | -------------------- | -------------------- |
| I1  | *if (a > b)*         | decisione in max     |
| I2  | *m = a;*             | ramo vero            |
| I3  | *m = b;*             | ramo falso           |
| I4  | *return m;*          | ritorno da max       |
| I5  | *scanf("%d", &x);*   | lettura di x         |
| I6  | *scanf("%d", &y);*   | lettura di y         |
| I7  | *z = max(x, y);*     | chiamata a max       |
| I8  | *printf("%d\n", z);* | stampa del risultato |
| I9  | *return 0;*          | ritorno da main      |
Nel Testing delle istruzioni, l'obiettivo è quello di esercitare tutte le istruzioni almeno una volta. Il Software Tester può eseguire 2 Unit Tests per coprirle tutte.
Un esempio di Test Suite è riportato di eseguito:

TC1:
- Input:
	- x = 3.
	- y = 5.
- Output atteso: 5.
Istruzioni coperte: I1, I3, I4, I5, I6, I7, I8, I9.
Istruzioni non coperte: I2.

TC2:
- Input:
	- x = 5.
	- y = 3.
- Output atteso: 5.
Istruzioni coperte: I1, I2, I4, I5, I6, I7, I8, I9.
Istruzioni non coperte: I3.

Sommariamente la Test Suite copre tutte le istruzioni, raggiungendo cosi 100% di copertura delle istruzioni, come mostrato nella tabella seguente.

| Istruzione              | TC1 | TC2 | Coperta totale |
| ----------------------- | :-: | :-: | :------------: |
| I1 *if (a > b)*         |  T  |  T  |       T        |
| I2 *m = a;*             |  F  |  T  |       T        |
| I3 *m = b;*             |  T  |  F  |       T        |
| I4 *return m;*          |  T  |  T  |       T        |
| I5 *scanf("%d", &x);*   |  T  |  T  |       T        |
| I6 *scanf("%d", &y);*   |  T  |  T  |       T        |
| I7 *z = max(x, y);*     |  T  |  T  |       T        |
| I8 *printf("%d\n", z);* |  T  |  T  |       T        |
| I9 *return 0;*          |  T  |  T  |       T        |

**Variante dell'esercizio: limite del Testing delle istruzioni per difetti dipendenti dai dati**
Resta valido il limite teorico: il 100% di copertura delle istruzioni non garantisce il rilevamento di difetti dipendenti dai dati né la copertura di tutte le combinazioni decisionali.
Si consideri infatti la stessa funzionalità precedente di *max()* ma implementata in questo modo:

```c
int max(int a, int b) {
    int m;
    if (a > b) {
        m = a;
    } else if (a < b) { // manca il caso a == b
        m = b;
    }
    return m; // se a == b, m non è inizializzata!
}
```

In questa implementazione, con "x = y" per gli input, nessun ramo logico assegna ad *m* un valore.
"return m" restituisce un valore indefinito (undefined behavior in C).
Il difetto si manifesta solo quando i valori di input *x* e *y* coincidono.

La Test Suite precedente non è in grado di rilevare il difetto nel codice, che quindi rimane latente. E' necessario aggiungere un ulteriore Test Case con i valori di input uguali tra loro per rilevarlo.
Inoltre, l'aggiunta di un altro Test Case TC3 non aumenta la copertura delle istruzioni perché solo TC1 e TC2 insieme garantiscono copertura al 100%.

#### Tecniche specifiche per difetti dipendenti dai dati
TC3 è un Test specifico per rilevare difetti che dipendono dagli input.
Alcune tecniche specifiche per individuare difetti dipendenti dai dati sono elencate di seguito.

- <u>Analisi dei valori limite (Boundary Value Analysis) e Testing di robustezza (Robustness Testing)</u>: valori limite, valori fuori range, zero, valori uguali. Queste sono tecniche che vengono dal *black-box Testing*.
- <u>Testing di valori speciali / edge cases</u>: zero, valori negativi, *NULL*, stringa vuota, overflow, uguaglianza.
- <u>Fault injection / Mutation Testing</u>: si introducono difetti artificiali come togliere un ramo, cambiare ">" in ">="... e si verifica se la Test Suite li rileva. È una tecnica di valutazione dell’efficacia dei Test Cases, non di generazione: se una mutazione che rompe il caso "a == b" non viene uccisa, la Test Suite è debole.
- <u>Property-Based Testing</u>: si definiscono proprietà come "max(a, b) ≥ a" e "max(a, b) ≥ b" e "max(a, a) == a"... e si generano inputs casuali, inclusi valori uguali, per cercare controesempi.

### Testing dei rami

**Rami del codice**
Un ramo è un esito possibile di una decisione. Ogni punto di decisione nel codice, tipicamente un "if", "else if", "switch", operatore ternario, ciclo "while"/"for",... genera almeno due rami: il ramo True e il ramo False ("else", o uscita dal ciclo iterativo).

**Grafo del flusso di controllo**
Un grafo del flusso di controllo è un diagramma del flusso di esecuzione di un programma o di una funzione. È composto da nodi che rappresentano i blocchi basici, cioè sequenze di istruzioni eseguite in modo consecutivo senza diramazioni (un blocco ha un solo ingresso e una sola uscita, salvo il primo e l’ultimo); archi orientati che rappresentano il trasferimento di controllo tra blocchi (un arco da A a B significa: dopo aver eseguito A, si può passare a B).

Un ramo è un arco nel grafo del flusso di controllo che parte da un nodo di decisione.
Attenzione a non confondere:
- <u>Decisione</u>: il punto in cui si valuta una condizione (`if (a > b)`);
- <u>Ramo</u>: ciascuno dei percorsi che la decisione può prendere (vero/falso);
- <u>Istruzione</u>: un’azione elementare eseguita lungo un ramo.

Un grafo del flusso di controllo è molto importante in quanto rende visibili decisioni e rami; permette di calcolare la copertura delle istruzioni, dei rami, delle condizioni e dei cammini; aiuta a individuare cammini non raggiungibili e codice morto;

Un grafo del flusso di controllo può essere costruito anche su pseudocodice o logica di alto livello prima che il codice sia eseguibile

**Costruzione di un grafo**
Per realizzare un grafo del flusso di controllo, si possono eseguire i seguenti passaggi:

1. Si suddivide il codice in blocchi basici:
    - Un blocco inizia dopo un’etichetta, dopo una decisione, dopo un punto di ingresso di un ramo;
    - Un blocco termina prima di una decisione, di un salto, di un ritorno o di un punto di uscita.
2. Si collegano i blocchi con archi che seguono il flusso di controllo (inclusi veri/falsi delle decisioni, cicli, salti).
3. Si aggiungono un nodo *Entry* e un nodo *Exit* per uniformare la rappresentazione.

**Esempio di costruzione di un grafo del flusso di controllo**
Si consideri il seguente codice in linguaggio C:

```c
#include <stdio.h>

int max(int a, int b) {
    int m;
    if (a > b) { // D1
        m = a; // ramo vero di D1
    } else {
        m = b; // ramo falso di D1
    }
    return m;
}

int main(void) {
    int x, y, z;
    scanf("%d", &x);
    scanf("%d", &y);
    if (x < 0 || y < 0) { // D2
        printf("negativo\n"); // ramo vero di D2
    } else {
        z = max(x, y); // ramo falso di D2
        printf("%d\n", z); // ramo falso di D2
    }
    return 0;
}
```

Per realizzare il suo grafo, individuiamo i blocchi basici. Essi sono riportati nella tabella seguente:

| Blocco Programma            | Contenuto                                          |
| --------------------------- | -------------------------------------------------- |
| **B1**                      | Entry di *main()*, *scanf(x)*, *scanf(y)*          |
| **B2**                      | decisione D2: "x < 0 \| y < 0"                     |
| **B3**                      | ramo vero D2: *printf("negativo\n")*               |
| **B4**                      | ramo falso D2: *z = max(x,y)*; *printf("%d\n", z)* |
| **B5**                      | *return 0* di *main()*; Exit                       |
| **Blocco funzione *max()*** | **Contenuto**                                      |
| **M1**                      | *Entry* di *max()*;* int m*;                       |
| **M2**                      | decisione D1: "a > b"                              |
| **M3**                      | ramo vero D1: "m = a"                              |
| **M4**                      | ramo falso D1: "m = b"                             |
| **M5**                      | *return m*; Exit                                   |

Il grafo del programma è di seguito rappresentato:


```mermaid
flowchart TD
    B1["B1: Entry main()<br/>scanf(x), scanf(y)"] --> B2{"B2: (x < 0) || (y < 0)"}
    B2 -->|vero| B3["B3: printf(#quot;negativo#quot;)"]
    B2 -->|falso| B4["B4: z = max(x, y)<br/>printf(z)"]
    B3 --> B5["B5: return 0 / Exit"]
    B4 --> B5

    style B1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style B2 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style B3 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style B4 fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style B5 fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
```


Il grafo della funzione *max()* è di seguito rappresentato:


```mermaid
flowchart TD
    M1["M1: Entry max(a, b)<br/>int m"] --> M2{"M2: (a > b)"}
    M2 -->|vero| M3["M3: m = a"]
    M2 -->|falso| M4["M4: m = b"]
    M3 --> M5["M5: return m / Exit"]
    M4 --> M5

    style M1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style M2 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style M3 fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style M4 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style M5 fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
```


**Elemento di copertura nel Testing dei rami**
L'elemento di copertura nel Testing dei rami è il singolo ramo di codice.
La copertura nel Testing dei rami è misurata come il rapporto tra il numero di rami esercitati e il numero totale di rami presenti nel codice.
Per raggiungere il 100% di copertura, è necessario esercitare tutti i rami del codice almeno una volta.

**Vantaggi del Testing dei rami rispetto al Testing delle istruzioni**
I vantaggi del Testing dei rami rispetto al Testing delle istruzioni sono numerosi ed elencati di seguito.
- <u>E' più forte come criterio</u>: la copertura dei rami implica la copertura delle istruzioni. Se tutti i rami sono esercitati, tutte le istruzioni raggiungibili sono eseguite. Il viceversa non vale: si può avere il 100% delle istruzioni senza coprire tutti i rami.
- <u>Rileva difetti nella logica decisionale, non solo nella presenza delle istruzioni</u>: un ramo mai eseguito può contenere un errore che la sola copertura delle istruzioni non evidenzia come una condizione scritta erroneamente, ramo mancante, azione sbagliata solo in un caso...
- <u>Migliore gestione dei casi limite</u>: obbliga a Testare sia il caso vero sia il caso falso di ogni decisione riducendo i difetti dipendenti dai dati rispetto alla sola copertura delle istruzioni.
- <u>Utile anche in fase statica</u>: può essere applicato a pseudocodice e a modelli a grafo del flusso di controllo, prima che il codice sia eseguibile.

**Limiti del Testing dei rami**
Gli svantaggi del Testing dei rami sono di seguito elencati.
- <u>Non copre tutte le combinazioni di condizioni</u>: la copertura dei rami tratta ogni decisione come un tutto unico. Con condizioni composte come "if (a && b || c)", esercitare vero/falso della decisione non garantisce di aver Testato tutte le combinazioni delle condizioni elementari. Per questo servono criteri più forti.
- <u>Non garantisce la copertura dei cammini</u>: due rami possono essere coperti separatamente ma mai eseguiti nella stessa sequenza; i difetti che emergono solo da specifiche sequenze di decisioni possono sfuggire.
- <u>Difetti dipendenti dai dati non necessariamente rilevati</u>: coprire entrambi i rami non garantisce che tutti i valori limite siano stati provati. Il caso "x == y" può cadere in un ramo già coperto senza che il difetto si manifesti.

#### Esempio di Testing dei rami
Eseguiamo il Testing dei rami per il codice riportato di seguito.

```c
#include <stdio.h>

int max(int a, int b) {
    int m;
    if (a > b) { // D1
        m = a; // ramo vero di D1
    } else {
        m = b; // ramo falso di D1
    }
    return m;
}

int main(void) {
    int x, y, z;
    scanf("%d", &x);
    scanf("%d", &y);
    if (x < 0 || y < 0) { // D2 (condizione composta)
        printf("negativo\n"); // ramo vero di D2
    } else {
        z = max(x, y); // ramo falso di D2
        printf("%d\n", z); // ramo falso di D2
    }
    return 0;
}
```

Riprendendo i grafi di flusso di controllo, si possono unire come mostrato di seguito:

```mermaid
flowchart TD
    subgraph Main ["Funzione main()"]
        B1["B1: Entry main()<br/>scanf(x), scanf(y)"] --> B2{"B2: (x < 0) || (y < 0)"}
        B2 -->|D2: vero| B3["B3: printf(#quot;negativo#quot;)"]
        B2 -->|D2: falso| B4_call["B4a: call max(x, y)"]
        B4_ret["B4b: z = m<br/>printf(z)"] --> B5["B5: return 0 / Exit"]
        B3 --> B5
    end

    subgraph MaxFunc ["Funzione max(a, b)"]
        M1["M1: Entry max(a, b)<br/>int m"] --> M2{"M2: (a > b)"}
        M2 -->|D1: vero| M3["M3: m = a"]
        M2 -->|D1: falso| M4["M4: m = b"]
        M3 --> M5["M5: return m / Exit"]
        M4 --> M5
    end

    %% Collegamenti tra main e max
    B4_call -.->|a = x, b = y| M1
    M5 -.->|ritorna m| B4_ret

    %% Stili Main
    style B1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style B2 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style B3 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style B4_call fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style B4_ret fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style B5 fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95

    %% Stili Max
    style M1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style M2 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style M3 fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style M4 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style M5 fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
```

Una possibile Test Suite che implementa il Testing dei rami è di seguito riportata.

TC1:
- Input:
	- x = -3.
	- y = -5.
- Output atteso: "negativo".

TC2:
- Input:
	- x = 3.
	- y = 5.
- Output atteso: 5.

TC3:
- Input:
	- x = 5.
	- y = 3.
- Output atteso: 5.

La seguente tabella mostra la tracciabilità tra i rami del codice e i Test Cases.

| Ramo                    | TC1 | TC2 | TC3 | Copertura totale |
| ----------------------- | --- | --- | --- | ---------------- |
| D1 vero "a > b"         | N/A | F   | T   | T                |
| D1 falso ("a ≤ b")      | N/A | T   | F   | T                |
| D2 vero "x<0 \|\| y<0"  | T   | F   | F   | T                |
| D2 falso ("x≥0 && y≥0") | F   | T   | T   | T                |

Con questa Test Suite, si raggiunge il 100% della copertura dei rami

#### Copertura delle condizioni
La decisione D2 è una decisione composta: "x < 0 || y < 0".
La copertura dei rami richiede solo che D2 sia vera e falsa, non che siano Testate separatamente tutte le condizioni elementari:

- "x < 0 vera" e "y < 0 falsa".
- "x < 0 falsa" e "y < 0 vera".
- "x < 0 vera" e "y < 0 vera".

TC1 copre D2 vera solo con "x < 0 vera" e "y < 0 vera", ma non Testa i rimanenti 2 casi elementari.
Per coprire anche le singole condizioni servirebbe la copertura delle condizioni.
Nel Testing delle condizioni, l’elemento di copertura è la singola condizione elementare all’interno di una decisione.

Applicando il criterio delle condizioni al codice precedente, si avrebbe la seguente Test Suite:

TC1:
- Input:
	- x = -3.
	- y = -5.
- Output atteso: "negativo".

TC2:
- Input:
	- x = 3.
	- y = -5.
- Output atteso: "negativo".

TC3:
- Input:
	- x = -3.
	- y = 5.
- Output atteso: "negativo".

TC4:
- Input:
	- x = 3.
	- y = 5.
- Output atteso: 5.

TC5:
- Input:
	- x = 5.
	- y = 3.
- Output atteso: 5.

Le condizioni elementari della decisione D2 sono state Testate, e si raggiunge ugualmente la copertura del 100% dei rami.

---

## Tecniche di Test basate sull'esperienza

### Error Guessing

L'Error Guessing è una tecnica di Test basata sull'esperienza del Tester, usata per anticipare errori, difetti e failures.
L'Error Guessing è una tecnica euristica ed esperienziale che sfrutta la conoscenza del Tester per ipotizzare dove e come il Software potrebbe fallire, e progetta Test mirati a verificare queste ipotesi. È complementare alle tecniche strutturali (white-box) e basate sulla specifica (black-box), e particolarmente utile dove specifiche e modelli sono deboli o incompleti.

**Fonti di conoscenza del Tester**
Un Tester può applicare la tecnica di Error Guessing sfruttando le seguenti conoscenze:
- Come ha funzionato l'applicazione in passato.
- I tipi di errori che gli sviluppatori tendono a commettere e i difetti che ne derivano.
- I tipi di failures verificatisi in altre applicazioni similari.

**Categorie di errori/difetti/failure**
L'Error Guessing è guidato da un elenco di possibili errori, difetti o failures che potrebbero verificarsi durante la sessione di Testing. La seguente tabella mostra alcuni esempi.

| Categoria      | Esempi                                                    |
| -------------- | --------------------------------------------------------- |
| **Input**      | input corretto non accettato, parametri errati o mancanti |
| **Output**     | formato errato, risultato errato                          |
| **Logica**     | casi mancanti, operatore errato                           |
| **Calcolo**    | operando errato, calcolo errato                           |
| **Interfacce** | mancata corrispondenza dei parametri, tipi incompatibili  |
| **Dati**       | inizializzazione errata, tipo errato                      |

**Applicazione del Error Guessing**
Per applicare la tecnica, si può procedere come descritto di seguito.

1. Il Tester crea o acquisisce un elenco di possibili errori, difetti e failures basato su esperienza, dati storici sui difetti/failure, conoscenze comuni sulle cause di fallimento del Software.
2. Il Tester progetta Test Cases che:
    - Identifichino i difetti associati agli errori ipotizzati.
    - Rendano visibili i difetti.
    - Causino i failure.
3. Il Tester esegue i casi di Test e registra i risultati che si ottengono.

#### Esempio di Error Guessing

Un form di registrazione web presenta i seguenti campi:

- **Nome utente** (Testo).
- **Email** (Testo).
- **Password** (password).
- **Conferma password** (password).
- **Età** (numero).
- Pulsante **Registrati**.

La specifica è scritta in modo vago: *"L'utente inserisce i dati e clicca Registrati. Il sistema valida i dati e crea l'account."*

La specifica è volutamente incompleta: è proprio qui che l'Error Guessing dà il meglio di sé, perché il Tester usa l'esperienza per ipotizzare i difetti tipici.

Per applicare l'Error Guessing, si realizza l'elenco dei possibili problemi che si possono presentare. Un esempio è riportato nella tabella in basso.

| Categoria       | Ipotesi di errore/difetto                                                       | Failure atteso                  |
| --------------- | ------------------------------------------------------------------------------- | ------------------------------- |
| **Input**       | Nome utente vuoto accettato                                                     | Account creato senza nome       |
| **Input**       | Email senza "@" accettata                                                       | Account con email non valida    |
| **Input**       | Password molto corta (1 carattere) accettata                                    | Account con password debole     |
| **Input**       | Età negativa o non numerica accettata                                           | Account con età assurda         |
| **Input**       | Spazi iniziali/finali non trimmate                                              | Username duplicato con spazi    |
| **Input**       | Caratteri Unicode/emoji nel nome utente                                         | Crash o corruzione dati         |
| **Input**       | Campi con solo spazi                                                            | Account “vuoto” creato          |
| **Logica**      | Conferma password diversa dalla password accettata                              | Account con password incoerente |
| **Logica**      | Doppio click su “Registrati” crea due account                                   | Account duplicati               |
| **Logica**      | Email già registrata non rilevata (case-insensitive)                            | Account duplicati               |
| **Calcolo**     | Età limite (es. 18 anni esatti) rifiutata per errore di confronto (">" vs ">=") | Utente maggiorenne rifiutato    |
| **Calcolo**     | Età 0 o 150 accettata                                                           | Dati implausibili               |
| **Interfaccia** | Campo password mostrato in chiaro                                               | Violazione privacy              |
| **Interfaccia** | Messaggi di errore generici o in lingua sbagliata                               | UX confusa                      |
| **Dati**        | Password salvata in chiaro nel DB                                               | Vulnerabilità sicurezza         |
| **Dati**        | Email salvata con case diverso e duplicata                                      | Duplicati nel DB                |

Per ogni riga della tabella (assicurando in questo modo anche la tracciabilità elenco-tabella), si progetta e si esegue un Test Case. Di seguito, un esempio di Test Suite.

TC1 - Nome utente vuoto
- Azione: lasciare vuoto il campo Nome utente, compilare gli altri campi, cliccare Registrati.
- Atteso: messaggio di errore, nessun account creato.
- Difetto ipotizzato: validazione assente sul campo.

TC2 - Email senza @
- Azione: inserire "mario.rossi.it" nel campo Email, compilare gli altri campi, cliccare Registrati.
- Atteso: messaggio di errore di formato email, nessun account creato.
- Difetto ipotizzato: regex di validazione troppo permissiva o assente.

TC3 - Password molto corta
- Azione: inserire "a" come Password e "a" come Conferma password, compilare gli altri campi, cliccare Registrati.
- Atteso: messaggio di errore "password troppo corta", nessun account creato.
- Difetto ipotizzato: lunghezza minima non applicata lato server.

TC4 - Età negativa o non numerica
- Azione: inserire "-5" nel campo Età, compilare gli altri campi, cliccare Registrati.
- Atteso: messaggio di errore di validazione, nessun account creato.
- Difetto ipotizzato: input numerico non validato nel range.

TC5 - Spazi iniziali/finali non trimmate
- Azione: inserire " Mario " nel campo Nome utente, compilare gli altri campi, cliccare Registrati; poi tentare di registrare "Mario".
- Atteso: il primo account viene creato con nome "Mario"; il secondo tentativo viene rifiutato come duplicato.
- Difetto ipotizzato: trim assente, quindi " Mario " e "Mario" considerati diversi.

TC6 - Caratteri Unicode/emoji nel nome utente
- Azione: inserire "Mario😀" nel campo Nome utente, compilare gli altri campi, cliccare Registrati.
- Atteso: gestione corretta (accettazione con salvataggio corretto oppure rifiuto esplicito con messaggio chiaro), nessun crash.
- Difetto ipotizzato: crash, corruzione dati o rendering errato.

TC7 - Campi con solo spazi
- Azione: inserire "   " nel campo Nome utente, compilare gli altri campi, cliccare Registrati.
- Atteso: messaggio di errore di validazione, nessun account creato.
- Difetto ipotizzato: trim assente, quindi campo considerato non vuoto.

TC8 - Conferma password diversa
- Azione: inserire "Abc12345" come Password e "Abc12346" come Conferma password, compilare gli altri campi, cliccare Registrati.
- Atteso: messaggio di errore di incoerenza, nessun account creato.
- Difetto ipotizzato: confronto mancante o eseguito solo lato client.

TC9 - Doppio click su Registrati
- Azione: compilare correttamente tutti i campi e cliccare due volte rapidamente sul pulsante Registrati.
- Atteso: viene creato un solo account; eventuale secondo tentativo ignorato o bloccato.
- Difetto ipotizzato: assenza di idempotenza o di token *anti-double-submit*.

TC10 - Email già registrata non rilevata (case-insensitive)
- Azione: registrare "Mario@Example.com"; poi tentare di registrare "mario@example.com" con dati diversi.
- Atteso: il secondo tentativo viene rifiutato come email duplicata.
- Difetto ipotizzato: confronto *case-sensitive* sul database.

TC11 - Età limite 18 anni esatti rifiutata
- Azione: inserire "18" nel campo Età, compilare gli altri campi, cliccare Registrati.
- Atteso: registrazione accettata se il requisito è almeno 18 anni.
- Difetto ipotizzato: condizione scritta come età > 18 invece di età >= 18.

TC12 - Età 0 o 150 accettata
- Azione: inserire "0" nel campo Età, compilare gli altri campi, cliccare Registrati; ripetere con "150".
- Atteso: messaggio di errore di validazione in entrambi i casi, nessun account creato.
- Difetto ipotizzato: range di età non validato.

TC13 - Campo password mostrato in chiaro
- Azione: inserire una password nel campo Password e osservare il campo durante la digitazione.
- Atteso: i caratteri sono mascherati (puntini o asterischi).
- Difetto ipotizzato: tipo di input errato (Testo invece di password).

TC14 - Messaggi di errore generici o in lingua sbagliata
- Azione: provocare un errore di validazione (come email malformata) e leggere il messaggio mostrato.
- Atteso: messaggio chiaro, specifico e nella lingua dell'interfaccia utente.
- Difetto ipotizzato: messaggi generici, tecnici o in lingua errata.

TC15 - Password salvata in chiaro nel DB
- Azione: registrare un account con password nota, quindi ispezionare il database nella tabella utenti.
- Atteso: la password è memorizzata come hash e non in chiaro.
- Difetto ipotizzato: memorizzazione in chiaro della password.

TC16 - Email salvata con case diverso e duplicata
- Azione: registrare "Mario@Example.com", quindi ispezionare il database e tentare una seconda registrazione con "mario@example.com".
- Atteso: l'email è normalizzata (es. tutto minuscolo) e il secondo tentativo viene rifiutato.
- Difetto ipotizzato: email salvata con case diverso e duplicata nel database.

### Testing esplorativo

Il Testing esplorativo è una tecnica in cui le attività di progettazione, esecuzione e valutazione dei Test avvengono contemporaneamente, mentre il Tester impara a conoscere l'oggetto di Test.
Non si parte da una specifica completa né da una Suite di Test predefinita, ma si esplora il Software, si formulano ipotesi, si eseguono Test mirati e si raffinano le idee in base a ciò che si scopre.

Le principali caratteristiche del Testing esplorativo sono:
- Apprendimento e Testing simultanei. Il Testing serve a conoscere meglio il Software, ad approfondire aree promettenti e a creare Test per le aree non ancora coperte.
- È particolarmente utile quando le specifiche sono poche, inadeguate o obsolete, oppure quando ci sono forti pressioni sui tempi.
- Integra tecniche più formali (es. partizionamento di equivalenza, valori limite, Error Guessing).
- Funziona meglio con Tester esperti, che conoscono il dominio e possiedono competenze analitiche, curiosità e creatività.
- Può essere strutturato con il Testing Session-Based, in cui la sessione di Testing esplorativo avviene per un tempo fissato (*time-boxed*).

Il Testing esplorativo è solitamente guidato da un **Test Charter**.

**Test Charter**
Il Test Charter è un documento breve che contiene gli obiettivi del Testing e guida la sessione esplorativa.

In un approccio Session-Based generalmente si ha che:
- Il Testing esplorativo si svolge in un periodo di tempo definito.
- il Tester usa il Test Charter per orientare l'esplorazione.
- Gli obiettivi del Test Charter possono essere trattati come condizioni di Test di alto livello.
- Gli elementi di copertura vengono identificati ed esercitati durante la sessione.
- La sessione è seguita da un debriefing con gli Stakeholders.
- Il Tester può usare un Test Session Sheet per documentare passi seguiti e scoperte.

**Struttura di un Test Charter**
Non esiste una struttura universale per qualsiasi sessione di Testing esplorativo.
Un buon Test Charter dovrebbe essere breve, orientato all'obiettivo e sufficientemente aperto da lasciare spazio alla creatività del Software Tester.

Una esempio di layout utile è mostrato di seguito.

- <u>Titolo</u>: identifica la sessione.
- <u>Obiettivo</u>: cosa si vuole esplorare o verificare.
- <u>Area o funzionalità</u>: dove concentrarsi.
- <u>Rischi o ipotesi</u>: cosa si sospetta possa fallire.
- <u>Vincoli</u>: tempo, ambiente, dati disponibili.
- <u>Criteri di completamento</u>: come si riconosce che la sessione ha raggiunto l'obiettivo.
- <u>Note per il Debriefing</u>: cosa documentare.

### Testing Checklist-Based

Il Testing Checklist-Based è una tecnica in cui il Tester progetta, implementa ed esegue i Tests per coprire le condizioni di Test elencate in una **checklist**.

**Checklist**
La checklist è un elenco di elementi da verificare spesso formulati come domande, costruiti in base all'esperienza del Tester la conoscenza di ciò che è importante per l'utente e la comprensione del perché e del come il software fallisce.

Caratteristiche principali includono:
- Ogni elemento della checklist deve poter essere controllato separatamente e direttamente.
- Gli elementi possono riferirsi a requisiti, proprietà dell'interfaccia grafica, caratteristiche di Qualità o altre forme di condizioni di Test.
- La checklist può supportare Testing funzionale e non funzionale.
- La checklist non dovrebbe contenere elementi controllabili automaticamente, elementi più adatti come criteri di ingresso o di uscita, o elementi troppo generici.
- In assenza di Test Cases dettagliati, una checklist fornisce linee guida e un certo grado di consistenza.
- Checklist di alto livello danno maggiore copertura ma minore ripetibilità (più variabilità nel Testing effettivo).
- Le checklist vanno aggiornate regolarmente in base all'analisi dei difetti: elementi meno efficaci col tempo vanno rimossi, nuovi elementi vanno aggiunti per i difetti di alta severità. Vanno evitate checklist troppo lunghe.

**Realizzazione di una checklist**
Per realizzare una checklist, si può procedere come descritto di seguito.

1. <u>Definire lo scopo e il tipo di Testing</u>: funzionale, non funzionale, usabilità, sicurezza, ...
2. <u>Raccogliere le fonti</u>: esperienza, requisiti, dati sui difetti storici, conoscenza del dominio, euristiche note.
3. <u>Formulare in maniera chiara gli elementi</u>: scrivere gli elementi come domande chiare e verificabili, una per riga, controllabili separatamente e direttamente.
4. <u>Rimuovere gli elementi non idonei </u>: escludere elementi automatici, criteri di ingresso/uscita e voci troppo generiche.
5. <u>Organizzare il documento</u>: organizzare per area o categoria (input, output, logica, interfaccia, dati, sicurezza) per facilitare l'uso.
6. <u>Revisionare la checklist:</u> validarla con il Team e usarla in una sessione pilota.
7. <u>Aggiornamento con l'utiizzo</u>: aggiornarla periodicamente in base ai difetti trovati e alla sua efficacia.

#### Esempio di Testing Checklist-Based
Riprendendo il form di registrazione precedente, è possibile stilare la seguente checklist.

**Input**
- □ Il campo Nome utente rifiuta un valore vuoto?
- □ Il campo Email rifiuta un valore senza "@"?
- □ Il campo Password rifiuta una password di 1 carattere?
- □ Il campo Età rifiuta un valore negativo?
- □ Il campo Età rifiuta un valore non numerico?
- □ Il campo Nome utente applica il trim degli spazi iniziali e finali?
- □ Il campo Nome utente rifiuta un valore composto solo da spazi?
- □ Il campo Nome utente gestisce caratteri Unicode ed emoji senza crash o corruzione dati?

**Logica**
- □ La conferma password viene confrontata con la password e la registrazione è rifiutata se sono diverse?
- □ Un doppio click sul pulsante Registrati crea un solo account?
- □ Un'email già registrata viene rifiutata anche se scritta con case diverso (*case-insensitive*)?

**Calcolo**

- □ Con età esattamente 18 anni la registrazione viene accettata (confronto ">=" e non ">")?
- □ Il campo Età rifiuta il valore 0?
- □ Il campo Età rifiuta il valore 150?

**Interfaccia**
- □ Il campo Password maschera i caratteri durante la digitazione?
- □ I messaggi di errore sono specifici, chiari e nella lingua dell'interfaccia?
- □ I messaggi di errore indicano quale campo è errato?

**Dati**
- □ La password è memorizzata come hash e non in chiaro nel database?
- □ L'email è normalizzata (esempio, tutto minuscolo) prima del salvataggio?
- □ Un'email con case diverso non crea un duplicato nel database?

### Differenze tra Error Guessing, Testing esplorativo e Testing Checklist-Based

Sebbene possano sembrare simili tra loro, le tecniche di Testing basate sull'esperienza presentate presentano diverse differenze sostanziali.
Tali differenze sono sintetizzate nella tabella successiva.

| Aspetto                         | Error Guessing                                                | Testing esplorativo                                                          | Testing Checklist-Based                                                |
| ------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Base**                        | Esperienza del Tester su errori, difetti e failures tipici    | Apprendimento simultaneo al Testing, esplorazione guidata da un Test Charter | Elenco di elementi da verificare, formulati come domande               |
| **Struttura**                   | Elenco di ipotesi di errore, non necessariamente formalizzato | Sessioni *time-boxed* con Test Charter, Session Sheet e Debriefing           | Checklist di elementi controllabili separatamente e direttamente       |
| **Quando si progettano i Test** | Prima o durante l'esecuzione, in base alle ipotesi            | Durante la sessione, mentre si impara a conoscere il software                | Prima dell'esecuzione, dalla checklist                                 |
| **Documentazione**              | Elenco di ipotesi e Tests derivati                            | Test Charter, Session Sheet, Debriefing                                      | Checklist stessa, con esito per ogni elemento                          |
| **Ripetibilità**                | Media, dipende dall'esperienza e dall'elenco                  | Bassa, l'esplorazione varia tra sessioni                                     | Alta se gli elementi sono specifici; bassa se troppo generici          |
| **Copertura**                   | Mirata sui difetti tipici ipotizzati                          | Potenzialmente ampia ma variabile                                            | definita dagli elementi della checklist                                |
| **Aggiornamento**               | L'elenco si arricchisce con l'esperienza e i difetti trovati  | Le sessioni successive nascono dalle scoperte precedenti                     | Checklist aggiornata regolarmente in base all'analisi dei difetti      |
| **Punto di forza**              | Scoprire difetti tipici e difficili da modellare              | Flessibilità, apprendimento, aree con specifiche deboli o tempi stretti      | Consistenza, linee guida in assenza di Test Cases dettagliati          |
| **Limite**                      | Dipende dalla competenza del Tester; poco sistematico         | Poco ripetibile; richiede Tester esperti                                     | Può diventare troppo lunga; elementi generici riducono la ripetibilità |

---




