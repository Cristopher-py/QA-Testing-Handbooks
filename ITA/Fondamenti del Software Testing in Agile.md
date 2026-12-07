---

---

# 1. Lo sviluppo Agile

## 1.1 I fondamenti dello sviluppo Software Agile

### 1.1.1 Il Manifesto Agile

La filosofia *Agile* nasce ufficialmente negli USA nel 2001 quando un Team di 17 esperti del settore pubblica il *Manifesto Agile*.

Essi sono:
- **Kent Beck**: creatore dell'*Extreme Programming (XP)* e pioniere del *Test-Driven Development (TDD)*.
- **Mike Beedle**: esperto di *Scrum* e co-autore di testi sull'Agile.
- **Arie van Bennekum**: co-autore del Manifesto, con background in *Dynamic Systems Development Method (DSDM)* e metodologie Agile.
- **Alistair Cockburn**: co-fondatore del movimento Agile; noto per il suo lavoro sulla scrittura efficace dei casi d'uso.
- **Ward Cunningham**: inventore del primo sito Wiki della storia "*WikiWikiWeb*" e pioniere di patterns dell'XP.
- **Martin Fowler**: Chief Scientist di *ThoughtWorks*, autore di testi fondamentali su Design e architettura Software.
- **James Grenning**: consulente Agile con esperienza in Software Embedded.
- **Jim Highsmith**: pioniere dell'*Adaptive Software Development (ASD)* e autore di testi sull'Agile.
- **Andrew Hunt**: co-autore di *The Pragmatic Programmer* e co-fondatore della *Pragmatic Bookshelf* (con Dave Thomas).
- **Ron Jeffries**: Leader della comunità XP, coach nel primo progetto XP e autore di testi su XP.
- **Jon Kern**: esperto di sviluppo Software e Agile.
- **Brian Marick**: esperto di Software Testing e Qualità del Software, noto per i suoi contributi sui quadranti del Testing.
- **Robert C. Martin**: autore di *Clean Code*, fondatore di *Object Mentor* e primo Chairman della *Agile Alliance*.
- **Steve Mellor**: pioniere del *Model-Driven Development* e dei metodi orientati agli oggetti.
- **Ken Schwaber**: co-creatore del framework *Scrum* (con Jeff Sutherland).
- **Jeff Sutherland**: co-creatore dello *Scrum* (con Ken Schwaber).
- **Dave Thomas**: co-autore di *The Pragmatic Programmer* e co-fondatore della *Pragmatic Bookshelf* (con Andrew Hunt).

Il Manifesto si regge sui seguenti 4 Valori fondamentali:

- **Più individui e interazioni, meno processi e strumenti**
		L'Agile mette al centro dello sviluppo Software le risorse umane e la loro interazione continua tra loro.
		Processi formali e strumenti Software sono importanti, ma la comunicazione tra Teams resta prioritaria.

- **Più Software funzionante, meno documentazione**
		L'Agile predilige leggera documentazione e un Software di Qualità e Valore.
		Un Software disponibile (non necessariamente completo di tutte le funzionalità) permette ai Teams di fornire più rapidamente feedbacks, trovare soluzioni a problemi aperti/incerti e introdurre innovazioni.

- **Più collaborazione con il Cliente, meno contratti**
		L'Agile si focalizza sulla continua collaborazione con il Cliente per specificare meglio il Software di cui necessita, sfavorendo l'uso di contratti che potrebbero non catturare a pieno le esigenze di Business e le idee.

- **Più flessibilità, meno piani**
		L'Agile abbraccia il cambiamento nel corso del progetto che può essere di varia natura: aspetti legislativi, attività dei competitors, progressi della tecnologia, risorse economiche... possono incidere fortemente nelle attività di sviluppo Software.
		L'Agile chiede flessibilità, e non rigidità nel seguire piani troppo dettagliati.

Il Manifesto definisce i seguenti 12 Principi fondamentali dello sviluppo Agile:

1. *La nostra massima priorità è soddisfare il Cliente rilasciando Software di valore, il prima possibile e in maniera continuativa.*
2. *Accogliamo i cambiamenti nei requisiti, anche nelle fasi avanzate dello sviluppo . I processi Agile sfruttano il cambiamento a favore del vantaggio competitivo del Cliente.*
3. *Rilasciare frequentemente Software funzionante, con cadenza variabile da un paio di settimane a un paio di mesi, preferendo i periodi brevi.*
4. *Le persone del Business e gli sviluppatori devono lavorare insieme quotidianamente per tutta la durata del progetto.*
5. *Fondiamo i progetti su individui motivati. Diamo loro l'ambiente e il supporto di cui hanno bisogno e confidiamo nella loro capacità di portare il lavoro a termine.*
6. *Una conversazione face-to-face è il metodo più efficiente ed efficace di trasmettere informazioni con il Team e all'interno del Team di sviluppo.*
7. *Il Software funzionante è la principale misura del progresso.*
8. *I processi Agile promuovono lo sviluppo sostenibile. Gli sponsor, gli sviluppatori e gli utenti dovrebbero essere in grado di mantenere indefinitamente un ritmo costante.*
9. *La continua attenzione all'eccellenza tecnica e alla buona progettazione esaltano l'agilità.*
10. *La semplicità - l'arte di massimizzare la quantità di lavoro non svolto – è fondamentale.*
11. *Le architetture, i requisiti e le progettazioni migliori emergono da Teams che si auto-organizzano.*
12. *A intervalli regolari, il Team riflette su come diventare più efficace, dopodichè regola e adatta il proprio comportamento di conseguenza.*

La seguente tabella lega insieme i Valori e i Principi del Manifesto Agile:

| Valore                                                 | Principi                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| :----------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Più individui e interazioni, meno processi e strumenti | 5. Fondiamo i progetti su individui motivati. Diamo loro l'ambiente e il supporto di cui hanno bisogno e confidiamo nella loro capacità di portare il lavoro a termine<br>6. Una conversazione face-to-face è il metodo più efficiente ed efficace di trasmettere informazioni con il Team e all'interno del Team di sviluppo<br>11. Le architetture, i requisiti e le progettazioni migliori emergono da Teams che si auto-organizzano                                                                                                                                                                                                                                                                           |
| Più Software funzionante, meno documentazione          | 3. Rilasciare frequentemente Software funzionante, con cadenza variabile da un paio di settimane a un paio di mesi, preferendo i periodi brevi<br>7. Il Software funzionante è la principale misura del progresso                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Più collaborazione con il Cliente, meno contratti      | 1. La nostra massima priorità è soddisfare il Cliente rilasciando Software di valore, il prima possibile e in maniera continuativa<br>4. Le persone del Business e gli sviluppatori devono lavorare insieme quotidianamente per tutta la durata del progetto                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Più flessibilità, meno piani                           | 2. Accogliamo i cambiamenti nei requisiti, anche nelle fasi avanzate dello sviluppo . I processi Agile sfruttano il cambiamento a favore del vantaggio competitivo del Cliente<br>8. I processi Agile promuovono lo sviluppo sostenibile. Gli sponsor, gli sviluppatori e gli utenti dovrebbero essere in grado di mantenere indefinitamente un ritmo costante<br>10. La semplicità - l'arte di massimizzare la quantità di lavoro non svolto – è fondamentale<br>12. A intervalli regolari, il Team riflette su come diventare più efficace, dopodichè regola e adatta il proprio comportamento di conseguenza<br>9. La continua attenzione all'eccellenza tecnica e alla buona progettazione esaltano l'agilità |

### 1.1.2 Approccio Whole-Team

Generalmente un tipico Team che lavora in Agile è piuttosto piccolo, composto dalle 3 alle 9 persone massimo idealmente, ed è sostenuto dai rappresentanti del Business (il Cliente), gli sviluppatori del prodotto (*Software Developers*) e i Software Testers.
Questa tipologia di organizzazione è conosciuta come *Power of Three*, potere dei tre.

*Whole Team* significa abbattere le barriere comunicative tra i vari Stakeholders del progetto coinvolgendo tutte le risorse e condividere l'intero spazio di lavoro disponibile.
La comunicazione e collaborazione continua tra i vari Stakeholders producono sinergie importanti, la Qualità del prodotto diviene una responsabilità collettiva e le diverse competenze all'interno del Team vanno a vantaggio di tutti.

### 1.1.3 Feedbacks

A differenza degli approcci sequenziali come il classico *Waterfall*, l'Agile prevede più iterazioni brevi e frequenti per poter fornire al Team maggior feedback anticipato e più Software su cui lavorare.
I vantaggi di un feedback anticipato sono numerosissimi e includono integrare più modifiche al prodotto durante il suo ciclo di vita, focalizzare il Team sulle attività con il più alto valore di Business o rischio associato, gestire meglio il Team internamente, organizzare il lavoro nel corso del progetto, comprendere meglio i requisiti e le richieste del Cliente, rilevare e risolvere i problemi e difetti nel codice.

## 1.2 Aspetti degli approcci Agile

### 1.2.1 Approcci allo sviluppo Software Agile

I principali approcci impiegati in un progetto Agile basati sui valori Agile e i principi del Manifesto sono essenzialmente:
- **Extreme Programming (XP)**
	*L'Extreme Programming* è un approccio Agile sviluppato da Kent Beck nel 1999. Nell'XP vengono definiti i seguenti valori che guidano lo sviluppo del prodotto Software: *communication*, *simplicity*, *feedback*, *courage* e *respect*.
	I principi dell'XP che vengono promossi sono *humanity*, *economy*, *mutual benefit*, *self-similarity*, *improvement*, *diversity*, *reflection*, *flow*, *opportunity*, *redudancy*, *failure*, *quality*, *small steps* e *responsability*.
	L'XP fornisce inoltre pratiche concrete di lavoro come *sit together*, *whole-Team*, *informative workspace*, *energized work*, *sustainable pace*, *pair programming*, *User Story*, *weekly* e *quarterly cycles*, *slack*, *ten-minute Build*, *Continuous Integration*, *Test-first programming* e *incremental design*.
	
	Vediamo più nel dettaglio questi aspetti.
	
	I valori dell'Extreme Programming:
	- <u>Communication</u>: comunicazioni diretta *face-to-face* e frequente tra tutti gli Stakeholders del progetto, includendo anche il Cliente.
	- <u>Simplicity</u>: si progetta e si implementa ciò che occorre ora, evitando *over-engineering*.
	- <u>Feedback</u>: fondamentale creare una rete di feedbacks rapidi e frequenti per adattersi ai cambiamenti, innovare o segnalare e correggere difetti.
	- <u>Courage</u>: onestà, saper prendere decisioni difficili e ricominciare se necessario.
	- <u>Respect</u>: ogni membro del Team merita di essere rispettato come essere umano prima che come professionista.
	
	I principi dell'Extreme Programming:
	- <u>Humanity</u>: riconoscere i bisogni delle persone, la necessità di sicurezza e la crescita.
	- <u>Economy</u>: l'investimento deve essere mirato dove c'è ritorno economico, evitando sprechi di risorse.
	- <u>Mutual benefit</u>: ogni pratica e scelta deve portare beneficio a tutte le parti coinvolte, non solo a una.
	- <u>Self-similarity</u>: applicare a diverse scale le stesse tecniche consolidate.
	- <u>Improvement</u>: i processi di lavoro e il prodotto migliorano continuamente imparando dagli sbagli.
	- <u>Diversity</u>: la diversità di competenze, prospettive e opinioni arricchisce il progetto.
	- <u>Reflection</u>: Il Team riflette regolarmente su come sta lavorando (es. *retrospettive*) per individuare aree di miglioramento.
	- <u>Flow</u>: Mantenere un flusso di lavoro continuo evitando interruzioni, colli di bottiglia e lavoro in eccesso.
	- <u>Opportunity</u>: I problemi e i cambiamenti sono opportunità di apprendimento.
	- <u>Redundancy</u>: Una certa ridondanza (es. revisioni incrociate, Test multipli) è una tecnica di Qualità e sicurezza.
	- <u>Failure</u>: Fallire presto aiuta a migliorare come Team.
	- <u>Quality</u>: La Qualità è fondamentale, si punta a un prodotto ben fatto con Test e pratiche che la garantiscano fin dall'inizio.
	- <u>Small steps</u>: Si procede con piccoli passi incrementali più facili da gestire di grandi passi.
	- <u>Responsibility</u>: ogni Stakeholder è responsabile delle proprie scelte e del risultato complessivo. La responsabilità è condivisa ma chiara.
	
	Le tecniche promosse dell'Extreme Programming:
	- <u>Sit together</u>: il Team lavora in uno spazio condiviso per favorire la comunicazione, collaborazione e risoluzione dei problemi.
	- <u>Whole-Team</u>: tutte le competenze necessarie (sviluppatori, Business, Tester, analisti ecc...) fanno parte di un unico Team integrato che condivide obiettivi e responsabilità. 
	- <u>Informative Workspace</u>: lo spazio di lavoro è tale da rendere visibili a tutti lo stato del progetto.
	- <u>Energized Work</u>: si lavora con energia e motivazione, rispettando i ritmi delle persone.
	- <u>Sustainable Pace</u>: il Team mantiene un ritmo di lavoro sostenibile nel tempo e costante.
	- <u>Pair-programming</u>: gli sviluppatori lavorano insieme allo stesso codice in coppia, aumentando notevolmente la Qualità. Lo stesso può essere applicato ai Testers che lavorano in coppia per scrivere più casi di Test e scoprire più difetti.
	- <u>User story</u>: i requisiti sono espressi come "storie brevi" dal punto di vista dell'Utente, che guidano le attività lavorative di analisi, pianificazione, sviluppo e Testing.
	- <u>Weekly & quarterly cycle</u>: il progetto è organizzato in cicli settimanali (pianificazione a breve termine) e trimestrali (visione e obiettivi a medio termine).
	- <u>Slack</u>: margine di tempo libero nella pianificazione per gestire l'imprevedibile.
	- <u>Ten-minute Build</u>: il sistema deve poter essere compilato e Testato in circa dieci minuti, favorendo feedback rapido e frequente.
	- <u>Continuous Integration</u>: il codice viene integrato frequentemente nella Repository principale, con *Build* e Test automatici.
	- <u>Test first programming</u>: pratica di *Test-Driven Development*, in cui prima si realizzano i Test Cases e poi il codice che li soddisfa.
	- <u>Incremental Design</u>: l'architettura Software del prodotto emerge incrementalmente durante lo sviluppo, invece di essere definito completamente in anticipo.

- **Scrum**
	Il framework *Scrum* (dal rugby, traducibile in italiano come "mischia ordinata") è molto popolare nei progetti di sviluppo Software.
	Lo Scrum è stato ideato e formalizzato da Ken Schwaber e Jeff Sutherland nel 1995.

	Lo Scrum è composto dai seguenti elementi portanti:
	- <u>User Story</u>: è una descrizione breve, semplice e centrata sull'Utente di una funzionalità/esigenza del prodotto Software, scritta in linguaggio naturale e comprensibile a tutti gli Stakeholders del progetto.
	- <u>Task</u>: unità di lavoro elementare concreta e definita che un membro del Team deve svolgere per poter completare la User Story.
	- <u>Sprint</u>: l'unità fondamentale del processo Scrum: un ciclo di lavoro iterativo e incrementale di durata fissa (solitamente 2-4 settimane ma possono esserci variazioni) durante il quale il Team sviluppa un incremento di prodotto. Ogni Sprint inizia con uno Sprint Planning e termina con una Sprint Review e Sprint Retrospective.
	- <u>Product Increment</u>: il risultato concreto e tangibile consegnato durante uno Sprint. Si può considerare come la somma di tutte le voci del Product Backlog completate. Deve essere in uno stato "potenzialmente rilasciabile", ovvero utilizzabile dal Cliente anche se non viene effettivamente rilasciato.
	- <u>Product Backlog</u>: l'elenco ordinato e prioritizzato di tutte le funzionalità, requisiti, miglioramenti e correzioni che potrebbero essere necessarie al prodotto. È gestito direttamente dal Product Owner, è dinamico e in continua evoluzione.
	- <u>Sprint Backlog</u>: il sottoinsieme delle voci del Product Backlog selezionate per essere sviluppate durante lo Sprint corrente, insieme al piano dettagliato su come realizzarle. È gestito dal Product Owner e anche dal Development Team.
	- <u>Definition of Done (DoD)</u>: l'insieme condiviso da parte degli Stakeholders di criteri e requisiti che un incremento di prodotto deve soddisfare per essere considerato completato.
	- <u>Timeboxing</u>: il principio secondo cui ogni evento e attività di Scrum ha una durata massima prefissata e non superabile (*timebox*). Se il tempo a disposizione termina, l'attività si conclude comunque, in ogni caso.
	- <u>Transparency</u>: pilastro empirico dove tutti gli aspetti significativi del processo devono essere visibili e comprensibili a chi è responsabile del risultato.

	I ruoli tipici dello Scrum sono i seguenti:
	- <u>Product Owner (PO)</u>: la figura che rappresenta il Cliente all'interno del Team. È responsabile della gestione e della massimizzazione del valore del prodotto, definendo le voci del Product Backlog. È l'unico a poter decidere cosa deve essere sviluppato stabilendo le priorità.
	- <u>Scrum Master</u>: il facilitatore del processo Agile. Aiuta il Team a comprendere e applicare correttamente lo Scrum, rimuove gli ostacoli che impediscono il progresso e protegge il Team da interferenze esterne. Promuove le pratiche dello Scrum.
	- <u>Development Team</u>: il gruppo di professionisti tra sviluppatori, Software Testers, Designers, analisiti ecc...) che realizza concretamente il prodotto. È auto-organizzato e cross-funzionale, decidendo autonomamente come svolgere il lavoro e possiede tutte le competenze necessarie per consegnare un incremento di prodotto potenzialmente rilasciabile alla fine di ogni Sprint. Solitamente è composta dalle 3 alle 9 persone, ma ci sono variazioni. Generalmente, gli Agile Teams sono "piccoli".

	Sebbene l'Agile favorisca Meetings frequenti e informali, lo Scrum prevede anche diverse cerimonie o *Scrum Reviews* ricorrenti nel progetto:
	- <u>Daily Scrum</u>: sincronizzazione quotidiana del Team per aggiornamento dei progressi nel corso dello Sprint.
	- <u>Sprint Review</u>: evento ufficiale a fine Sprint in cui il Team presenta l'incremento di prodotto completato.
	- <u>Sprint Retrospective (Retrospettiva)</u>: evento di chiusura dello Sprint in cui il Team ispeziona come ha lavorato: processi, collaborazione, strumenti. Si identificano miglioramenti concreti da attuare nell'iterazione successiva.
	- <u>Backlog Refinement</u>: Meeting in cui il Team e il Product Owner rivedono, stimano e dettagliano le voci del Backlog in vista dei prossimi Sprints. Supporta il *Release Planning*.
	- <u>Sprint Refinement</u>: pianificazione del prossimo Sprint congelando la baseline delle User Stories da completare, una volta che sono state tutte approvate e stimate. Supporta l'*Iteration Planning*.
    
- **Kanban**
	Il *Kanban* è stato inventato da Taiichi Ohno, un ingegnere capo della Toyota, alla fine degli anni '40 per migliorare l'efficienza produttiva della sua industria automobilistica. Successivamente è stato poi adattato al mondo dello sviluppo Software e della gestione dei progetti (diventando parte del movimento Agile) nei primi anni 2000 grazie a David J. Anderson.
	Il sistema Kanban è un approccio di Management che ha l'obiettivo di visualizzare e ottimizzare il flusso di lavoro all'interno di una *Value-added Chain* (catena del valore aggiunto).
	
	Il Kanban definisce i seguenti strumenti:
	- <u>Kanban Board</u>: la rappresentazione visiva a schermo del flusso di lavoro. Consiste in una bacheca, fisica o digitale, suddivisa in colonne che rappresentano le fasi del processo. Esempi includono "Da fare", "In corso", "In revisione", "Fatto". Ogni attività è rappresentata da una Card che si sposta da una colonna all'altra man mano che avanza nel flusso, rendendo immediatamente visibile lo stato del lavoro, i colli di bottiglia e il carico complessivo.
	- <u>Work-In-Progress Limit</u>: il numero massimo di attività che possono essere presenti contemporaneamente in una determinata fase del flusso (o nell'intero sistema). Questo limite è concordato da tutto il Team e serve a gestire efficacemente il lavoro.
	- <u>Lead Time</u>: il tempo totale che intercorre tra il momento in cui un'attività entra nel sistema (viene inserita nella Kanban Board) e il momento in cui viene completata e consegnata al Cliente. È una metrica fondamentale per valutare le prestazioni del flusso: misura la velocità del sistema dal punto di vista del Cliente. Spesso viene distinto dal _Cycle Time_, che misura invece il tempo da quando il lavoro è effettivamente iniziato a quando è terminato.
<u></u>
	Un esempio semplificato di Kanban Board e di seguito mostrata.


```mermaid
kanban
  todo["To do"]
    id1["Analisi requisiti Cliente"]@{ assigned: 'SW Tester A', priority: 'High' }
    id2["Design interfaccia UX"]@{ assigned: 'SW Developer B', priority: 'Low' }
  inprogress["In progress (WIP: 2)"]
    id3["Sviluppo API autenticazione"]@{ assigned: 'SW Developer C', priority: 'Very High' }
    id4["Configurazione Database"]@{ assigned: 'SW Developer D', priority: 'High' }
  review["In revision (WIP: 1)"]
    id5["Test unitari modulo pagamenti"]@{ assigned: 'SW Tester E', priority: 'High' }
  done["Done"]
    id6["Setup Repository Git"]@{ assigned: 'SW Developer F', priority: 'Low' }
    id7["Definizione architettura"]@{ assigned: 'SW Developer G', priority: 'Very High' }
```


E' importante sottolineare che l'Agile, nella sua essenza, è una **Filosofia**.
In quanto tale, non prescrive pratiche di alcun tipo, ma è una collezione di principi e valori che possono essere applicati al progetto; l'Extreme Programming è una metodologia pratica, un insieme di pratiche tecniche legate all'ingegneria del Software; lo Scrum è un vero e proprio framework che definisce ruoli, eventi, artefatti e regole da applicare; il Kanban è un sistema di gestione del flusso di lavoro che si può applicare al progetto.

**Due metodi ibridi**
	Esistono inoltre numerosi approcci Agile ibridi, che combinano vari aspetti, pratiche e tecniche tra loro dai diversi approcchi Agile.
	Due esempi rilevanti sono lo "*Scrumban*" e il "*Water-Scrum-Fall*".
	Lo *Scrumban* è un approccio ibrido che nasce dall'unione del framework Scrum e il metodo Kanban. Mantiene da Scrum gli elementi strutturali come i ruoli, gli Sprint e gli eventi di pianificazione e retrospettiva, ma adotta da Kanban la Kanban Board, i Work-In-Progress Limits e l'attenzione al flusso continuo.
	Il *Water-Scrum-Fall* è un modello ibrido che combina il tradizionale approccio a cascata (*Waterfall*) con pratiche Scrum, ed è molto diffuso nelle grandi organizzazioni. Nella pratica, il progetto viene incorniciato da fasi iniziali e finali di tipo Waterfall (raccolta requisiti, analisi, pianificazione iniziale e, in chiusura, Test di sistema, integrazione e rilascio formale), mentre la fase centrale di sviluppo viene gestita in modo Agile con lo Scrum.

### 1.2.2 Creazione delle User Stories

Le User Stories sono fondamentali per stabilire quali sono i requisiti (funzionali o non funzionali) del prodotto. In contesto Agile, le User Stories sono scritte insieme da tutti gli Stakeholder del progetto per proiettare i punti di vista del Cliente, degli sviluppatori, dei Testers ecc...
A differenza dei modelli sequenziali, i quali prevedono l'esecuzione di Reviews formali per discutere e approvare i requisiti, in Agile le User Stories vengono realizzate in Meetings più informali e frequenti.

**Criteri di Accettazione**
	Una componente fondamentale di una User Story è il criterio di accettazione.
	Un Criterio di Accettazione (*Acceptance Criterion*) è una condizione esplicita e verificabile che una User Story deve soddisfare perchè possa essere considerata completata è accettata dal Product Owner.
	Una User Story è considerata terminata quando tutti i suoi criteri di accettazione sono soddisfatti.

**Criterio di accettazione vs Definition of Done**
	Attenzione alla differenza tra criterio di accettazione e Definition of Done: i criteri di accettazione sono specifici della singola User Story alla quale si riferiscono e descrivono senza ambiguità quali sono i requisiti specifici che la funzionalità deve soddisfare per poter affermare di averla implementata correttamente e come desiderato dal Product Owner; la Definition of Done è un concetto globale che abbraccia tutte le User Stories, e descrive i criteri di Qualità e le attività standard che ogni voce di lavoro deve soddisfare per poter essere considerata fatta (Done).
	Esempi di DoD includono Test statici sul codice sorgente superati, Test automatici superati, documentazione revisionata, processo di integrazione completato, nessun difetto riscontrato prima del rilascio dell'incremento di prodotto ecc...
	La Definition of Done rientra nella sfera della *Software Quality Assurance* in quanto dà attuazione operativa, a livello di Team e di incremento, agli standard di Qualità del processo.

**Condizione di Test**
	Una condizione di Test (*Test Condition*) è un aspetto verificabile di un componente o sistema Software che viene identificato come base per il Testing.
	Una condizione di Test può essere una funzione, una transazione, una caratteristica, un attributo o un elemento strutturale del Software che può essere Testato, che è oggetto del Testing.

**Condizione di Test vs Criterio di accettazione**
	In contesto Agile, condizioni di Test e criteri di accettazione nella pratica spesso coincidono esprimendo la stessa cosa ma sul piano concettuale bisogna evidenziare che sono due entità completamente diverse.
	<u></u>
	Di seguito le differenze più sostanziose:
		- <u>Scopo</u>: la condizione di Test è un concetto generico legato al Testing, ovvero qualsiasi aspetto verificabile diventa il "bersaglio" dei Test Cases, mentre il criterio di accettazione è un concetto di Business e requisiti, che definisce oggettivamente cosa bisogna ottenere per affermare che una User Story è completa.
		- <u>Origine</u>: la condizione di Test deriva dalla base di Test, quindi requisiti, codice sorgente, rischi identificati, scelte di design, mentre il criterio di accettazione è un accordo tra Stakeholder per accettare le User Stories.
		- <u>Ampiezza</u>: la condizione di Test può riguardare un qualsiasi aspetto del prodotto Software, mentre il criterio di accettazione è tipicamente Business-oriented e riguarda dunque aspetti funzionali/comportamentali del prodotto.
		- <u>Identificazione</u>: la condizione di Test è identificata dal Software Tester, mentre il criterio di accettazione è identificato da tutto l'Agile Team.
		- <u>Test Cases</u>: la condizione di Test è la base di partenza per generare i Test Cases, mentre il criterio di accettazione può supportare i Test Cases.
		- <u>contesto</u>: la condizione di Test è universale e viene definito in tutti i modelli di cicli di vita, mentre il criterio di accettazione è tipico del framework Scrum.
		<u></u>
	Di seguito, una tabella riassuntiva delle differenze.

| Aspetto                        | Condizione di Test                                                                            | Criterio di accettazione                                                    |
| ------------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **Scopo**                      | Definire cosa va verificato tecnicamente                                                      | Definire quando la User Story è completata                                  |
| **Origine**                    | Deriva dalla base di Test (requisiti, codice, rischi, design…)                                | Concordato con tutti gli Stakeholders sulle User Stories                    |
| **Ampiezza**                   | Riguarda qualsiasi aspetto (funzionale, non funzionale, strutturale, white-box, performance…) | Funzionale/comportamentale, orientato al valore di Business                 |
| **Identificazione**            | Software Tester/Test Team                                                                     | Tutti gli Stakeholders collaborando                                         |
| **Relazione con i Test Cases** | È la base diretta per progettare i Test Cases                                                 | Permette di derivare le condizioni di Test, da cui si derivano i Test Cases |
| **contesto**                   | Vale in qualsiasi modello                                                                     | Tipico di Agile-Scrum                                                       |

**Tecnica INVEST**
	Per validare una data User Story, è possibile usare una tecnica a posteriori *checklist-based* detta *INVEST*, proposta da Bill Wake nel 2003.
	<u></u>
	Una User Story deve essere:
		- <u>Independent (indipendente)</u>: la User Story deve poter essere sviluppata e completata in modo autonomo, senza dipendere strettamente da altre storie.
		- <u>Negotiabile (negoziabile)</u>: la User Story non deve essere intesa come un contratto rigido, ma come strumento di comunicazione tra Stakeholders. I dettagli possono essere discussi e raffinati durante la conversazione, lasciando spazio a soluzioni alternative e al dialogo.
		- <u>Valuable (valutabile)</u>: la User Story deve apportare un valore concreto e riconoscibile per l'Utente o il Cliente.
		- <u>Estimable (stimabile)</u>: la User Story deve essere sufficientemente chiara e compresa dal Team per poter essere stimata in termini di sforzo, complessità o tempo.
		- <u>Small (piccola)</u>: la User Story deve avere dimensioni contenute, così da poter essere completata all'interno di un singolo Sprint. Stories troppo grandi vanno necessariamente scomposte in più piccole e facilmente gestibili.
		- <u>Testable (testabile)</u>: la User Story deve poter essere verificata oggettivamente. Devono esistere criteri di accettazione chiari che permettano di determinare se è stata implementata correttamente.

**Card, Conversazione e Conferma**
	Un modello interessante per definire e gestire le User Stories è il *modello 3C* introdotto da Ron Jeffries nel 2001.
	<u></u>
	Una User Story è la combinazione di 3 elementi principali:
		- <u>Scheda (Card)</u>: scheda Testuale che riporta la descrizione della User Story, con identificazione dei requisiti richiesti, criticità, durata di sviluppo prevista e i criteri di accettazione.
		- <u>Conversazione (Conversation)</u>: la "conversazione" è l'atto documentato o puramente verbale di conversazione del Team, in cui il Business, il Team di sviluppo e il Team di Testers dialogano attorno alla User Story aggiungendo dettagli e rifiniture.
		- <u>Conferma (Confirmation)</u>: criteri di accettazione confermati e approvati alla User Story.
<u></u>
	Un esempio di User Story definita usando il modello 3C è di seguito mostrato.


```mermaid
flowchart LR
    subgraph 3C ["<b>Modello 3C - User Story #104</b>"]
        direction TB
        
        subgraph Card ["1. Card"]
            direction TB
            C_Desc["<b>Descrizione</b><br/><br/>Come Utente registrato, voglio<br/> recuperare la password via email,<br/>per accedere al mio account."]
            C_Meta["<b>Stima:</b> 3 <i>Story Points</i><br/><b>Criticità:</b> Alta"]
        end

        subgraph Conv ["2. Conversation"]
            direction TB
            Conv_Note["<b>Note di allineamento (PO, Devs, Testers)</b><br/><br/>• Il link di reset scade dopo 15 minuti.<br/>• Non rivelare se l'email esiste (sicurezza).<br/>• Usare il template email aziendale standard."]
        end

        subgraph Conf ["3. Confirmation"]
            direction TB
            Conf_AC["<b>Criteri di Accettazione (Gherkin)</b><br/><br/>✔ <b>Given</b> un Utente nella pagina di login<br/>✔ <b>When</b> inserisce l'email e clicca 'Recupera'<br/>✔ <b>Then</b> riceve un link valido per 15 minuti
            ✔ <b>And</b> l'Utente può recuperare la password del suo account<br/>"]
        end

        Card ==>|Dialogo & Raffinamento| Conv
        Conv ==>|Definizione Test| Conf
    end

    style Card fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Conv fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Conf fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```


**Epics**
	In generale se una funzionalità desiderata dal Software è complessa o richiede tante iterazioni per implementarla è possibile definire diverse User Stories omogenee/eterogenee tra loro e raggrupparle in un insieme coerente detto *Epic (Epica)*.
	Una *Epic* è un set di User Stories correlate tra loro che non possono essere tutte implementate in una singola iterazione ma necessitano di più iterazioni Agile per poter realizzare e Testare tutte le funzionalità desiderate.
	<u></u>
	Caratteristiche importanti delle Epics sono di seguito listate:
		- <u>Grande ampiezza</u>: descrive un obiettivo o funzionalità complessa, non un dettaglio implementativo come la singola User Story.
		- <u>Stimabile indirettamente</u>: va scomposta finché le User Stories figlie (anche chiamate *User Story Children*) non sono abbastanza piccole da entrare in uno Sprint.
		- <u>Persistente</u>: può attraversare più Sprints e talvolta più Releases.
		- <u>Business-oriented</u>: rappresenta un beneficio per l'Utente finale/Business.
		- <u>Tracciabile</u>: le User Stories figlie restano sempre tracciate all'Epic padre per avere visibilità sull'avanzamento complessivo.
<u></u>
	La gerarchia tipica tra Epic-User Story-Task è molto semplice: le Epics sono collezioni di User Stories, le quali sono scomposte in unità di lavoro da eseguire, ovvero proprio i Tasks.
	<u></u>
	Di seguito un esempio di ramificazione.


```mermaid
flowchart LR
    %% Nodo radice: Epic
    Epic["<b>EPIC</b><br/>Gestione Autenticazione e Profilo Utente"]

    %% Livello 1: User Stories
    US1["<b>User Story 1</b><br/>Come Utente, voglio registrarmi<br/>con email e password"]
    US2["<b>User Story 2</b><br/>Come Utente, voglio effettuare<br/>il login al mio account"]
    US3["<b>User Story 3</b><br/>Come Utente, voglio recuperare<br/>la password dimenticata"]

    %% Collegamenti Epic -> User Stories
    Epic --> US1
    Epic --> US2
    Epic --> US3

    %% Livello 2: Tasks per US1
    T1_1["<b>Task 1.1</b><br/>Creare tabella Utenti su DB"]
    T1_2["<b>Task 1.2</b><br/>Sviluppare API POST /register"]
    T1_3["<b>Task 1.3</b><br/>Creare form UI registrazione"]

    US1 --> T1_1
    US1 --> T1_2
    US1 --> T1_3

    %% Livello 2: Tasks per US2
    T2_1["<b>Task 2.1</b><br/>Implementare generazione token JWT"]
    T2_2["<b>Task 2.2</b><br/>Creare schermata UI di login"]

    US2 --> T2_1
    US2 --> T2_2

    %% Livello 2: Tasks per US3
    T3_1["<b>Task 3.1</b><br/>Configurare servizio invio email"]
    T3_2["<b>Task 3.2</b><br/>Sviluppare endpoint reset password"]
    T3_3["<b>Task 3.3</b><br/>Scrivere Test unitari flusso reset"]

    US3 --> T3_1
    US3 --> T3_2
    US3 --> T3_3

    %% Stili per distinguere i livelli gerarchici
    classDef epicStyle fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#000
    classDef usStyle fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000
    classDef taskStyle fill:#f5f5f5,stroke:#616161,stroke-width:1px,color:#000

    class Epic epicStyle
    class US1,US2,US3 usStyle
    class T1_1,T1_2,T1_3,T2_1,T2_2,T3_1,T3_2,T3_3 taskStyle

```


<u></u>
	Alcuni frameworks avanzati Agile possono anche introdurre altri livelli gerarchici o di diversa funzione oltre a Epic, User Story e Task.

### 1.2.3 Retrospettive

La *Retrospettiva* (*Retrospective*) è un Meeting che si svolge al termine di ogni iterazione Agile per discutere cosa ha funzionato, cosa può essere migliorato e come incorporare i miglioramenti e mantenere i successi nelle iterazioni future, coprendo processo, persone, organizzazione, relazioni e strumenti.
Svolte regolarmente e seguite da azioni di follow-up appropriate, sono fondamentali per l'autorganizzazione e il miglioramento continuo di sviluppo e Testing, e possono portare a decisioni di miglioramento legate al Testing (efficacia e produttività, Qualità dei Test Cases, soddisfazione del Team) oltre che a indirizzare la testabilità di applicazioni, User Stories, funzioni o interfacce e a guidare il Testing tramite la *Root Cause Analysis* dei difetti.
Il Team deve implementare solo pochi miglioramenti per iterazione per un miglioramento continuo sostenibile, mentre tempistiche e organizzazione dipendono dalla metodologia Agile seguita, con rappresentanti di Business e Team di sviluppo/Testing che partecipano come partecipanti e un facilitatore che organizza ed esegue il Meeting (in alcuni casi possono essere invitati altri partecipanti).
I Testers dovrebbero svolgere un ruolo importante portando il loro punto di vista unico, poiché il Testing avviene in ogni Sprint e contribuisce in modo determinante al successo e tutti i membri del Team possono contribuire sia alle attività di Testing che a quelle non di analisi e sviluppo, il tutto in un ambiente professionale caratterizzato da fiducia reciproca, con attributi di successo uguali a quelli di ogni altra Agile Review.

### 1.2.4 Continuous Integration

La *Continuous Integration* è una pratica di sviluppo Software in cui gli sviluppatori integrano frequentemente le proprie modifiche di codice in un Repository condiviso e configurato, attraverso un workflow automatizzato.
Ogni integrazione viene verificata automaticamente tramite una *Build* e l'esecuzione di Test automatici (in particolare Unit Tests e Test di integrazione) in un ambiente dedicato.

**Build**
	Per *Build* si intende il processo automatico che trasforma il codice sorgente in un artefatto eseguibile o distribuibile, comprendendo come minimo la compilazione del codice (se il linguaggio lo richiede), la risoluzione delle dipendenze, l'esecuzione di Unit Tests e Integration Tests e il packaging dell'artefatto.
	Poiché gli sviluppatori integrano il proprio lavoro effettuando Builds ed eseguendo i Test in modo regolare, i difetti vengono rilevati molto rapidamente, e ciò consente un feedback rapidissimo sul Product Increment.

**Continuous Integration Process**
	Quando viene eseguita una modifica, il processo di CI svolge le seguenti attività automatizzate:
		- <u>Analisi statica del codice</u>: esecuzione dell'analisi statica e reporting dei risultati.
		- <u>Compilazione</u>: compilazione e linking del codice, con generazione dei file eseguibili.
		- <u>Unit Test</u>: esecuzione degli Unit Tests, verifica della copertura e reporting dei risultati.
		- <u>Deploy</u>: installazione del pacchetto nell'ambiente di Test o di pre-produzione.
		- <u>Testing di integrazione</u>: esecuzione dei Test di integrazione e reporting dei risultati.
		- <u>Reporting</u>: pubblicazione dello stato di tutte queste attività in un luogo visibile e condiviso, oppure tramite e-mail al Team.

Una buona copertura dei Test di non regressione automatizzati aiuta a supportare la Build di sistemi grandi e integrati.
Quando il Regression Testing è automatizzato, i Tester Agile sono liberi di concentrarsi sul Testing manuale delle nuove funzionalità e delle modifiche implementate, nonché sui Test di conferma delle correzioni dei difetti.
Oltre ai Test automatizzati, le organizzazioni che adottano la Continuous Integration utilizzano tipicamente strumenti di Build per implementare un controllo di Qualità (*Quality Control*) continuo.
Oltre a eseguire Unit Tests e Test di integrazione, tali strumenti possono eseguire Test statici e dinamici aggiuntivi, misurare e profilare le prestazioni, estrarre e formattare la documentazione dal codice sorgente e facilitare i processi manuali di Quality Assurance.

Di seguito viene riportato uno schema basilare del Workflow automatizzato della Continuous Integration.


```mermaid
flowchart TD
    
    A([Sviluppatore modifica il codice sorgente]) --> B[Commit & Push sul Repository condiviso]

    B --> |Trigger della CI| D[1. Analisi statica del codice]

    D -->|Successo| E[2. Compilazione & Linking]
    D -->|Fallimento| F1[Scarsa Qualità del codice]

    E -->|Successo| G[3. Unit Tests & Copertura]
    E -->|Fallimento| F2[Errore di compilazione]

    G -->|Successo| H[4. Deploy in ambiente di pre-produzione]
    G -->|Fallimento| F3[Unit Tests falliti]

    H -->|Successo| I[5. Integration Tests]
    H -->|Fallimento| F4[Errore di deploy]

    I -->|Successo| J[6. Reporting dello stato]
    I -->|Fallimento| F5[Integration Tests non superati]

    J --> K([Tutti i controlli superati: artefatto pronto al Deploy e feedback al Team])
    F1 --> L([Integrazione bloccata e feedback al Team])
    F2 --> L
    F3 --> L
    F4 --> L
    F5 --> L

    K -. nuovo ciclo .-> A
    L -. correzione .-> A

    classDef step fill:#ffffff,stroke:#1f4e79,stroke-width:2px,color:#1f4e79;
    classDef ok fill:#ffffff,stroke:#1e7b34,stroke-width:2px,color:#1e7b34;
    classDef ko fill:#ffffff,stroke:#a93226,stroke-width:2px,color:#a93226;
    classDef entry fill:#f2f2f2,stroke:#333333,stroke-width:2px,color:#333333;
    classDef blocked fill:#ffffff,stroke:#a93226,stroke-width:2px,stroke-dasharray:4 3,color:#a93226;

    class B entry;
    class D,E,G,H,I,J step;
    class K ok;
    class F1,F2,F3,F4,F5 ko;
    class L blocked;
```


**Vantaggi della Continuous Integration**
	La Continuous Integration può dare i seguenti benefici.
		- <u>Individuazione rapida di problemi</u>: permette di rilevare in anticipo ed eseguire più facilmente la *Root Cause Analysis* di problemi nell’integrazione e in modifiche inconsistenti tra loro.
		- <u>Feedback rapido e regolare</u>: fornisce al Team un feedback regolare sulla correttezza del codice e sulle decisioni prese per migliorare la Qualità e i Tests.
		- <u>Conservazione del prodotto</u>: mantiene per un giorno la versione Software sviluppata che deve essere Testata.
		- <u>Regressione ridotta</u>: riduce il rischio di regressione associato al refactoring del codice grazie alla veloce ripetizione dei Tests dopo ogni piccola modifica.
		- <u>Fiducia nel prodotto</u>: fornisce confidenza che ogni sviluppo implementato quotidianamente sia basato su solide fondamenta.
		- <u>Progressi tangibili</u>: rende visibili i progressi rispetto al completamento dell’incremento di prodotto.
		- <u>Integrazione incrementale</u>: elimina i rischi di schedulazione associati all’integrazione *big-bang* (integrazione dei componenti in cui tutti i moduli vengono unificati in un'unica soluzione solo alla fine del processo di sviluppo, senza steps incrementali).
		- <u>Software disponibile</u>: fornisce durante tutto lo Sprint disponibilità continua di Software eseguibile per il Testing.
		- <u>Workflow automatizzato</u>: riduce le attività ripetitive del Testing manuale.

**Svantaggi dell Continuous Integration**
	Anche la Continuous Integration non è immune a rischi e problematiche, come elencato di seguito.
		- <u>Complessità degli strumenti</u>: devono essere introdotti e manutenuti strumenti di Continuous Integration e Configuration Management, i quali generalmente sono piuttosto complessi e richiedono personale specializzato ed esperto.
		- <u>Processo ben definito</u>: il processo di Continuous Integration deve essere definito e stabilito.
		- <u>Test Automation costosa</u>: la Test Automation richiede molte risorse e può essere complesso da avviare a inizio progetto.
		- <u>Copertura massima</u>: una copertura totale dei Tests non è opzionale.
		- <u>Fiducia eccessiva</u>: il Team a volte può fare un eccessivo affidamento sugli Unit Tests ed eseguono troppi pochi Test di sistema e di accettazione.

### 1.2.5 Pianificazione della Release e Pianificazione dell'Iterazione

Nei progetti Agile Il *Project Planning* è attuato su due livelli organizzativi: la pianificazione dei rilasci (*Release Planning*), di lungo periodo, e la pianificazione delle iterazioni (*Iteration Planning*), di breve periodo.

**Release Planning**
	La pianificazione della Release prevede il rilascio del prodotto Software in ambiente di produzione e a disposizione degli utenti finali, prendendo un orizzonte temporale di lunga durata.
	<u></u>
	La pianificazione di una Release prevede diverse attività:
		- Definizione, pulizia e reworking del Product Backlog.
		- Raffinamento delle User Stories più grandi in più piccole e gestibili.
		- Prioritizzazione delle User Stories per la Release.
		- Realizzazione di un Test Plan, che definisce la strategia di Test globale per il progetto.
		- Identificazione dei rischi di progetto e di prodotto.
		- Stima dell'effort totale per la Release.
	<u></u>
	 Il contributo dei Testers al Release Planning è importante in quanto permettono di definire User Stories testabili includendo i criteri di accettazione, partecipano all'analisi dei rischi evidenziando i rischi di Qualità, stimano l'effort per il Testing associato alle User Stories, definiscono i livelli di Test e pianificano le attività nel Test Plan.

**Iteration Planning**
	La pianificazione dell'iterazione inizia dopo il Release Planning e copre tutte le attività da eseguire per la singola iterazione corrente.
	<u></u>
	L'Iteration Planning prevede diverse attività:
		- Realizzazione dello Sprint Backlog.
		- Elaborazione delle User Stories e analisi del rischio.
		- Stima del lavoro necessario per completare lo Sprint.
		- Suddivisione delle User Stories in Task.
	<u></u>
	Il contributo dei Testers anche qui è molto importante, in quanto partecipano all'analisi dei rischi delle User Stories, valutano la testabilità delle User Stories, creano Test di accettazione, partecipano alla divisione delle User Stories in Task, stimano l'effort dello Sprint e supportano la Test Automation.

**I Delta del Planning**
	Un Release Plan o un Iteration Plan è dinamico: i cambiamenti sono inevitabili nel corso del progetto, e possono avere natura esogena, come scoperta di nuovi mercati e opportunità, nuovi competitor, problemi di Business che possono modificare obiettivi e/o date della release..., o endogena, come capacità di rilascio, velocità, problemi tecnici...
	Le modifiche possono comportare diverse nuove sfide al Test Team, in quanto devono comprendere il quadro generale della Release ai fini della pianificazione dei Test, avere disponibile una base di Test e un oracolo adeguati in ogni iterazione, ricevere le informazioni richieste in anticipo e gestire la modifica secondo i principi Agile.

# 2. Principi, regole e processi fondamentali del Testing Agile

## 2.1 Le differenze tra il Testing nell'approccio tradizionale e il Testing nell'approccio Agile

### 2.1.1 Attività di Test e sviluppo

Per capire bene il Testing quando si lavora con approccio Agile, si deve innanzitutto osservare le differenze chiave tra il ciclo di vita del Software tradizionale (*Waterfall*) e quello Agile.

La figura seguente mostra il workflow basilare di un modello sequenziale:


```mermaid
flowchart LR
    PLN["Project Planning"] --> REQ["Analisi dei<br>Requisiti"]
    REQ --> DES["Progettazione<br>Design"]
    DES --> DEV["Sviluppo /<br>Implementazione"]
    DEV --> INT["Integrazione<br>del Sistema"]
    INT --> TST["Testing Finale<br>Verifica e Validazione"]
    TST --> REL["Rilascio Unico<br>del Software"]

    classDef planning fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b
    classDef execution fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#4a148c
    classDef Testing fill:#ffebee,stroke:#d32f2f,stroke-width:2px,color:#b71c1c
    classDef release fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20

    class PLN,REQ,DES planning
    class DEV,INT execution
    class TST Testing
    class REL release
```


L'approccio sequenziale è molto semplice: si parte con ordine con il processo Planning del progetto, segue l'analisi dei requisiti e la progettazione dell'architettura del prodotto, segue poi il processo di implementazione vera e propria del codice, si integra il Software con l'hardware target, e solo adesso viene eseguito il Testing del sistema.
Una volta eseguite tutte le attività di verifica e validazione, viene effettuato un unico rilascio del prodotto, completo di tutte le funzionalità.
Per poter procedere da un processo all'altro è necessario soddisfare precisi criteri di ingresso e di uscita, che vengono verificati durante le Software Reviews formali tra gli Stakeholders.
Tra questi criteri compare la redazione di documentazione corposa e dettagliata, che viene ispezionata prima e durante un Software Review.

La figura seguente invece mostra il workflow dell'approccio Agile.


```mermaid
flowchart LR
    RP["Pianificazione<br>della Release"] --> I1

    %% Sequenza delle Iterazioni
    subgraph I1 ["Iterazione 1"]
        direction LR
        IP1["Pianificazione<br>Iterazione<br>(Ambito & User Story)"] --> DEV1["Sviluppo /<br>Implementazione"]
        IP1 --> INT1["Integrazione<br>Continua"]
        IP1 --> TST1["Testing<br>Continuo"]
        
        DEV1 & INT1 & TST1 --> REL1["Rilascio Software<br>Funzionante (Valore)"]
    end

    I1 --> I2

    subgraph I2 ["Iterazione 2"]
        direction LR
        IP2["Pianificazione<br>Iterazione<br>(Ambito & User Story)"] --> DEV2["Sviluppo /<br>Implementazione"]
        IP2 --> INT2["Integrazione<br>Continua"]
        IP2 --> TST2["Testing<br>Continuo"]
        
        DEV2 & INT2 & TST2 --> REL2["Rilascio Software<br>Funzionante (Valore)"]
    end

    I2 --> I3["... Iterazioni Successive ..."]
    I3 --> I4["Release"]

    %% Stili per rendere chiara la sovrapposizione e gli output
    classDef planning fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b
    classDef parallel fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
    classDef release fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20

    class RP,IP1,IP2 planning
    class DEV1,INT1,TST1,DEV2,INT2,TST2 parallel
    class REL1,REL2 release
```


La differenza è radicale: invece di eseguire tutti i processi uno alla volta seguendo l'ordine preciso, il lavoro complessivo viene suddiviso in iterazioni brevi, e si rilascia Software Testato e funzionante, che soddisfa certi requisiti, più frequentemente fino ad arrivare al completamento nell'ultima iterazione pianificata.
Inoltre, dato il dinamismo delle iterazioni, l'Agile predilige documentazione più essenziale e leggera rispetto al modello tradizionale.

Per quanto riguarda il Testing dunque, nell'approccio tradizionale il prodotto viene sottoposto a controllo Qualità solo alla fine del suo ciclo di vita, mentre nell'approccio Agile il prodotto cresce incrementalmente e viene Testato continuamente, durante tutte le iterazioni.

Un'ulteriore componente fondamentale del Testing in ambito Agile è l'automatizzazione: la Test Automation a tutti i livelli di Test viene eseguita in molti Teams Agile e una percentuale maggiore del Testing manuale tende a essere eseguita utilizzando tecniche basate sull'esperienza e basate sui difetti, come attacchi Software, Testing esplorativo ed *Error Guessing*.
i Software Testers si focalizzano sulla creazione dei Test automatizzati di integrazione, di sistema e di integrazione di sistemi.
Nei progetti Agile inoltre si fa massiccio uso della Test Automation per realizzare Tests di non regressione che possano coprire il maggior numero di funzionalità possibili prima di rilasciare il Product Increment in ambiente di Produzione.

### 2.1.2 Prodotti di lavoro

La documentazione tipica di un progetto in modalità Agile, utile dalla prospettiva dei Software Testers, può essere di tre tipologie distinte:
- <u>Documentazione Business-oriented</u>: specifiche requisiti, User Stories, manuali per Utente...
- <u>Documentazione tecnica</u>: architettura Software, interfacce interne/esterne, databases utilizzati...
- <u>Documentazione Testware</u>: Software Test Plan, Test Description, Test Reports, metriche...

In Agile, la documentazione è "tanto quanto basta".
Il focus deve essere sul prodotto Software come dichiarato nel Manifesto.

### 2.1.3 Livelli di Test

Per *livello* di Test si intende un'unità organizzativa e concettuale del processo di verifica, che identifica l'entità Testata, la granularità architettonica interessata, l'esecutore del Test e gli obiettivi da raggiungere in una specifica fase del ciclo di vita del Software.

I livelli dei Tests più riconosciuti sono elencati e descritti, in termini generali, di seguito.
- <u>Unit Testing</u>: verifica del singolo elemento base di codice (funzione, metodo, procedura, classe) in isolamento dal resto del sistema. L'obiettivo è accertare che l'unità implementi correttamente la sua specifica dettagliata, spesso tramite tecniche *white-box* e l'uso di _stub_ e _driver_ per simulare le dipendenze. È tipicamente responsabilità degli sviluppatori e si colloca al livello più basso di granularità.
- <u>Component Testing</u>: verifica di un componente Software, inteso come un'unità aggregata e coesa (modulo, package, classe complessa) testabile a sé stante, con la sua interfaccia pubblica e il suo comportamento osservabile. Nel glossario ISTQB, il Component Testing è spesso usato come sinonimo di Unit Testing ma in senso lato indica il Test di un componente coeso in isolamento.
- <u>Integration Component Testing</u>: verifica delle interazioni e interfacce tra componenti all'interno dello stesso sistema o sottosistema. L'obiettivo è accertare che i componenti, una volta combinati, cooperino correttamente eseguendo scambio dati, rispettando i protocolli di comunicazione e/o contratti d'interfaccia e rispettando flussi di controllo. Si esegue con diverse strategie come *top-down*, *bottom-up*, *sandwich* o *big-bang*, ed è il livello in cui emergono i difetti d'interfaccia che il Test di componente non può rilevare.
- <u>System Testing</u>: verifica del sistema completo e integrato nel suo insieme, rispetto ai requisiti di sistema funzionali e non. L'obiettivo è validare il comportamento *End-to-End* del sistema nella sua interezza, in un ambiente il più possibile rappresentativo di quello operativo. È tipicamente eseguito da un Team di Test indipendente con tecniche prevalentemente *black-box*, e comprende anche Test non funzionali.
- <u>Integration System Testing</u>: verifica delle interazioni tra sistemi o sotto-sistemi distinti, come a esempio applicazioni diverse, servizi, sistemi esterni, API di terze parti. L'obiettivo è accertare che sistemi eterogenei sviluppati separatamente comunichino e cooperino correttamente a livello di interfacce, protocolli, formati dati e flussi *End-to-End*.
- <u>Acceptance Testing</u>: verifica del sistema rispetto ai bisogni e ai requisiti dell'Utente/Cliente per decidere se è accettabile per il rilascio. È un Test di validazione oltre che di verifica. È eseguito da utenti finali, Cliente o committente (o loro rappresentanti in alternativa) e si articola in forme come *User Acceptance Testing (UAT)*.

**System Testing vs Acceptance Testing**
	Sebbene possano sembrare molto simili, il System Testing e l'Acceptance Testing sono due livelli molto diversi.
	<u></u>
	Di seguito, le principali differenze tra loro:
		- <u>Prospettiva e Focus</u>: il System Testing intende verificare a livello funzionale e non l'intero sistema rispetto ai requisiti, mentre l'Accepting Testing mira a verificare che il sistema soddisfi i bisogni reali dell'Utente.
		- <u>Responsabile e ambiente:</u> il System Testing è eseguito dai Software Testers in un ambiente controllato con dati di Test simili a quelli reali, mentre l'Acceptance Testing è eseguito dal Business o l'Utente finale direttamente in ambiente di Produzione. In tal caso l'esito è anche binario in quanto il prodotto viene o rifiutato o accettato.
		- <u>Base di test</u>: per il System Testing, la documentazione minima necessaria per definire i Test Cases sono i requisiti e le specifiche tecniche. Per l'Acceptance Testing, sono i criteri di accettazione e le aspettative dell'Utente.
		- <u>Tipi di test e scenari</u>: nel System Testing si eseguono Test *End-to-End* sulle funzionalità e le interfacce, e si valutano tutte le caratteristiche di Qualità del prodotto. Nell'Acceptance Testing, vengono eseguiti scenari reali di utilizzo, processi di lavoro e test *black-box* orientati all'Utente.
<u></u>
	Di seguito, una tabella che riassume le differenze chiave:

| Aspetto                    | **System Testing**                                                               | Acceptance Testing                                                                                    |
| -------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Obiettivo**              | Verificare che il sistema completo funzioni correttamente e soddisfi i requisiti | Verificare che il sistema sia accettabile per l'Utente/Cliente e soddisfi le sue esigenze di Business |
| **Chi esegue**             | Software Tester/Test Team                                                        | Utente finale/Business                                                                                |
| **Prospettiva**            | Tecnica - conformità ai requisiti e alle specifiche                              | Business/Utente -  idoneità all'uso reale del prodotto                                                |
| **Domanda a cui risponde** | "Il sistema funziona come specificato?"                                          | "Il sistema fa ciò che l'Utente/Cliente si aspetta e ne ha bisogno?"                                  |
| **Base di test**           | Requisiti di sistema, specifiche, Design                                         | Criteri di accettazione, requisiti di Business, bisogni Utente                                        |
| **Ambiente**               | Verosimile a quello di produzione, con dati fittizi                              | Ambiente di produzione con dati realistici                                                            |
| **Momento**                | Dopo i test di integrazione, prima dell'accettazione finale dell'Utente          | Ultima fase, prima del rilascio                                                                       |
| **Esito**                  | Difetti tecnici e non-conformità                                                 | Accettazione o rifiuto del sistema                                                                    |

Nei modelli di cicli di vita sequenziali i livelli di Test sono definiti in modo che i criteri di uscita da un processo di Testing diventano i criteri di ingresso del processo di Testing successivo.


```mermaid
flowchart LR
    UT["Unit Testing"] -->|"exit → entry"| CT["Component Testing"]
    CT -->|"exit → entry"| IT["Integration Testing"]
    IT -->|"exit → entry"| ST["System Testing"]
    ST["System Testing"] --> |"exit → entry"| UAT["Acceptance Testing"]

    classDef Test fill:#e3f2fd,stroke:#1565c0,color:#000
    class UT,CT,IT,ST,UAT Test
```


In Agile, invece, i livelli di Test si sovrappongono tra loro durante l'iterazione e non si applicano regole precise.
Ancora più in generale, si può dire che non esiste un ordine preciso prefissato delle attività in Agile.
I livelli di Test si possono anche sovrapporre all'analisi dei requisiti, alla scrittura del codice sorgente, durante le analisi del sistema ecc...


```mermaid
flowchart TB
    subgraph INC["Incremento / Iterazione (stesso periodo di tempo)"]
        direction LR
        UT["Unit Testing"]
        CT["Component Testing"]
        IT["Integration Testing"]
        ST["System Testing"]
        UAT["Acceptance Testing"]
    end

    classDef Test fill:#e3f2fd,stroke:#1565c0,color:#000
    class UT,CT,IT,ST,UAT Test
```

### 2.1.4 Test Management e Configuration Management

I progetti Agile richiedono un uso intensivo di strumenti automatizzati per sviluppare, Testare e gestire il Software: gli sviluppatori utilizzano analisi statica, unit Test e strumenti di copertura del codice, rilasciando continuamente codice sorgente e Tests in un *Configuration Management System* tramite check-in, con Builds automatizzate e frameworks di Test che abilitano la Continuous Integration, l'analisi statica e gli unit Test eseguiti ripetutamente a ogni nuovo check-in.
Tali Tests automatizzati possono includere anche Test funzionali a livello di integrazione e di sistema, realizzati con Test harness funzionali, strumenti commerciali o open-source per l'interfaccia Utente e integrati nel framework di Continuous Integration.
Poiché alcuni Test funzionali sono più lunghi, essi vengono spesso separati dagli unit Tests ed eseguiti meno frequentemente (ad esempio gli unit Tests a ogni check-in, i Test funzionali ogni pochi giorni).
Uno degli obiettivi è confermare che la Build sia funzionante e installabile: se un Test automatizzato fallisce, il Team deve correggere il difetto entro il check-in successivo, il che richiede un investimento in report dei Test in tempo reale che offrano buona visibilità sui risultati.
Questo approccio riduce i costosi e inefficienti cicli di *build-install-fail-rebuild-reinstall* tipici di molti progetti tradizionali, poiché le modifiche che fanno fallire la Build o causano errori di installazione vengono rilevate rapidamente, e gli strumenti di automazione dei Test e delle Build aiutano a gestire il rischio di regressione legato ai frequenti cambiamenti dei progetti Agile.
Tuttavia, affidarsi eccessivamente ai soli unit Test automatizzati può essere problematico, poiché essi hanno spesso un'efficacia limitata nel rilevare difetti rendendo comunque necessari Tests automatizzati a livello di integrazione e di sistema.

### 2.1.5 L'indipendenza nel Software Testing

Nel Software Testing, *l'indipendenza* è il grado di separazione tra la figura che scrive il codice e il Tester che compie le attività di verifica e validazione.
Ancora più in generale, si può anche definire come il grado di separazione tra la figura che realizza un qualche artefatto di lavoro (più ampio del solo codice, artefatto comprende anche documentazione e qualsiasi altro prodotto) e la risorsa che lo analizza e lo Testa.

In termini generali, l'ISTQB definisce 4 livelli di indipendenza come elencati di seguito:
- <u>Livello 0</u>: nessuna indipendenza. I Tests sono eseguiti dallo stesso autore del codice. Questo è tipico quando gli sviluppatori stessi eseguono unit Tests sul loro stesso codice.
- <u>Livello 1</u>: bassa indipendenza. I Tests sono eseguiti da uno sviluppatore diverso dallo sviluppatore del codice, ma appartenente al suo stesso Team di sviluppo. Al livello 1, non ci sono ancora figure specializzate nel Testing.
- <u>Livello 2</u>: indipendenza media. I Tests sono eseguiti da Software Testers che lavorano in un Team separato da quello di sviluppo, ma appartenente sempre alla stessa organizzazione (stessa azienda).
- <u>Livello 3</u>: indipendenza alta. I Tests sono eseguiti da Software Testers esterni all'organizzazione, che fanno parte di un Test Team totalmente esterno. I Software Testers sono ingaggiati per mezzo di un contratto ed eseguono le attività di Testing in accordo con le linee del progetto.

L'indipendenza è importante in quanto Software Testers più "lontani" dal Team di sviluppo trovano maggiori difetti rispetto agli sviluppatori stessi che Testano i loro risultati, almeno in linea di principio.
Tuttavia, l'indipendenza crea un importante problema: all'aumentare del livello, la comunicazione diviene meno diretta e meno efficace, e ciò porta con sè numerosi rischi.

Si consideri che la scala fornita è una buona base generale che descrive in maniera sufficiente il concetto di indipendenza. Molto spesso però è possibile trovare scale più raffinate, in base al contesto in cui ci si trova.
Ad esempio, si potrebbe definire un ulteriore livello in cui a eseguire i Tests sono un Test Team dell'organizzazione del Customer stesso.
In conTesti Safety-Critical si potrebbe definire un ulteriore livello per indicare che una società totalmente estranea all'organizzazione di riferimento conduca certe attività di verifica e validazione per il rilascio di certificazioni (es. *DO-178C*).

## 2.2 Stato del Testing nei progetti Agile

### 2.2.1 Comunicare lo stato del Testing

Nei Teams Agile si ha Software incrementato e funzionante alla fine di ogni iterazione.
Per sapere quando si raggiunge l'obiettivo, occorre monitorare l'avanzamento di tutti i *Work Items* (ovvero i prodotti di lavoro) sia nell'iterazione sia nella Release.
I Software Testers registrano e comunicano lo stato attraverso diversi strumenti, poi condivisi con il resto del Team.
Lo stato viene diffuso tramite dashboards, wiki, e-mails o verbalmente negli stand-up meeting. Alcuni strumenti generano automaticamente gli status report dai risultati dei Test e dall'avanzamento delle attività, aggiornando da soli dashboard ed e-mail (ad esempio quando i Test automatici di non regressione terminano).
I grafici burndown mostrano la quantità di lavoro rimanente rispetto al tempo previsto, per la Release e per ogni iterazione.
Le Task boards Agile offrono una rappresentazione visiva istantanea e dettagliata dello stato del Whole-Team, Test inclusi: Story Cards, Tasks di sviluppo, Tasks di Test e altri Tasks vengono spostati tra le colonne *to do → work in progress → verify → done*.
L'Agile Team esamina regolarmente la Task Board (spesso durante gli stand-up meetings) per verificare che i Tasks avanzino a velocità accettabile. Qualunque problema viene segnalato, discusso e risolto.
Per migliorare la Qualità molti Agile Teams raccolgono feedback tramite *survey* sulla soddisfazione del Cliente, e affiancano metriche classiche come tasso di Test falliti/superati, tassi di rilevamento difetti, risultati di Test confermativi e di regressione, densità dei difetti, numero di difetti rilevati e corretti, copertura di requisiti, rischi e codice.
La regola fondamentale è che le metriche devono essere rilevanti e utili al processo decisionale, mai usate per premiare, punire o isolare un membro del Team.

**Burndown vs Burnup Charts**
	Un Burndown chart mostra la quantità di lavoro rimanente nell'iterazione rispetto al tempo rimasto per completarla.
	Un Burnup chart invece è il grafico complementare del Burndown, in quanto mostra la quantità di lavoro completata nell'iterazione rispetto al tempo rimasto per completarla del tutto.
	Da qui, i nomi Burndown e Burnup dei due diagrammi.
<u></u>
	Un esempio di Burndown Chart è mostrato di seguito. In giallo viene rappresentato l'andamento reale dello Sprint, mentre in blu l'andamento ideale in cui tutte le attività vengono completate in maniera costante giorno per giorno.


```mermaid
xychart-beta
    title "Sprint Burndown Chart"
    x-axis "Giorno dello Sprint" [G0, G1, G2, G3, G4, G5, G6, G7, G8, G9, G10]
    y-axis "Lavoro Rimanente (Story Points)" 0 --> 45
    line "Andamento Ideale" [40, 36, 32, 28, 24, 20, 16, 12, 8, 4, 0]
    line "Lavoro Rimanente Reale" [40, 38, 35, 35, 28, 22, 15, 12, 6, 2, 0]
```


La controparte Burnup Chart è mostrata di seguito.


```mermaid
xychart-beta
    title "Sprint Burnup Chart"
    x-axis "Giorno dello Sprint" [G0, G1, G2, G3, G4, G5, G6, G7, G8, G9, G10]
    y-axis "Story Points" 0 --> 50
    line "Andamento Ideale" [0, 4.5, 9, 13.5, 18, 22.5, 27, 31.5, 36, 40.5, 45]
    line "Lavoro Completato" [0, 2, 5, 5, 12, 18, 25, 28, 34, 40, 45]
```


### 2.2.2 Gestire il rischio di regressioni

Nel contesto Agile, il prodotto cresce iterazione dopo iterazione e con esso anche l'ambito del Testing: non basta più verificare le modifiche apportate nell'iterazione corrente, ma occorre assicurarsi che nessuna regressione sia stata introdotta nelle funzionalità sviluppate e Testate in precedenza.
Il rischio di regressioni è elevato proprio perché il codice viene modificato intensamente da una versione all'altra e, in ossequio al principio di rispondere al cambiamento, si interviene anche su funzionalità già rilasciate per soddisfare nuove esigenze di Business.
Per mantenere la velocità senza accumulare debito tecnico, diventa quindi imprescindibile investire nell'automazione dei Test a tutti i livelli il prima possibile, e mantenere aggiornati ad ogni iterazione tutti gli asset del Test (Test automatizzati, Test Case manuali, dati di Test e altri artefatti), conservandoli preferibilmente in uno strumento di Configuration Management che garantisca controllo delle versioni, accesso facilitato per tutto il Team e conservazione dello storico.
La ripetizione completa di tutti i Test è raramente possibile, soprattutto in progetti con scadenze strette. Di conseguenza, i Testers devono ritagliarsi in ogni iterazione il tempo per rivedere i Test Cases manuali e automatizzati delle iterazioni precedenti e di quella corrente, selezionando i candidati per la suite di regression Test ed eliminando quelli non più rilevanti.
I Tests scritti nelle prime iterazioni quasi sicuramente perdono valore quando le funzionalità cambiano o se ne aggiungono di nuove.
Durante i meetings, i membri dell'Agile Team dovrebbero valutare anche l'adeguatezza all'automazione, con l'obiettivo di automatizzare il maggior numero possibile di Tests.
I regression Tests automatizzati riducono il rischio con uno sforzo minore rispetto al Testing manuale e questo sforzo risparmiato consente ai Testers di approfondire le nuove funzionalità dell'iterazione corrente.
È cruciale che i Testers sappiano identificare e aggiornare rapidamente i Test Cases delle iterazioni o Release precedenti impattati dalle modifiche attuali.
Già in fase di pianificazione della release va definito come il Team progetta, scrive e memorizza i Test Cases, adottando in anticipo buone pratiche applicate in modo consistente, perché tempi di Testing più brevi e modifiche costanti amplificano l'impatto di pratiche scadenti.
L'automazione a tutti i livelli consente ai Team Agile di ottenere feedback rapido sulla Qualità del prodotto, e Test automatizzati ben scritti costituiscono persino una documentazione dinamica delle funzionalità del sistema: verificando Test e risultati nel Configuration Management e allineati con il versioning delle Builds, è possibile riesaminare in qualsiasi momento cosa è stato Testato e con quali esiti per ogni Build.
Gli Unit Tests automatizzati vengono eseguiti prima del check-in del codice nella mainline per evitare che le modifiche rompano la Build, e non si dovrebbe fare check-in finché non sono tutti verdi così da non rallentare il progresso del Whole-Team; essi danno però feedback immediato sul codice e sulla Qualità della Build, non sulla Qualità del prodotto.
I Test di accettazione automatizzati, eseguiti regolarmente come parte della Continuous Integration sulla Build completa almeno quotidianamente (ma non ad ogni check-in, perché più lenti degli Unit Tests), forniscono feedback sulla regressione rispetto all'ultima Build ma non sullo stato complessivo della Qualità del prodotto.
Subito dopo l'installazione di una nuova Build nell'ambiente di Test dovrebbe essere eseguito un sottoinsieme iniziale di Test automatizzati, i *Build Verification Tests*, che coprono le funzionalità e i punti di integrazione critici e danno feedback immediato per non far perdere tempo ai Teams su Builds instabili.
I Regression Tests automatizzati girano in genere nella Build principale giornaliera nell'ambiente di Continuous Integration e anche all'installazione di una nuova Build nell'ambiente di Test.
Non appena uno di essi fallisce il Team si ferma e indaga, chiaramente.
Oltre ai Tests, possono essere automatizzate anche attività come la generazione e il caricamento dei dati di Test nei sistemi, l'installazione delle Builds negli ambienti di Test, il restore di una Baseline dell'ambiente (ad esempio database o file di dati di un sito web) e il confronto dei dati di output.
Automatizzare queste attività riduce il carico e libera tempo da dedicare allo sviluppo e al Testing di nuove funzionalità per il prodotto.

## 2.3 Ruolo e competenze di un Tester in un Team Agile

### 2.3.1 Competenze di un Tester Agile

Le competenze minime necessarie di un Software Tester che lavora in contesto Agile sono le seguenti:
- Conoscenza di strumenti per Test Automation.
- Conoscenza del *Test-Driven Development (TDD)* e dell'*Acceptance Test-Driven Development (ATDD)*.
-  Conoscenza delle metodologie di Test white/black-box e di tecniche di Test basate sull'esperienza.

Qualità includono:
- Positività e orientamento alla soluzione.
- Pensiero critico, orientato alla Qualità del prodotto e processi.
- Acquisizione attiva delle informazioni dagli Stakeholders (non affidarsi solo alle specifiche scritte).
- Valutazione e reporting accurata dei risultati, avanzamento dei Test e Qualità del prodotto.
- Collaborazione con gli Stakeholders per definire User Stories testabili con i criteri di accettazione.
- Pair Testing con il Test Team.
- Reazione rapida ai cambiamenti, modificando/aggiungendo/migliorando i Test Cases.
- Auto-organizzazione del proprio lavoro.

### 2.3.2 Il ruolo di un Tester in un Team Agile

Un Software Tester in Agile fornisce feedbacks sullo stato/avanzamento dei Tests, sulla Qualità del prodotto e sulla Qualità dei processi di lavoro (*Quality Assurance*).

Le attività sono numerose e includono:
- Comprensione, implementazione e aggiornamento della strategia di Test.
- Reporting della copertura dei Tests rispetto ai criteri applicabili.
- Utilizzo appropriato degli strumenti.
- Gestione degli ambienti e dati di Test.
- Segnalazione dei difetti e collaborazione con il Team per la soluzione.
- Coaching agli altri membri del Team sugli aspetti del Testing.
- Garanzia che le attività di Test siano schedulate nella pianificazione di Release e Iterazione.
- Collaborazione con sviluppatori e Business per chiarire i requisiti.
- Partecipazione proattiva alle Retrospectives.

In un Team Agile ogni membro è responsabile della Qualità del prodotto e contribuisce ai Task di Test.

**Rischi organizzativi**
	Le organizzazioni Agile possono incontrare diversi rischi nel Testing: i Testers potrebbero lavorare così a stretto contatto con gli sviluppatori da "perdere il giusto mindset"; i Testers diventano tolleranti o silenti su pratiche inefficienti, inefficaci o di bassa Qualità nel Team, oppure i Testers non riescono a stare al passo con le modifiche richieste in iterazioni con tempi stretti.

# 3. Metodologie, tecniche e strumenti di un Tester Agile

## 3.1 Metodologie di Testing Agile

### 3.1.1 Test-Driven Development, Acceptance Test-Driven Development e Behaviour-Driven Development

**Test-Driven Development (TDD)**
	Pratica in cui prima si scrivono Unit Test Cases automatizzati e solo dopo viene implementato il codice che soddisfa questi Tests.
	Il Test-Driven Development è una tecnica di coding promossa dell'Extreme-Programming diventata popolare in ambito Agile.
	<u></u>
	L'applicazione del TDD consiste nella pratica di 4 attività ripetute ciclicamente (ciclo *Red-Green-Refactor*), schematizzate nel diagramma seguente.


```mermaid
flowchart TD
    Start([Nuova funzionalità]) --> AddTest["1. Aggiungere un Test che <br/>catturi una parte del<br/> funzionamento desiderato"]
    
    AddTest --> RunFail{"2. Eseguire il Test<br/>(Fase RED)"}
    RunFail -- "Fallisce (Atteso: codice mancante)" --> WriteCode["3. Scrivere il codice<br/>minimo necessario"]
    RunFail -- "Passa (Errore nel Test)" --> AddTest
    
    WriteCode --> RunPass{"Eseguire il Test<br/>(Fase GREEN)"}
    RunPass -- "Fallisce" --> WriteCode
    RunPass -- "Superato" --> Refactor["4. Eseguire il Refactoring<br/>(Ottimizzazione e pulizia)"]
    
    Refactor --> RunAll{"Rieseguire tutti i Test<br/>nuovi e precedenti"}
    RunAll -- "Fallisce (Regressione)" --> Refactor
    RunAll -- "Tutti superati" --> Next["5. Ripetere il ciclo per il<br/>prossimo piccolo pezzo di codice da implementare"]
    
    Next --> AddTest
    RunAll -.-> CI(["Integrazione Continua (CI)<br/>Esecuzione automatizzata"])

    style RunFail fill:#ffcccc,stroke:#cc0000,color:#000
    style RunPass fill:#ccffcc,stroke:#009900,color:#000
    style Refactor fill:#cce5ff,stroke:#0066cc,color:#000
```
<u></u>
	<u></u>
		1. Aggiungere uno Unit Test che catturi l'idea del programmatore sul funzionamento desiderato di un piccolo pezzo di codice.
		2. Eseguire subito lo Unit Test, che teoricamente dovrebbe <u>fallire</u> perché il codice non esiste ancora.
		3. Scrivere il codice sorgente ed eseguire il Test Case, ripetendolo finchè non viene superato.
		4. Refactoring del codice dopo il superamento del Test, rieseguendolo per assicurarsi che resti positivo.
		5. Ripetere il processo per il successivo piccolo pezzo di codice, eseguendo sia i Test precedenti sia quelli nuovi.
<u></u>
	Il Test-Driven Development si focalizza sulla Qualità del codice sorgente ed è una pratica tipica portata avanti dagli sviluppatori.

**Acceptance Test-Driven Development (ATDD)**
	Pratica in cui prima si definiscono i criteri di accettazione e i Tests da eseguire per la User Story, e solo dopo si realizza il codice che soddisfa i requisiti.
	I vantaggi di questa pratica sono evidenti: si possono creare Tests riutilizzabili per il Regression Testing, supporta la creazione ed esecuzione dei Tests (spesso nel Continuous Integration), consente una rapida risoluzione dei difetti e la validazione del comportamento delle funzionalità, aiuta a determinare se i criteri di accettazione della funzionalità sono soddisfatti.

**Behaviour-Driven Development**
	Pratica in cui prima si scrivono i criteri di accettazione della User Story in formato funzionale *Gherkin* (*given/when/then*), e dopo si realizza il codice che soddisfa i requisiti.
	Spesso il Behaviour-Driven Development viene implementato attraverso strumenti automatici in cui tutti gli Stakeholders collaborano per definire i criteri di accettazione in forma funzionale (cosa deve fare il prodotto, come deve comportarsi, quale output deve produrre...) usando la sintassi *Gherkin*, e successivamente lo strumento genera uno scheletro di Test Cases (non avviene una generazione automatica completa, questo rimane ancora compito del Test Team) che guidano lo sviluppo del codice.

**Differenze tra Acceptance Test-Driven Development e Behaviour-Driven Development**
	ATDD e BDD sono molto simili perchè entrambi sono approcci Acceptance criteria-first e collaborativi, dove tutto l'Agile Team è coinvolto.
	In entrambi i metodi i criteri di accettazione vengono definiti durante la creazione delle User Stories e l'implementazione viene eseguita solo dopo la realizzazione dei Test Cases, i quali possono essere usati nel Regression Testing e possono essere integrati nella Continuous Integration.
	<u></u>
	Alcune differenze sostanziose sono di seguito elencate.
		- <u>Focus</u>: l'ATDD si focalizza sui criteri di accettazione e sui Tests di accettazione, mentre il BDD si focalizza sul comportamento atteso del Software, espresso in un linguaggio comprensibile a tutto il Team (*Gherkin*).
		- <u>Obiettivo</u>: l'ATDD ha obiettivo quello di verificare che le funzionalità implementate soddisfino i criteri di accettazione concordati, mentre il BDD ha obiettivo quello di migliorare la comunicazione tra Stakeholders tecnici e di Business.
		- <u>Formato</u>: l'ATDD non prescrive un formato specifico per la scrittura dei Test di accettazione, mentre il BDD, attraverso appositi strumenti, genera uno scheletro di Test Cases da seguire.
		- <u>Orientamento</u>: l'ATDD è orientato ai criteri e Tests di accettazione, mentre il BDD è orientato alla comunicazione e al linguaggio condiviso.
<u></u>
	Di seguito, una tabella riassuntiva delle differenze tra i due approcci.

| **Aspetto**          | **Acceptance Test-Driven Development**                                                      | **Behaviour-Driven Development**                                                        |
| -------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Focus**            | Criteri di accettazione e Tests di accettazione                                             | Comportamento atteso del Software, espresso in linguaggio comprensibile a tutto il Team |
| **Obiettivo**        | Verificare che le funzionalità implementate soddisfino i criteri di accettazione concordati | Migliorare la comunicazione tra Stakeholders                                            |
| **Formato dei Test** | Non prescrive un formato specifico per la scrittura dei Test di accettazione                | Attraverso appositi strumenti, genera uno scheletro di Test Cases da seguire            |
| **Orientamento**     | Orientato ai criteri e ai Tests di accettazione                                             | Orientato alla comunicazione e al linguaggio condiviso                                  |

## 3.1.2 La piramide dei Tests

La piramide dei Tests, introdotta da Mike Cohn per la prima volta nel 2009, è una schematizzazione teorica di forma piramidale dei livelli di Test.

La piramide è realizzata in questo modo, dal basso verso l'alto:
- <u>Tier 0 (fondamenta)</u>: Unit Testing
- <u>Tier 1</u>: Test di integrazione
- <u>Tier 2</u>: Test di sistema
- <u>Tier 3 (punta)</u>: Test di accettazione

Il concetto che la piramide esprime è molto semplice: alla base della piramide si hanno un grande numero di Test Cases e, spostandosi verso l'alto ai livelli superiori, il numero dei Test eseguiti diminuisce. Questa è una semplice rappresentazione del principio del Testing anticipato, ovvero individuare ed eliminare i difetti nelle fasi iniziali del ciclo di vita del Software.
La piramide dei Tests è un modello concettuale, e non deve essere intesa come uno strumento operativo.

### 3.1.3 I quadranti del Testing

Un diagramma concettuale legato alla teoria del Software Testing, come la piramide dei Test vista in precedenza, che aiuta a garantire che tutti i tipi e i livelli di Test importanti siano inclusi nel ciclo di vita del prodotto e che fornisce un modo per differenziare e descrivere i tipi di Test per tutti gli Stakeholder (sviluppatori, Testers, Business) è "i Quadranti del Testing", introdotta da Brian Marick nel 2003.

Di seguito, una rappresentazione dei quadranti e una descrizione di essi.


```mermaid
quadrantChart
    title Quadranti del Testing
    x-axis Tecnologia --> Business
    y-axis Supporta il lavoro del Team --> Critica / Verifica il prodotto
    quadrant-1 Q3 - Business / Critica
    quadrant-2 Q4 - Tecnologia / Critica
    quadrant-3 Q1 - Tecnologia / Supporta
    quadrant-4 Q2 - Business / Supporta
    Unit Test: [0.15, 0.20]
    Test di sistema: [0.75, 0.30]
    Test di sistema o UAT: [0.80, 0.80]
    Test di sistema o OAT: [0.20, 0.80]
```


Lo spazio cartesiano è definito da due assi ortogonali: l'asse orizzontale indica il concetto di "orientamento del Test" allo Stakeholder di riferimento. I valori considerati sono "Tecnologia" (sviluppatore) o "Business" (Cliente/Utente).
L 'asse verticale indica il concetto di "scopo/obiettivo" del Test. I valori considerati sono "Supporta il lavoro del Team" e "Critica/verifica del prodotto".

Si delineano cosi 4 quadranti dove collocare i livelli dei Tests:
- **Quadrante 1 — Tecnologia / Supporto al Team → Unit Test**
    Testing sul codice sorgente eseguito dagli sviluppatori, idealmente automatizzato e incluso nel processo di Continuous Integration.
- **Quadrante 2 — Business / Supporto al Team → Test di sistema**
    Testing funzionale, esempi, analisi delle User Stories, verifica dei criteri di accettazione, prototipi di User Experience, simulazioni.
    Possono essere manuali o automatizzati; utili per creare suite di regression Test automatizzate.
- **Quadrante 3 — Business / Critica al prodotto → Test di sistema o User Acceptance Test**
    Test esplorativi, scenari, flussi di processo, Test di usabilità, UAT, Alpha/Beta Test.
    Spesso manuali e User-oriented.
- **Quadrante 4 — Tecnologia / Critica al prodotto → Test di sistema o Operational Acceptance Test**
    Test non funzionali: performance, load, stress, scalabilità, sicurezza, manutenzione, gestione della memoria, compatibilità, interoperabilità, migrazione dei dati, infrastruttura, recovery. Spesso automatizzati.

### 3.1.4 il ruolo di un Tester

**Lavoro di squadra (Teamwork)**
	Il lavoro di squadra è naturalmente un componente fondamentale dello sviluppo Agile: l'approccio whole-Team vede sviluppatori, Testers e rappresentanti di Business lavorare insieme.
	Le best practice organizzative e comportamentali nei Team Scrum comprendono cooperazione cross-funzionale per tramsettere competenze e creare sinergie, auto-organizzazione del Team senza leaders, lavorare on-site insieme a tutti gli Stakeholders, collaborazione continua, responsabilità collettiva delle decisioni prese, critica costruttiva al prodotto e ai processi di lavoro, feedbacks continui e resilienza ai cambiamenti.
	<u></u>
	Queste Best Practices massimizzano la probabilità di un Testing efficace nei progetti Scrum.

**Sprint Zero**
	Lo Sprint Zero è la prima iterazione, in cui si svolgono le principali attività di preparazione. Durante questa iterazione il Software Tester collabora con il Team sull'identificare l'ambito del progetto (Product Backlog); creare un'architettura iniziale del sistema e prototipi di alto livello; pianificare, acquisire e installare gli strumenti necessari (Test Management, Defect Management, Test Automation, Continuous Integration); creare una strategia di Test iniziale per tutti i livelli di Test, indirizzando ambito, rischi tecnici, tipi di Test e obiettivi di copertura; eseguire un'analisi iniziale dei rischi di Qualità; definire le metriche di Test per misurare processo di Test, avanzamento e Qualità del prodotto; specificare la Definition of Done; creare la Task Board; definire quando continuare o fermare il Testing prima del rilascio al Cliente.
<u></u>
	Lo Sprint Zero indica la direzione per gli obiettivi del Testing e come raggiungerli durante gli altri Sprint.

**Integrazione**
	Nei progetti Agile l'obiettivo è rilasciare valore al Cliente in modo continuativo.
	La strategia di integrazione deve considerare sia progettazione sia Testing.
	Per attivare un Testing continuo delle funzionalità da consegnare, è importante identificare tutte le dipendenze tra funzioni e caratteristiche sottostanti.

**Pianificazione dei Test**
	Poiché il Testing è pienamente integrato nel Team Agile, la pianificazione dei Tests inizia durante la sessione di pianificazione della release e viene aggiornata a ogni Sprint. Inoltre, la pianificazione dello Sprint si commuta in una serie di Tasks sulla Task board, ciascuno di uno o due giorni di lavoro idealmente. Le problematiche del Testing vanno tracciate per monitorare e gestire il flusso di lavoro.

**Pratiche di Test Agile**
	Alcune pratiche utili per i Software Testers in un Team Agile-Scrum sono le seguenti: lavoro in coppia (Test pairing), progettazione dei Tests incrementale e uso delle mappe mentali come strumento utile per identificare le sessioni di Testing da eseguire, visualizzare le strategie di Test e descrivere i dati di Test.

## 3.2 Valutare i rischi di Qualità e stimare l'effort di un Test

Il rischio è la probabilità che accada qualcosa di negativo o indesiderato nel corso delle attività.
I rischi possono essere di tue macro-tipologie: progetto o prodotto.
<u></u>
**Rischi di progetto**
	I rischi di progetto minano il successo del progetto, e riguardano principalmente aspetti legati alla pianificazione (costi, tempi, organizzazione).
	<u></u>
	Alcuni esempi notevoli:
		- <u>Stime errate</u>: sottovalutare la complessità di una feature può causare ritardi nel rilascio del prodotto.
		- <u>Turnover del personale</u>: perdita di competenze chiave nel Team. Ad esempio, l'unico Software Tester esperto di automazione che abbandona il progetto.
		- <u>Dipendenze esterne</u>: un fornitore o un'API di terze parti in ritardo con le consegne o che non offre il servizio richiesto.
		- <u>Requisiti instabili</u>: cambi continui rendono quasi impossibile eseguire uno Sprint di successo.
		- <u>Ambienti/strumenti</u>: ambiente di Test non disponibile, tools di Continuous Integration inaffidabili.
		- <u>Competenze mancanti</u>: Team senza esperienza su una tecnologia essenziale.
		- <u>Comunicazione</u>: fraintendimenti tra Business e Stakeholders tecnici.

**Rischi di prodotto**
	I rischi di prodotto minano la Qualità del prodotto Software e si manifestano come suoi difetti.
	<u></u>
	Alcuni esempi notevoli:
		- <u>Funzionali</u>: calcoli errati in un report, malfunzionamenti, login che accetta password errate.
		- <u>Non funzionali</u>:
			- _Prestazioni_: risposta lenta sotto carico, timeout del server.
			- _Sicurezza_: vulnerabilità a SQL injection, dati esposti senza autorizzazione.
			- _Usabilità_: interfaccia confusa, messaggi di errore incomprensibili.
			- _Affidabilità_: crash intermittenti, perdita di dati.
			- _Compatibilità_: malfunzionamento su un browser o dispositivo specifico.
	    - <u>Dati</u>: migrazione che corrompe i dati, incoerenza tra Databases.

**Livello di rischio e matrice di rischio**
	Un rischio può essere associato con il suo livello di rischio, definito come il prodotto tra la probabilità che l'evento possa accadere e l'impatto che avrebbe l'evento se si verificasse:

$$
\boxed{L_{rischio} \triangleq P_{rischio} \, \times \, I_{rischio}} 
$$
<u></u>
	Per quantificare matematicamente il livello di rischio, è necessario che gli Stakeholders concordino sulle scale numeriche da impiegare per la probabilità di rischio e l'impatto negativo.
	Un esempio semplificato può essere quello di definire una scala a tre livelli sia per la probabilità che per l'impatto: "Basso (1) - Medio (2) - Alto (3)". Il livello di rischio spazierebbe tra 1 e 9, dove 1 è il valore minimo e 9 quello critico.
	E' possibile anche realizzare matrici di rischio (con uso di categorie) per poter visualizzare i livelli di rischio associati ad ogni rischio di prodotto o progetto identificato.
<u></u>
	Ad esempio, utilizzando la seguente mappa di valori:
		- **L = 1–2 $\to$ Basso** (🟢)
		- **L = 3–4 $\to$ Medio** (🟡)
		- **L = 6–9 $\to$ Alto** (🔴)
<u></u>
	La matrice dei rischi globale apparirebbe in questa forma:

| P \ I         | Basso (1) | Medio (2) | Alto (3) |
| ------------- | --------- | --------- | -------- |
| **Basso (1)** | 🟢 1      | 🟢 2      | 🟡 3     |
| **Medio (2)** | 🟢 2      | 🟡 4      | 🔴 6     |
| **Alto (3)**  | 🟡 3      | 🔴 6      | 🔴 9     |
<u></u>
	Una volta realizzata la matrice è necessario posizionare nella cella appropriata il livello del rischio identificato e delineare successivamente una strategia di mitigazione.
<u></u>
	Si può notare che la matrice per costruzione geometrica è simmetrica: in questa formulazione i rischi che hanno una probabilità bassa di manifestarsi ma impatto catastrofico hanno lo stesso livello di rischi che hanno una probabilità alta di manifestarsi ma impatto lieve.
	Questo è un limite concettuale della matrice: In conTesti Safety-Critical ad esempio, non è assolutamente accettabile collocare rischi ad alto impatto a livelli basso o medio anche se le probabilità sono comunque basse.
	Per questo esistono diverse formulazioni matematiche del livello di rischio che promuovono l'asimmetria della matrice, ed è possibile inoltre adottare anche diverse scale quantitative in cui l'impatto assume valori più grandi della probabilità cosi da avere maggiore peso nella moltiplicazione.
<u></u>
	Ad esempio, usando una formulazione alternativa del livello di rischio in cui l'impatto ha maggiore impatto: $L_{rischio} = P_{rischio} \, \times I_{rischio}^{2}$ e adattando le scale come riportato:
		- **L = 1–2-3 $\to$ Basso** (🟢)
		- **L = 4–8-9 $\to$ Medio** (🟡)
		- **L = 12–18-27 $\to$ Alto** (🔴)
<u></u>
	La matrice dei rischi diventerebbe antisimmetrica enfatizzando l'impatto a discapito della probabilità:

| P \ I         | Basso (1) | Medio (2) | Alto (3) |
| ------------- | --------- | --------- | -------- |
| **Basso (1)** | 🟢 1      | 🟡 4      | 🟡 9     |
| **Medio (2)** | 🟢 2      | 🟡 8      | 🔴 18    |
| **Alto (3)**  | 🟢 3      | 🔴 12     | 🔴 27    |
<u></u>
	Definire i livelli di rischio del prodotto Software è un modo efficace per prioritizzare il Testing dove più necessario.

### 3.2.1 Valutare i rischi di Qualità nei progetti Agile

La selezione, allocazione e prioritizzazione delle condizioni di Test è fondamentale per un Testing efficace.
Le strategie di identificazione, analisi e mitigazione del rischio aiutano i Testers Agile a determinare un numero accettabile di Test Cases, anche se vincoli e variabili interagenti richiedono compromessi.
<u></u>
In generale, l'analisi dei rischi si svolge durante la pianificazione della Release, dove i rappresentanti di Business forniscono un'overview di alto livello, e durante la pianificazione dell'iterazione, in cui il Team completo identifica e valuta i rischi di Qualità del prodotto.

**Processo di analisi dei rischi**
	Durante la pianificazione dell'iterazione, è possibile seguire questa ricetta per identificare e analizzare i rischi di prodotto, nonché definire una strategia di mitigazione:
		1. Riunire i membri del Team Agile (inclusi i Software Testers).
		2. Elencare tutti gli elementi del Product Backlog per l'iterazione.
		3. Identificare i rischi di Qualità associati a ogni elemento, considerando tutte le caratteristiche rilevanti.
		4. Valutare ogni rischio categorizzandoli e determinando il livello di rischio in base a impatto e probabilità dei difetti.
		5. Determinare l'estensione del Testing proporzionale al livello di rischio.
		6. Selezionare le tecniche di Test appropriate per la mitigazione, in base a rischio, livello e caratteristiche di Qualità.

### 3.2.2 Stima del Testing basata su contenuti e rischio

Durante la pianificazione della Release o dell'iterazione, il Team Agile completo stima l'effort per completare tutte le User Stories programmate assegnando, a ciascuna User Story, un peso numerico chiamato *Story Points*.
Questo peso deve tenere conto dello sviluppo del codice sorgente, le attività di Testing necessarie a coprire tutte le condizioni di Test e soddisfare i criteri di accettazione e il livello di rischio di prodotto associato alla User Story.

**Planning Poker Fibonacci**
	La tecnica più diffusa e comune è quella di pesare le User Stories usando la scala di Fibonacci: i membri dell'Agile Team discutono, e finalmente assegnano un valore della scala di Fibonacci alla User Story.
	La somma di tutti gli Story Points può rappresentare l'effort complessivo per lo Sprint o la Release.
	L'uso della scala di Fibonacci è efficace in quanto i numeri riflettono l'incertezza che cresce proporzionalmente con la dimensione della User Story.
	Una stima alta di solito indica che la User Story non è ben compresa o va suddivisa in User Stories più piccole e gestibili.

**Processo di stima delle User Stories**
	Di seguito viene riportato il processo di stima di una User Story durante la pianificazione della Release o dello Sprint:
		1. Gli stimatori discutono la funzionalità e pongono domande al Product Owner.
		2. Ogni stimatore sceglie in segreto un peso. Poi tutti i pesi vengono rilevati simultaneamente.
		3. Se tutti hanno scelto lo stesso valore la stima viene accettata.
		4. Altrimenti si discutono le differenze e si ripete il giro fino all'accordo (per consenso o per regole, per mediana o punteggio più alto).

## 3.3 Tecniche nei progetti Agile

### 3.3.1 Criteri di accettazione e copertura

**Base di Test**
	Per base di Test (*Test Basis*) si intende tutta la documentazione disponibile dal quale è possibile dedurre i requisiti di un componente o dell'intero sistema Software.
	La base di Test è il materiale di partenza dal quale si ricavano tutte le informazioni necessarie per eseguire il Testing.
	Dalla base di Test è possibile individuare le condizioni di Test, dai quali vengono declinati i Test Cases, come osservato nel diagramma in basso.


```mermaid
flowchart TD
    A["Base di Test<br/>Materiale di partenza<br/>(User Story, criteri di accettazione,<br/>specifiche, rischi, codice…)"]
    B["Condizioni di Test<br/>Cosa Testare<br/>(aspetti verificabili)"]
    C["Test Case<br/>Come Testare<br/>(input, passi, risultato atteso)"]
    D["Procedure di Test<br/>Ordine di esecuzione<br/>(sequenza dei Test Case)"]
    E["Suite di Test<br/>Insieme organizzato<br/>(Test Case + procedure)"]

    A --> B --> C --> D --> E
```

<u></u>
	Le User Stories e i criteri di accettazione annessi rappresentano la porzione più importante e sostanziosa della base di Test in Agile, e rappresentano il punto di partenza del Testing.
	<u></u>
	Altri contributi alla base di Test sono:
		- Esperienza da progetti precedenti, funzioni/funzionalità/caratteristiche di Qualità esistenti del sistema.
		- Codice, architettura e progettazione.
		- Profili Utente (contesto, configurazioni, comportamento).
		- Informazioni sui difetti dal progetto attuale o precedenti.
		- Categorizzazione dei difetti in una tassonomia.
		- Standard applicabili (esempio: *DO-178C* per Software Safety-Critical avionico).
		- Rischi di Qualità.

**Testabilità dei criteri di accettazione**
	Di seguito vengono evidenziati gli elementi più importanti che permettono di realizzare un criterio di accettazione completo e testabile per una data User Story:
		- <u>Comportamento funzionale</u>: comportamento osservabile dall'esterno con azioni Utente; inputs sotto specifiche configurazioni.
		- <u>Caratteristiche di Qualità</u>: come il sistema esegue il comportamento; attributi di Qualità / requisiti non funzionali, prestazioni, affidabilità, usabilità…)
		- <u>Scenari (use case)</u>: interazione tra User e sistema.
		- <u>Regole di Business</u>: attività eseguibili solo sotto condizioni definite da vincoli/procedure esterne.
		- <u>Interfacce esterne</u>: connessioni e interazione tra il prodotto e altri sistemi Software esterni.
		- <u>Vincoli</u>: restrizioni di progettazione/implementazione; dimensioni, peso, connessioni per embedded...
		- <u>Definizione dei dati</u>: formato, tipo, valori ammessi e default di un elemento dato.

**Definition of Done (DoD) per livello di Test**
La Definition of Done è definita come l'insieme delle condizioni generiche e specifiche concordate con gli Stakeholder che consentono a un processo di essere ufficialmente completato (analogo Agile degli *Exit Criteria*).
La DoD permette di evitare che una qualsiasi attività di lavoro venga considerata completata quando in realtà ne restano parti non finite.
Mentre i criteri di accettazione sono specifici di una singola User Story, definendo le funzionalità richieste, la DoD è più globale e riguarda tutte le User Stories, definendo il processo di lavoro richiesto (*Quality Assurance*).

Di seguito una mappatura tra elementi di DoD per i livelli di Test nella tabella seguente.

| **Livello**                                | **Definition of Done**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Unit Testing**                           | • 100% copertura delle decisioni dove possibile, con Reviews dei cammini non fattibili<br>• Analisi statica su tutto il codice  <br>• Nessun difetto importante non risolto  <br>• Nessun Technical Debt noto e non accettabile  <br>• Review su codice, unit Test e risultati  <br>• Tutti gli unit Test automatizzati  <br>• Caratteristiche importanti entro i limiti (es. prestazioni)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Testing di integrazione**                | • Tutti i requisiti funzionali Testati (positivi e negativi), numero di Tests basato su dimensioni, complessità e rischi  <br>• Tutte le interfacce tra componenti Testate  <br>• Tutti i rischi di Qualità coperti secondo l'estensione concordata  <br>• Nessun difetto importante non risolto  <br>• Tutti i difetti tracciati  <br>• Regression Tests automatizzati in un Repository comune                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Testing di sistema**                     | • Test End-to-End di User Stories, funzionalità e funzioni  <br>• Copertura di tutte le *Personas* (rappresentazioni verosimili di tipi di utenti che utilizzano il prodotto)<br>• Caratteristiche di Qualità più importanti coperte (prestazioni, robustezza, affidabilità)  <br>• Testing in ambiente simile alla produzione (hardware/Software per tutte le configurazioni supportate)  <br>• Tutti i rischi di Qualità coperti  <br>• Regression Tests automatizzati in Repository comune  <br>• Difetti tracciati e possibilmente corretti; nessun difetto importante non risolto                                                                                                                                                                                                                                                                                                                  |
| **User Story**                             | • User Stories selezionate complete, comprese dal Team e con criteri di accettazione dettagliati e testabili  <br>• Tutti gli elementi specificati, sottoposti a Review (inclusi i Test di accettazione) e completati  <br>• Tasks identificati e stimati dal Team                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Funzionalità** (più User Stories o Epic) | • Tutte le User Stories componenti definite e approvate dal Cliente  <br>• Progettazione completa, senza Technical Debt  <br>• Codice completo, senza Technical Debt o Refactoring non completato  <br>• Unit Tests eseguiti e livelli di copertura raggiunti  <br>• Test di integrazione e di sistema eseguiti secondo i criteri di copertura<br>• Nessun difetto importante da correggere  <br>• Documentazione completa (release note, manuali Utente, help on line)                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Iterazione**                             | • Tutte le funzionalità pronte e Testate singolarmente  <br>• Ogni difetto non critico non correggibile aggiunto al Product Backlog e prioritizzato  <br>• Integrazione di tutte le funzionalità completata e Testata  <br>• Documentazione scritta, revisionata e approvata  <br>• Il Software è potenzialmente rilasciabile, ma non tutte le iterazioni portano a un rilascio                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Release** (più iterazioni)               | • <u>Copertura</u>: tutti gli elementi rilevanti della base di Test coperti; adeguatezza determinata da ciò che è nuovo/modificato, complessità, dimensione e rischi di failure  <br>• <u>Qualità</u>: intensità e densità dei difetti entro limiti accettabili; numero stimato di difetti rimanenti accettabile; conseguenze dei difetti irrisolti comprese e accettabili; livello residuo di rischio per ogni rischio identificato compreso e accettabile  <br>• <u>Tempi</u>: se la data prevista è raggiunta, considerare le valutazioni di Business legate al rilascio o al mancato rilascio <br>• <u>Costi</u>: i costi stimati del ciclo di vita servono a calcolare il *ROI* (costi di sviluppo e manutenzione ben inferiori alle vendite previste); la maggior parte del costo del ciclo di vita è spesso dovuta alla manutenzione post-rilascio, a causa dei difetti rilasciati in produzione |

### 3.3.2 Applicare l'Acceptance Test-Driven Development

L'ATDD è uno degli approcci Test-first popolari in ambito Agile in cui prima si realizzano i Tests di accettazione della User Story e dopo si implementa il codice sorgente.
I Tests di accettazione vengono creati da tutto il Team Agile (sviluppatori, Software Testers e Business) e possono essere manuali o automatizzati.
L'applicazione dell'ATDD consiste essenzialmente in un workshop iniziale in cui la User Story, ancora in formato "grezzo", viene analizzata per risolvere ambiguità, incompletezze o errori.
Successivamente, il Team Agile al completo realizza la creazione dei Tests che verificano il soddisfacimento dei criteri di accettazione e che guideranno lo sviluppo del codice.
I Tests sono espressi in linguaggio naturale e comprensibile a tutti gli Stakeholder (non dovrebbe contenere troppi elementi tecnici).

**Esempio di applicazione dell'ATDD**
	Si consideri la seguente User Story "Recupero Password":
		*"Come Utente registrato voglio recuperare la password dimenticata, così da poter ri-accedere al mio account".*
<u></u>
	Questa User Story non può essere Testata in quanto mancano numerose condizioni di Test.
	Il Team lavora insieme per raffinare ulteriormente la User Story.
<u></u>
	Alcuni punti aperti da chiarire e discutere sono:
		- Il link di reset scade? Dopo quanto tempo?
		- Cosa succede se l'email non è registrata? Quale output deve restituire il sistema Software?
		- Si può riusare lo stesso link più di una volta? Se si, quante volte?
		- C'è un limite di richieste a Utente?
<u></u>
	Una volta chiariti questi punti, la User Story è più completa e i casi di Test emergono naturalmente.
<u></u>
	L'Agile Team scrive i Test Cases in linguaggio naturale, comprensibili a tutti.
<u></u>
	Un possibile insieme è il seguente:
	<u></u>
	**Test positivi**
		- **E1**: dato un Utente registrato, quando richiede il Reset, allora riceve un'email con un link valido.
		- **E2**: dato un link valido, quando l'Utente imposta una nuova password conforme ai requisiti, allora la password viene aggiornata e può accedere.
	**Test negativi**
		- **E3**: dato un indirizzo email non registrato, quando si richiede il reset, allora il sistema mostra un messaggio generico (senza rivelare se l'email esiste).
		- **E4**: dato un link scaduto (oltre 24h), quando l'Utente lo usa, allora vede un messaggio di errore e può richiederne uno nuovo.
		- **E5**: dato un link già usato, quando l'Utente lo riusa, allora viene rifiutato.
	**Attributi non funzionali**
		- **E6**: l'email di Reset deve essere inviata entro 30 secondi.
		- **E7**: la schermata di Reset deve essere utilizzabile con screen reader (accessibilità).
<u></u>
	Un rappresentante di Business rivede e valida i Test Cases e conferma che coprono tutte le caratteristiche della User Story e che non aggiungono nulla di non documentato (fuori dalla base di Test).
<u></u>
	Solo ora gli sviluppatori implementano il codice per far passare i Test Cases definiti.
	I Tests possono essere manuali o automatizzati e vengono eseguiti per verificare che la User Story sia correttamente implementata.

**Variante BDD**
	Riprendiamo sempre la stessa User Story:
		*"Come Utente registrato voglio recuperare la password dimenticata, così da poter ri-accedere al mio account".*
		<u></u>
	Il Behaviour-Driven Development è una variante dell'Acceptance Test-Driven Development.
	Una volta risolti i punti aperti della User Story, i Test Cases vengono declinati come nell'ATDD, ma questa volta il BDD prevede il formato "funzionale" *Gherkin* (*Give/When/Then*) che mette in risalto il comportamento atteso del sistema.
	<u></u>
	La feature recupero password può essere descritta in formato *Gherkin* come mostrato di seguito:


```markdown
Feature: Recupero password

  Scenario: Richiesta di reset con email registrata
    - Given: un Utente registrato con email "mario@example.com"
    - When: l'Utente richiede il reset della password
    - Then: riceve un'email con un link di reset valido

  Scenario: Reset con nuova password conforme
    - Given: un link di reset valido
    - When: l'Utente imposta la password "NuovaPwd123!"
    - Then: la password viene aggiornata
    - And: l'Utente può accedere con la nuova password

  Scenario: Email non registrata
    - Given: un indirizzo email non registrato
    - When: l'Utente richiede il reset
    - Then: il sistema mostra un messaggio generico
    - And: non rivela se l'email esiste

  Scenario: Link scaduto
    - Given: un link di reset scaduto (oltre 24 ore)
    - When: l'Utente lo utilizza
    - Then: vede un messaggio di errore
    - And: può richiedere un nuovo link

  Scenario: Link già utilizzato
    - Given: un link di reset già usato
    - When: l'Utente lo riusa
    - Then: la richiesta viene rifiutata

  Scenario: Tempo di invio email
    - Given: un Utente registrato
    - When: richiede il reset
    - Then: l'email viene inviata entro 30 secondi
```

Usando ora un framework BDD, uno strumento genera lo scheletro iniziale dei Test Cases che lo sviluppatore può linkare direttamente al codice sorgente.

### 3.3.3 Progettazione dei Tests Black-Box

A differenza dei metodi rigidi sequenziali, il Testing viene eseguito in parallelo alle attività di coding e impiega tecniche *black-box* (codice sorgente non visibile) note nell' *ISTQB Foundation* come partizionamento in classi di equivalenza (input validi e non validi), anali dei valori al limite, Testing della tabella delle decisioni, Testing delle transizioni di stato.

### 3.3.4 Testing esplorativo

Il Testing esplorativo è un approccio che non nasce direttamente con l'Agile ma è molto impiegato dai Software Testers per il tempo e dettagli limitati a disposizione.

**Test Charter**
	Un *Test Charter* è un documento guida per una sessione di Testing esplorativo che contiene le condizioni di Test da coprire durante una sessione di Testing limitata nel tempo (sessione *Time-Boxed*).
	Un Test Charter definisce cosa Testare e come orientarsi senza prescrivere un metodo specifico o un ordine di step da eseguire.
<u></u>
	Il contenuto di un Test Charter tipicamente contiene i seguenti elementi:
		- <u>Attore</u>: l'Utente del sistema.
		- <u>Scopo</u>: il tema del Charter, l'obiettivo che l'attore vuole ottenere.
		- <u>Setup</u>: cosa deve essere pronto per poter iniziare la sessione.
		- <u>Priorità</u>: importanza relativa, in base alla priorità della User Story o al livello di rischio.
		- <u>Riferimenti</u>: specifiche, rischi o altre fonti della base di Test.
		- <u>Dati</u>: quali dati servono per eseguire il Testing esplorativo.
		- <u>Attività</u>: lista di idee su cosa l'attore può eseguire (es. "Login come super user") e cosa interessa Testare (positivo e negativo).
		- <u>Note sull'oracolo</u>: come valutare il prodotto per determinare i risultati corretti.
		- <u>Variazioni</u>: azioni alternative e valutazioni complementari alle attività.

**Session-Based Test Management (SBTM)**
	Il *Session-Based Test Management* è un metodo per organizzare e gestire il Testing esplorativo attraverso sessioni.
	Ogni sessione di Testing prevede esplorazione ininterrotta del sistema in esame per 60-120 minuti (tipicamente), guidata da un Test Charter e documentazione dei risultati ottenuti.
	<u></u>
	Le tipologie di sessione notevoli in Agile sono:
		- <u>Sessione di sondaggio</u>: si "sonda" il sistema per imparare le sue funzionalità.
		- <u>Sessione di analisi</u>: si valutano le funzionalità del sistema.
		- <u>Sessione di copertura di dettaglio</u>: Testing più focalizzato sui casi limite, scenari e iterazioni più complesse.
<u></u>
	Nella pratica, per ogni sessione di Testing esplorativo viene definito una guida Test Charter in base alle User Stories, rischi e priorità di implementazione; il Software Tester esegue la sessione nei vincoli stabiliti dal Test Charter; si registrano e documentano i risultati ottenuti durante la sessione; si analizzano i risultati e si ripianificano, se necessario, le altre sessioni sulla base degli output ottenuti.

**Documentazione degli output**
	La documentazione dei risultati ottenuti durante il Testing esplorativo è fondamentale.
	<u></u>
	Alcuni elementi indispensabili sono di seguito listati.
		- <u>Copertura dei Test</u>: quali input sono stati usati, quanti Test sono stati eseguiti, copertura delle funzionalità e quanto resta.
		- <u>Note di valutazione</u>: osservazioni, stabilità del sistema, difetti rilevati, prossimi passi da eseguire.
		- <u>Elenco rischi/strategie</u>: rischi coperti e rimanenti, se seguire la strategia iniziale o modificarla.
		- <u>Problemi, domande e anomalie</u>: comportamenti non previsti, domande sull'approccio, preoccupazioni su ambiente/dati/script, incomprensioni.
		- <u>Comportamento attuale</u>: registrazione del comportamento da salvare (video, screenshot, files di output)
<u></u>
	Le informazioni vanno catturate ed elaborate in strumenti di *Status Management* (*Test Management*, *Task Management*, *Task Board*), in modo che gli Stakeholders comprendano facilmente lo stato attuale del Testing.

## 3.4 Strumenti nei progetti Agile

### 3.4.1 Strumenti per la gestione e il tracciamento dei Task

Gli strumenti come *Story/Task Boards* o Software di *Application Life-Cycle Management* (all-in-one Tool) sono impiegati per:
	- Memorizzare User stories e Tasks rilevanti di sviluppo e Test, per garantire che nulla vada perso durante lo Sprint.
	- Catturare le stime dei membri del Team sui Tasks e calcolare automaticamente l'effort per implementare una User Story, supportando sessioni efficienti di pianificazione dell'iterazione.
	- Associare Task di sviluppo e Task di Test della stessa User Story, per avere un quadro completo dell'effort del Team richiesto per implementarla.
	- Aggregare gli aggiornamenti di sviluppatore e Tester sullo stato dei Tasks quando completano il lavoro, fornendo automaticamente una fotografia dello stato di ogni User Story, dell'iterazione e della Release globale.
	- Fornire una rappresentazione visiva (metriche, grafici, dashboard) dello stato attuale delle User Stories, iterazione e Release, consentendo a tutti gli Stakeholders (anche in Team distribuiti geograficamente) di verificare rapidamente lo stato.
	- Integrarsi con gli strumenti di Configuration Management, che possono consentire il tracciamento automatico del check-in del codice e delle Build rispetto ai Tasks e, in alcuni casi, aggiornare automaticamente lo stato dei Task.

### 3.4.2 Strumenti per la comunicazione e la condivisione delle informazioni

Oltre a e-mails, documenti e comunicazioni verbali, i Teams Agile usano spesso wiki (*shared knowledge*), instant messaging e condivisione del desktop.
Questi strumenti dovrebbero essere utilizzati per completare ed estendere, non sostituire, la comunicazione *face-to-face* nei Teams Agile.

### 3.4.3 Strumenti per la Build e la distribuzione del Software

La Build e la distribuzione del Software giornaliera è una pratica fondamentale nei Team Agile.
Questo richiede l'utilizzo di strumenti di Continuous Integration e di strumenti di distribuzione della Build.

### 3.4.4 Strumenti di Configuration Management

In un Team Agile gli strumenti di Configuration Management possono essere utilizzati non solo per memorizzare il codice sorgente e i Test automatizzati, ma spesso i Test manuali e gli altri prodotti di lavoro del Test sono memorizzati nello stesso Repository del codice sorgente del prodotto.
Questo fornisce la tracciabilità tra le versioni Software che sono state Testate e le particolari versioni dei Test, e consente modifiche rapide senza perdere informazioni storiche.
I principali tipi di sistemi di controllo delle versioni includono sistemi centralizzati di controllo del codice sorgente e sistemi distribuiti di controllo della versione.
La dimensione, la struttura e la distribuzione del Team, e i requisiti di integrazione con altri strumenti determineranno quale sistema di controllo delle versioni è adatto per un particolare progetto Agile.

### 3.4.5 Strumenti per la progettazione, implementazione ed esecuzione dei Tests

Alcuni strumenti sono utili ai Software Testers Agile in momenti specifici del processo di Testing. 

Anche se la maggior parte non è nuova o specifica, fornisce funzionalità importanti a supporto delle modifiche veloci tipiche nei progetti Agile:
- <u>Progettazione dei Tests</u>: strumenti come le mappe mentali sono diventati più popolari per progettare e definire velocemente i Tests di una nuova funzionalità.
- <u>Gestione dei Test Cases</u>: possono essere parte dello strumento di *Application Lifecycle Management* o dello strumento di *Task Management* usato da tutto il Team.
- <u>Preparazione e generazione dei dati di Test</u>: generano dati per popolare il Database di un'applicazione; sono molto utili quando servono molti dati e combinazioni per Testare l'applicazione. Inoltre, aiutano a ridefinire la struttura del Database quando il prodotto cambia durante un progetto Agile; permettono il Refactoring degli Scripts per generare i dati, consentendo un rapido aggiornamento dei dati di Test non appena si verificano modifiche; alcuni usano i dati di produzione come base sorgente, con Scripts per eliminare o anonimizzare i dati sensibili; altri aiutano a validare input e output di dati di grandi dimensioni.
- <u>Caricamento dei dati di Test</u>: dopo la generazione i dati vanno caricati nell'applicazione. L'inserimento manuale è lento e soggetto a errori mentre l'utilizzo degli strumenti di caricamento rendono il processo affidabile ed efficiente. Molti strumenti di generazione includono un componente di caricamento integrato; alcuni strumenti permettono il caricamento massivo tramite sistemi di *Database Management*.
- <u>Esecuzione dei Test automatizzati</u>: esistono strumenti più adatti al Testing Agile, commerciali o *Open Source*, per supportare gli approcci Test-first BDD, TDD, ATDD; permettono ai Software Testers e al Business di esprimere il comportamento atteso del sistema in tabelle o linguaggio naturale tramite apposite keywords.
- <u>Testing esplorativo</u>: catturano e memorizzano le attività eseguite su un'applicazione durante una sessione di Test esplorativo; registrano le azioni eseguite; quando viene rilevato un difetto, catturano le azioni precedenti al failures, utili per segnalarlo agli sviluppatori. Inoltre, la memorizzazione dei passi può servire se il Test viene poi incluso nella Suite di Regression Tests automatizzati.

### 3.4.6 Strumenti di Cloud Computing e di virtualizzazione

La virtualizzazione permette a una singola risorsa fisica (*Server*) di operare come molte risorse più piccole e separate.
Quando si utilizzano *Virtual Machines* o istanze *Cloud*, i Teams Agile hanno un maggior numero di Servers disponibili per lo sviluppo e il Testing.
Questo può aiutare a evitare i ritardi associati all’attesa di server fisici.
Il *Provisioning* di un nuovo Server o il ripristino di un Server risulta più efficiente con le funzionalità di *Snapshot* integrate nella maggior parte degli strumenti di virtualizzazione.
Alcuni strumenti di Test Management ora utilizzano le tecnologie di virtualizzazione per effettuare snapshot dei server nel momento in cui viene rilevato un guasto, consentendo ai Tester di condividere lo Snapshot con gli sviluppatori per investigare il guasto.

---
