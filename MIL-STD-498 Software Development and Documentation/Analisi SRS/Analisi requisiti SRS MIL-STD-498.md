
## 3.1 Required States and Modes

Definizioni di stato e modo:

- **STATO**: condizione, interna persistente e qualitativa del CSCI che ne determina la risposta agli stimoli, indipendentemente dalla storia recente (al netto di transizioni di stato).
- **MODO**: configurazione operativa o insieme di regole/parametri che modula il comportamento del CSCI all'interno di uno stesso stato.

<u>Non è richiesto scrivere requisiti. Questo paragrafo è puramente descrittivo.</u>

## 3.2 CSCI Capabilities Requirements

Questo paragrafo deve essere suddiviso in sottosezioni 3.2.1, 3.2.2, 3.2.3, ... per ognuna delle capacità del CSCI identificate.

Definizione di capacità:

- **CAPACITA'**: comportamento o funzione del CSCI eseguita in risposta a uno stimolo interno o esterno, che produce un risultato osservabile e concreto per un attore (utente, il sistema, la missione ecc.…).

### 3.2.x "CSCI Capability" <--- Custom

Questo paragrafo è modellizzato per descrivere una generica capacità del CSCI. È necessario:

- Identificare chiaramente la capacità del CSCI.
- Raccogliere i requisiti associati a tale funzionalità.

Tipologie di requisiti:

- **Required behaviour**: requisiti sui comportamenti specifici che il CSCI deve esibire in risposta a determinati input o in determinate condizioni.
- **Time constraints**: requisiti legati alle tempistiche, vincoli e performance temporali del CSCI.
- **Accuracy and precision**: Requisiti sull'accuratezza e/o precisione dei dati elaborati o prodotti dal CSCI.
  - *Accuratezza*: quanto il valore misurato o calcolato, preso singolarmente, è "vicino" al valore reale.
  - *Precisione*: quanto i valori misurati o calcolati sono "vicini" tra loro, indipendentemente se accurati o no.
- **Error handling**: specificano come il CSCI deve agire in presenza di valori fuori dall'intervallo nominale, input non validi, condizioni inaspettate, e come deve gestire gli errori associati.
- **Continuity of operations**: requisiti che garantiscono il funzionamento ininterrotto durante le normali operazioni, nelle condizioni previste.
- **Continuity of operations (emergency)**: requisiti che garantiscono il funzionamento ininterrotto durante le normali operazioni, ma in condizioni estreme o di emergenza.
- **Capacities (how much/many)**: requisiti sui volumi, quantità, dimensioni e capacità che il CSCI deve gestire nelle condizioni previste.
- **Priorities**: Requisiti sull'ordine di importanza o la precedenza da assegnare alle attività svolte dal CSCI in caso di concorrenza.
- **Sequencing**: Definizione di un ordine prestabilito in cui il CSCI deve svolgere le operazioni o gli eventi devono verificarsi.
- **Allowable deviations on operating conditions**: Requisiti sulle tolleranze o gli scostamenti consentiti rispetto ai valori nominali, in determinate circostanze.

## 3.3 CSCI external interface requirements

Questo paragrafo deve essere suddiviso in sottoparagrafi 3.3.1, 3.3.2, 3.3.3, .... ciascuna per ogni interfaccia ESTERNA del CSCI

Definizione:

- **INTERFACCIA ESTERNA**: confine tra il CSCI e un'entità esterna, la quale può essere un software, un hardware, l'utente umano..., attraverso il quale fluiscono informazioni e messaggi governati da un protocollo condiviso da entrambe le parti

### 3.3.1 Interface identification and diagrams

Questo paragrafo itemizza dettagliatamente tutte le interfacce esterne previste dal CSCI.

Per ogni interfaccia esterna individuata, è necessario:

- Assegnare all'interfaccia un identificatore univoco.
- Indicare quali sono le entità esterne che comunicano attraverso quell'interfaccia, con:
  - Nome,
  - Numero,
  - Versione,
  - Riferimenti alla documentazione di interfaccia.
- Indicare se l'interfaccia è fissa (perchè legacy, COTS, ...) o in via di sviluppo parallelamente al CSCI.
- Disegnare opportuni diagrammi che visualizzano l'interfaccia in oggetto.

Non è richiesto scrivere requisiti. Questo paragrafo è puramente descrittivo.

### 3.3.x "Project-unique identifier of interface" <--- Custom

Questo paragrafo è modellizzato in modo da raccogliere tutti i requisiti allocati a un'interfaccia esterna del CSCI. Inoltre, questo paragrafo deve essere suddiviso ulteriormente in sottoparagrafi per organizzare i requisiti d'interfaccia esterna in blocchi logici e coerenti.

In generale, la struttura della prima parte del paragrafo è la seguente:

- Identificazione dell'interfaccia, esattamente come fatto nel paragrafo precedente 3.3.1 Interface Identification and diagrams,
- Identificazione dell'entità esterna che comunica con il CSCI attraversa l'interfaccia,
- Se applicabile, referenziare uno o più documenti esterni di interfaccia notevoli.

La seconda parte è organizzata in sottoparagrafi. Non è imposta una suddivisione precisa e rigida, ma ne è sufficiente una logica e coerente con le caratteristiche e aspetti dell'interfaccia che si stanno considerando.

Tipologie di requisiti:

- **Interface priority**: specificano il livello di importanza che il CSCI deve assegnare alla gestione dell'interfaccia rispetto ad altre attività.
- **Type of interface**: specificano la tipologia dell'interfaccia. Esempi riportati nello standard: real-time data transfer, storage-and-retrieval of data...
- **Individual data**: Requisiti sulle caratteristiche dei dati scambiati attraverso l'interfaccia, presi singolarmente, che il CSCI deve gestire. Esempi riportati dallo standard sono nome, tipo, dimensione, unità di misura, intervallo, accuratezza, frequenza, sicurezza...
- **Data assemblies**: Requisiti sulle caratteristiche dei dati scambiati attraverso l'interfaccia, presi collettivamente, che il CSCI deve gestire. Esempi di strutture dati riportate nello standard sono record, messaggi, file, schermate...
- **Communication requirements**: Requisiti sugli aspetti del collegamento fisico/logico della comunicazione, come bande, frequenze, media, formattazione dei messaggi, controllo di flusso, velocità di trasferimento e instradamento.
- **Communication protocols**: Specificano i protocolli che governano le transizioni di informazioni attraverso l'interfaccia. Vengono considerati pacchetti, controllo degli errori, sincronizzazione e reporting di stato.
- **Compatibility**: requisiti di compatibilità software, hardware e fisici tra il CSCI e le entità esterne che comunicano attraverso l'interfaccia.

## 3.4 CSCI internal interface requirements

Questo paragrafo è dedicato ai requisiti di interfaccia INTERNA, e può essere organizzata nell'esatto modo in cui è stato fatto per la sezione precedente.

Definizione:

- **INTERFACCIA INTERNA**: punti di interazione tra due o più componenti del CSCI (indicati come CSCs) attraverso i quali vengono scambiate informazioni, dati o segnali secondo regole definite internamente e non esposte all'esterno del CSCI.

Nel caso comune in cui tutte le interfacce interne siano lasciate alla progettazione, lo standard chiede di dichiararlo esplicitamente.

## 3.5 CSCI Internal Data Requirements

Questo paragrafo contiene i requisiti per i dati riservati al CSCI, considerando eventualmente databases e data files, che vengono storicizzati al suo interno. Se viene lasciata libertà al progettista di definire le interfacce interne e anche le caratteristiche dei dati storicizzati, allora lo standard chiede di dichiararlo esplicitamente in questo paragrafo.

Tipologie di requisiti:

- **Individual Data**: specificano le caratteristiche di ogni dato singolo memorizzata internamente. Considerare nomi, tipi, formato, unità, range, accuratezza, precisione, vincoli, sorgenti, destinatari...
- **Set of data**: specificano le caratteristiche delle strutture dati composte. Considerare record, tabelle, files, arrays, viste...
- **Medium and data structure**: requisiti sul supporto fisico su cui i dati vengono memorizzati e sulla struttura fisica/logica delle strutture dati su di esso.
- **Persistance of data**: requisiti sulla persistenza dei dati, specificando per quanto tempo devono essere conservati, politiche di aggiornamento, cancellazione e archiviazione.
- **Privacy/Security of data**: requisiti di sicurezza, che indicano i permessi per accedere e manipolare i dati interni al CSCI e i meccanismi di sicurezza da implementare.
- **Time constraints**: specificano vincoli temporali, frequenza, volume o sequenza per l'accesso, aggiornamento o elaborazione dei dati interni.
- **Data Relationship**: definiscono come le strutture dati sono correlate tra loro, ordinati o indicizzati.

## 3.6 Adaptation Requirements

Questo paragrafo raccoglie i requisiti legati a dati dipendenti dall'installazione del CSCI sulla macchina target e ai parametri operativi variabili.

Tipologie di requisiti:

- **Installation-dependent data**: requisiti legati ai dati che possono variare in base al sito fisico o all'ambiente di installazione, che il CSCI deve essere in grado di acquisire o utilizzare. Esempi includono coordinate geografiche, configurazioni di rete...
- **Variable operational parameters**: requisiti che definiscono i parametri di configurazione del CSCI che possono cambiare in base alle esigenze operative, e che il CSCI deve consentire di manipolare senza ricompilazione.

## 3.7 Safety Requirements

Questo paragrafo raccoglie i requisiti legati alla safety del CSCI. In generale la "safety" è la capacità di un sistema di non causare danni all'ambiente, alle persone o alle cose che lo circondano in caso di guasti o errori. La safety è proteggere il mondo dal sistema in caso di malfunzionamenti.

Tipologie di requisiti:

- **Safeguards for inadvertent actions**: requisiti che specificano in dettaglio azioni preventive che il CSCI deve eseguire per impedire all'operatore umano o al CSCI stesso di compiere involontariamente comandi dannosi.
- **Safeguards for non-actions**: requisiti che specificano in dettaglio azioni preventive che il CSCI deve eseguire per impedire all'operatore umano o al CSCI stesso di omettere l'esecuzione di un'azione critica.

## 3.8 Security and Privacy Requirements

Questo paragrafo raccoglie i requisiti legati alla security e la privacy del CSCI. La "security" è la capacità di un sistema di resistere ad azioni dolose e di proteggere l'integrità, la riservatezza e la disponibilità dei dati che contiene. La "privacy" dei dati è un concetto diverso, ed è la capacità del sistema di limitare l'accesso e la condivisione dei dati agli utenti che interagiscono con esso.

Tipologie di requisiti:

- **Security/privacy environment**: specificano il contesto operativo in termini di minacce, classificazione, livelli di rischio...
- **Security/privacy type and degree**: specificano la natura e l'intensità delle misure di protezione da adottare: crittografia, autenticazione, controlli di accesso...
- **Security/privacy risks**: specificano i rischi specifici di cybersecurity contro cui il CSCI deve resistere.
- **Security/privacy safeguards**: requisiti sulle contromisure tecniche/organizzative che il CSCI deve adottare per ridurre i rischi di breaking-through.
- **Security/privacy policy**: requisiti sulle regole, policy e standard di sicurezza che il CSCI deve adottare.
- **Security/privacy accountability**: requisiti sui meccanismi di tracciabilità, registrazione dati e responsabilità delle azioni eseguite all'interno del CSCI.
- **Security/privacy certification**: definiscono i criteri, le procedure o gli standard che il CSCI deve avere per poter essere certificato come sistema software, dai punti di vista della security e privacy, soddisfacente e affidabile.

## 3.9 CSCI Environment Requirements

Questo paragrafo raccoglie i requisiti legati all'ambiente software o hardware in cui il CSCI è immerso e deve operare. È importante sottolineare che la sezione si limita a definire le caratteristiche dell'ambiente operativo richiesto per il CSCI limitandosi ad aspetti di contesto generale. I dettagli di utilizzo delle risorse sono riservati nella sezione successiva.

Tipologie di requisiti:

- **Computer Hardware**: definiscono l'hardware su cui il CSCI deve essere eseguito o con cui deve interfacciarsi. Esempi includono processore, memoria, periferiche...
- **Operating System**: definiscono il sistema operativo, versioni, patch o configurazioni specifiche richieste per il funzionamento del CSCI.

## 3.10 Computer Resource Requirements

Questo paragrafo è suddiviso direttamente in sottoparagrafi come segue:

### 3.10.1 Computer Hardware Requirements

Questo paragrafo chiede di delineare le specifiche tecniche quantitative e qualitative dell'hardware, una volta introdotto nel paragrafo precedente.

Tipologie di requisiti:

- **Number of equipments**: requisiti sul numero di ciascun tipo di requisito hardware richiesto per il funzionamento del CSCI.
- **Equipment's type**: requisiti sul tipo specifico di hardware. di ciascun componente hardware
- **Equipment's size**: requisiti sulle dimensioni fisiche dell'hardware.
- **Equipment's capacity**: requisiti sulle capacità di storage, potenza di calcolo, banda passante... di ciascun componente hardware.
- **Main memory**: requisiti sulle caratteristiche della memoria RAM o cache del sistema.
- **Auxiliary storage**: requisiti sulle caratteristiche della memoria fissa (SSD, disco rigido, nastro...) per l'archiviazione persistente.
- **Processors**: requisiti sul tipo, il numero di core, la frequenza e altre caratteristiche della CPU su cui viene eseguito il CSCI.
- **I/O devices**: requisiti sulle caratteristiche delle periferiche di input e output necessarie per il CSCI.
- **Communications/network**: requisiti sulle caratteristiche dei dispositivi di rete come switch, router, firewall, NIC che occorrono al CSCI.

### 3.10.2 Computer Hardware Resource Utilization Requirements

Questo paragrafo è specializzato sui requisiti nell'utilizzo delle risorse hardware a disposizione del CSCI.

Tipologie di requisiti:

- **Maximum processor capability**: specifica il limite massimo di utilizzo della CPU che il CSCI non può superare in condizioni nominali. Può essere espresso in termini di tempo o percentuale.
- **Maximum allowable use of RAM memory capacity**: specifica il limite massimo di occupazione della memoria RAM che il CSCI può occupare in condizioni nominali.
- **Maximum allowable use of I/O capacity**: specifica il limite massimo di utilizzo delle periferiche di input e output. Esempi includo banda di lettura e scrittura su porte seriali, velocità di acquisizione dati da sensori...
- **Maximum allowable use of auxiliary storage**: specifica il limite massimo di utilizzo dello spazio della memoria non volatile.
- **Maximum allowable use of communications/network capacity**: Specifica il limite massimo di banda o di connessioni simultanee che il CSCI può utilizzare sulla rete.
- **Resource measurement conditions**: specifica le condizioni di carico, stato, durata... in cui devono essere misurati gli utilizzi delle risorse hardware per garantire la ripetibilità dei test.

### 3.10.3 Computer Software Requirements

Questo paragrafo chiede di elencare requisiti sulle dipendenze software del CSCI.

Tipologie di requisiti:

- **Database Management Systems**: requisiti sul DBMS necessario per la gestione dei dati interni e persistenti del CSCI.
- **Communications/network Software**: requisiti per i software che si occupano della comunicazione di rete, richiesti dal CSCI.
- **Utility Software**: requisiti su software di supporto generico, necessari per il funzionamento del CSCI.
- **Input and equipment simulators**: requisiti su software di simulazione necessari per testare o fa funzionare il CSCI in assenza di hardware fisico.
- **Test Software**: requisiti sugli strumenti software di testing per qualificare il CSCI.
- **Manufacturing Software**: requisiti per software aggiuntivi da inserire, che devono essere presenti nell'ambiente di produzione per supportare il CSCI.

### 3.10.4 Computer Communications Requirements

Quest'ultimo paragrafo richiede requisiti aggiuntivi, che si vanno a sommare a quelli già espressi nella sezione 3.3 riguardo le interfacce esterne, su comunicazione di rete e trasmissione dati.

Tipologie di requisiti:

- **Geographic locations**: specificano le località fisiche che devono essere interconnesse tramite la comunicazione del CSCI.
- **Configuration and Network Topology**: definiscono l'architettura della rete e la configurazione dei nodi. Esempi includono stella, anello, maglia...
- **Transmission Techniques**: specificano le modalità di trasmissione dei dati. Esempi includono modalità sincrona, asincrona, broadcast, multicast, full-duplex...
- **Data Transfer Rates**: definiscono la velocità minima o nominale di trasferimento dati sulla rete.
- **Gateways**: specificano le caratteristiche di gateway o dei nodi di interconnessione tra reti diverse.
- **Required system use times**: definiscono le finestre temporali nelle quali il CSCI deve essere operativo e disponibile per le comunicazioni.
- **Type of data**: specificano la natura dei dati che il CSCI deve trasmettere o ricevere.
- **Volume of data**: specificano la quantità media o massima dei dati che il CSCI deve inviare o ricevere nell'unità di tempo.
- **Time boundaries**: specificano vincoli temporali per le operazioni di invio e ricezione dati del CSCI.
- **Peak volumes of data**: definiscono il volume massimo di dati che il CSCI deve gestire in condizioni di picco.
- **Diagnostic features**: specificano capacità di diagnosi, monitoraggio e test della rete che il CSCI deve fornire.

## 3.11 Software Quality Factors

Questo paragrafo raccoglie requisiti legati alla qualità del software, identificati nel contratto o derivati da una specifica di livello superiore. Tali requisiti devono essere prettamente quantitativi e misurabili.

Tipologie di requisiti:

- **Functionality**: capacità del CSCI di eseguire tutte le funzioni richieste nelle specifiche, in modo corretto e completo.
- **Reliability**: capacità del CSCI di fornire risultati corretti e consistenti in modo continuativo, con basso tasso di guasti.
- **Maintanability**: grado di facilità con cui il CSCI può essere corretto, modificato o aggiornato per rimuovere difetti o adattarsi a nuove esigenze.
- **Availability**: capacità del CSCI di essere accessibile e operativo quando richiesto, minimizzando i tempi di inattività.
- **Flexibility**: capacità del CSCI di essere facilmente adattato a requisiti mutevoli o a nuove esigenze operative.
- **Portability**: grado di facilità con cui il CSCI può essere trasferito da un ambiente hardware/software a un altro.
- **Reusability**: capacità dei CSCs di essere impiegati in applicazioni o contesti diversi da quelli originari.
- **Testability**: facilità con cui il CSCI può essere verificato tramite test, con la possibilità di isolare e osservare i singoli componenti.
- **Usability**: grado di facilità con cui gli utenti finali possono apprendere e utilizzare il CSCI in modo efficace ed efficiente.

## 3.12 Design and Implementation Constraints

Questo paragrafo raccoglie tutti i requisiti che vincolano il progettista nella realizzazione e implementazione del CSCI. Aspetti da tenere in considerazione sono vincoli software o hardware architetturali, vincoli su standard e linguaggi di programmazione e vincoli di flessibilità e scalabilità.

Tipologie di requisiti:

- **Particular CSCI architecture**: requisiti che impongono l'adozione di una particolare architettura Software pre-definita. Esempi includono microservizi, layered, event-driven...
- **Architecture's requirements**: definiscono caratteristiche o vincoli generali sull'architettura. Esempi includono ridondanza, decoupling, modularità...
- **Required databases**: specificano il tipo o il sistema di database che deve essere utilizzato. Esempi includono relazionale, NoSQL vettoriale...
- **Other software units**: specificano librerie, framework, moduli che devono essere integrati nel CSCI.
- **Use of standard/military components**: requisiti su l'utilizzo di componenti standard del settore per garantire interoperabilità.
- **Use of Product Line**: requisiti che impongono l'utilizzo di componenti della Product Line (di MBDA).
- **Government/acquirer-furnished property**: requisiti che impongono l'utilizzo di software di terze parti e HW COTS.
- **Particular Design and implementation standards**: definiscono le norme e le linee guida da seguire nella fasi di progettazione dell'architettura del CSCI.
- **Programming Languages**: specificano i linguaggi di programmazione da utilizzare.
- **Anticipated Areas of Growth**: requisiti che identificano domini o funzionalità future per le quali il CSCI deve essere preparato.

## 3.13 Personnel-related requirements

Questo paragrafo raccoglie tutti i requisiti legati al personale impegnato nello sviluppo del CSCI e all'ingegneria dei fattori umani (human factor engineering HFE).

Tipologie di requisiti:

- **Personnel count**: specifica il numero di operatori necessari per utilizzare o supportare il CSCI in condizioni nominali di funzionamento.
- **Skills levels**: definiscono le abilità, le conoscenze e le certificazioni minime richieste al personale per poter impiegare il CSCI.
- **Duty-cycles**: indicano i cicli di attività o i tempi di lavoro/riposo previsti per il personale che utilizza o mantiene il CSCI.
- **Training needs**: specificano le esigenze di addestramento iniziale o continuo per il personale che utilizza o mantiene il CSCI.
- **Number of simultaneous users**: indica il numero massimo di utenti che possono impiegare il CSCI senza comprometterne il funzionamento.
- **Help features**: specifica se il CSCI debba provvedere al suo utilizzatore un manuale di istruzioni per l'uso, o assistenza interattiva.
- **Capabilities and limitations of humans**: requisiti sull'adattamento del CSCI alle caratteristiche fisiche e cognitive del suo utilizzatore.
- **Foraseeble human errors under normal conditions**: richiedono che il CSCI sia progettato in modo da ridurre le probabilità di errore umano nel suo utilizzo, in condizioni nominali.
- **Foraseeble human errors under extreme conditions**: specificano comportamenti del CSCI da adottare quando l'operatore umano è sotto-stress, affaticato o in condizioni di emergenza.
- **Error messages**: specificano le caratteristiche dei messaggi di errore a interfaccia utente, come colore, durata, informazioni riportate, posizionamento.
- **Critical indicators of keys**: definiscono la posizione e/o logica degli elementi sull'interfaccia utente per evitare attivazioni accidentali.
- **Auditory signals**: specificano l'uso, il tipo, l'intensità, durata e frequenza di segnali sonori emessi dal CSCI per attirare l'attenzione dell'operatore.

## 3.14 Training-related requirements

Questo paragrafo colleziona eventuali software di training aggiuntivi, integrati all'interno del CSCI principale, per addestrarsi sull'uso del CSCI.

## 3.15 Logistics-related requirements

Questo paragrafo raccoglie tutti i requisiti del CSCI di ambito puramente logistico.

Tipologie di requisiti:

- **Maintenance**: specificano l'insieme delle attività e delle procedure necessarie per mantenere il CSCI in condizioni operative nel corso del suo ciclo di vita, dopo essere stato consegnato al customer finale.
- **Software Support**: definiscono tutte le risorse, gli strumenti e i servizi necessari per supportare il customer sull'impiego del CSCI dopo la sua consegna.
- **System support modes**: indicano come il supporto logistico deve essere erogato, specificando aspetti quali livelli di supporto, tempi di risposta, canali di comunicazione o documentazione di supporto.
- **Supply-system requirements**: requisiti sulle attività della supply-chain, la disponibilità di parti di ricambio, i processi di ordinazione, le scorte e la gestione del magazzino per il CSCI e i suoi componenti HW/SW associati.
- **Impact on existing facilities**: descrivono come l'introduzione o l'uso del CSCI può influenzare edifici, reti fisiche, alimentazione, sistemi di condizionamento, spazi fisici, cablaggi o altre infrastrutture già presenti.
- **Impact on existing equipment**: specificano come il CSCI interagisce con, o influenza il funzionamento di, apparecchiature HW già presenti.

## 3.16 Other requirements

Questo paragrafo raccoglie eventuali requisiti non coperti dalle sezioni precedenti.

## 3.17 Packaging requirements

Questo paragrafo raccoglie eventuali requisiti per il delivery del CSCI.

Tipologie di requisiti:

- **Packaging**: specificano come il CSCI deve essere fisicamente confezionato per la consegna, inclusi i supporti fisici da impiegare e le modalità di protezione adottate.
- **Labeling**: definiscono le informazioni da riportare sulle etichette applicate ai supporti fisici. Generalmente, Le informazioni contenute sulle etichette includono codici identificativi, versioni, date o istruzioni.
- **Handling for delivery**: indicano le cautele da osservare durante operazioni quali trasporto, movimentazione o stoccaggio per evitare danni fisici, deterioramento dei dati o violazioni di sicurezza/privacy.

## 3.18 Precedence and criticality of requirements

In questo paragrafo viene chiesto di definire un ordine arbitrario ai requisiti. Alcune possibilità includono:

- **Ordine di importanza**: dal più importante al meno importante.
- **Ordine di criticità**: dal più critico al meno critico (Safety/Security/Privacy).
- **Ordine di implementazione**: dal primo requisito da soddisfare all'ultimo.

<u>Non è richiesto scrivere requisiti. Questo paragrafo è puramente descrittivo.</u>
