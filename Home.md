# Play & Gomme

## Sezione Introduttiva

### Team Members:
 
* **Christian Moiola** (209931)
Email: christian.moiola@studenti.unitn.it
Github: christianmoiola

* **Samuele Angheben** (209666) 
Email: samuele.angheben@studenti.unitn.it
Github: s-angheben, sam

* **Fabio Andreolli** (214919)
Email: fabio.andreolli@studenti.unitn.it
Github: fabiof123

### Project idea:
L’obiettivo del progetto è quello di gestire in modo più efficiente tramite servizi digitali, un’officina adibita al ricambio e riparazione pneumatici, con un target user per la parte back-office identificato nella figura del gommista, nonché un’interfaccia dedicata al suo cliente.

### Link:
* Apiary --> interna, pagina /api-doc attraverso swagger
* Google Calendar Gommista --> https://calendar.google.com/calendar/u/1?cid=NDByZDU4M2wxdWhmODFydHIyMjMzc2FrdXNAZ3JvdXAuY2FsZW5kYXIuZ29vZ2xlLmNvbQ
* Vue FrontEnd Github --> https://github.com/s-angheben/PlayAndGommeVue
* Heroku: https://playandgomme.herokuapp.com/
## Sezione Generale:

### Organizzazione Repository:

* PlayAndGome/ → Cartella contenente tutti i file del progetto
* .jest/ → Cartella contenente il file per la configurazione di jest 
* app/ → Cartella contenente i modelli del database (models/), l’applicazione principale (app.js), tutti i file necessari per il suo funzionamento e i file .test.js
* dist/ → Cartella contenente i file build di Vue
* static/ → Cartella contenente l’interfaccia grafica e tutti gli script necessari per il suo funzionamento
* index.js → File utilizzato per avviare l’applicazione contenente il collegamento al database MongoDB e il collegamento per accedere all’app principale
* setupt.js → script per inizializzare il database rimuovendo tutto il contenuto e caricando alcuni appuntamenti, alcune gomme e alcuni utenti.


### Strategia di Branching

git feature branch workflow modificato: consiste nel creare un branch per ogni funzione e successivamente fare il merge quando questa funzione è completata. Il merge viene realizzato inizialmente in un branch apposito chiamato baseSprint2 in modo da verificare il funzionamento corretto dell’applicazione e successivamente caricarlo sul branch principale.

### Product Backlog 

* Link Milestone 4: https://docs.google.com/document/d/117rHJi6WNukrGlNnQdlvVJJkdbpuZWhq4lyrvibFNgc/edit?usp=sharing
* Product Backlog aggiornato: https://docs.google.com/spreadsheets/d/1BC4_iK9Ug08l2Y-y2V5YlpFNuV_zwR12k4ixBD2lPv8/edit?usp=sharing

### Definizione di "Done"

I criteri selezionati che devono essere soddisfatti per considerare una user stories “Done” sono:
* il codice rispetta l'organizzazione delle cartelle precedentemente stabilita 
* il codice non intacca il funzionamento delle user story già definite “Done”
* il codice e' caricato nel repository remoto, in particolare e’ stato integrato nel branch “develop”.
* il codice rappresenta una versione definitiva della funzionalità che implementa
* il codice è stato revisionato ed approvato da tutto il team
* le api sono documentate


## Sezione Sprint #1


### Goal 

Lo scopo di questo primo sprint è di prendere confidenza e imparare ad utilizzare tutti i vari tool necessari per l’implementazione e l’inizializzazione del servizio web. In particolare questo sprint è adibito alla realizzazione di alcune user stories necessarie per la realizzazione della funzionalità principale ovvero la prenotazione e la gestione di un appuntamento.

### Sprint Planning

* Link Sprint Backlog: https://docs.google.com/spreadsheets/d/1BC4_iK9Ug08l2Y-y2V5YlpFNuV_zwR12k4ixBD2lPv8/edit?usp=sharing
* Descrizione: Il meeting è stato realizzato all'inizio dell'iterazione e l'obiettivo principale è quello di preparare tutti gli strumenti necessari per poi iniziare il vero e proprio lavoro. Inizialmente si è discusso tutti insieme del Goal dello sprint in modo poi da organizzare lo sprint backlog nel migliore dei modi. Si è poi trovato la definizione di "done" descritta sopra e si è calcolato il numero di ore complessivo che il team metteva a disposizione per la realizzazione del progetto. Queste ore sono state utilizzate per stilare lo Sprint Backlog ovvero l'elenco di tutte le attività che il team prevede di portare a termine entro la conclusione dello Sprint. Le attività vengono divise poi in task e ne vengono stimate le ore necessarie per completarli.
Alla conclusione di questo sprint l’incremento del valore del prodotto sara’ molto alto dato che sono state selezionate le user-story con importanza maggiore, le quali fissano le basi dell’applicazione.

### Test Cases

Link Test Case: https://docs.google.com/spreadsheets/d/1NIXjTD36g4NFoXnfIW5DAu_VsZP7px-VG9i2v9ArvKI/edit?usp=sharing

### Sprint Review

Il meeting ha lo scopo di osservare il risultato dello Sprint e determinare eventuali aggiustamenti futuri. In questo meeting è emerso che la quantità di ore assegnato inizialmente ad ogni task e quindi di ogni user story era inferiore rispetto alla realtà in quanto i tool e i linguaggi utilizzati erano poco conosciuti inizialmente. Si è quindi utilizzato del tempo per capire e studiare in modo approfondito questi linguaggi. Abbiamo inoltre visionato il lavoro svolto attraverso la visione di una demo finale del progetto e l'abbiamo confrontata con lo sprint backlog in modo da evidenziare eventuali criticità da sistemare nel prossimo sprint.

### Product Backlog Refinement

Durante lo sprint gli accorgimenti che abbiamo realizzato al product backlog sono: 
* spostare la quarta user-story per importanza (prenota appuntamento utente) fuori da questo primo sprint in quanto le user story realizzate hanno richiesto più tempo rispetto a quello previsto inizialmente.
* modificare le stime delle ore di lavoro richieste per alcuni task in quanto non avendo esperienza in questo ambito, erano state assegnate con troppa positivita’ 

### Sprint Retrospective

Il lavoro è stato svolto assegnando principalmente una user story per componente del gruppo e questo è servito molto ad aumentare le conoscenze, le skills di ognuno in tutti gli ambiti del progetto e per avere una maggiore collaborazione tra i membri del team. Lo svantaggio di questo approccio però è quello di realizzare dei codici che successivamente non siano facilmente compatibili tra di loro soprattutto per quanto riguarda la metodologia di realizzazione del frontend.
Per quanto riguarda la strategia di branching adottata il gruppo ha deciso di inserire un branch aggiuntivo (develop) in modo da unire le varie feature realizzate in altri branch. In questo modo si può modificare e sistemare il programma presente all’interno di develop prima di inserirlo del branch principale (main) come versione definitiva.
In questo primo sprint abbiamo notato inoltre alcuni punti che dovranno essere cambiati nel prossimo sprint per il normale funzionamento del gruppo come una maggiore concentrazione sul progetto stesso e una migliore pianificazione del lavoro in modo da essere più produttivi e non distrarsi sia durante il lavoro che nei meeting. E’ necessario inoltre realizzare più commit in modo da visionare il codice aggiornato e aiutare all'occorrenza un compagno in caso non riuscisse a procedere con il suo lavoro.

### NOTE
Per testare il progetto è necessario utilizzare il branch develop in quanto non è ancora pronto per essere caricato nel main vista la necessità di riorganizzare il repository.


## Sezione Sprint #2


### Goal

L'obiettivo di questo secondo sprint è quello di completare la funzionalità principale ovvero la prenotazione di un appuntamento e di sviluppare ulteriori funzioni importanti dell'applicazione web. Un altro obiettivo molto importante è quello di gestire in modo più efficiente la comunicazione all'interno del gruppo, favorendo la collaborazione e aumentando la produttività.

### Sprint Planning

* Link Sprint Backlog: https://docs.google.com/spreadsheets/d/1BC4_iK9Ug08l2Y-y2V5YlpFNuV_zwR12k4ixBD2lPv8/edit?usp=sharing
* Descrizione: Il meeting è stato realizzato all'inizio del secondo sprint e si sono preparati i vari strumenti necessari all'inizio del lavoro. In particolare si è calcolato la velocity del primo sprint e si è stimata la velocity del secondo sprint moltiplicando la prima per 2 in quanto nel secondo sprint abbiamo utilizzato molto tempo per studiare i nuovi tool e linguaggi (Velocity stimata inizialmente 130 contando la Team Capacity). Queste ore sono state utilizzate per stilare lo Sprint Backlog inserendo attività dal Product Backlog fino a completamento della Team Capacity e dividendo ogni attività in task.

### Test Cases

Link Test Case: https://docs.google.com/spreadsheets/d/1NIXjTD36g4NFoXnfIW5DAu_VsZP7px-VG9i2v9ArvKI/edit?usp=sharing

### Sprint Review

In questo sprint è emersa la numerosa quantità di attività realizzate, molto al di sopra della velocity del primo sprint. Questo è dovuto al fatto che le tecnologie erano molto più conosciute e l'affinità all'interno del gruppo è migliorata. Abbiamo visionato inoltre una demo funzionante del lavoro svolto e abbiamo controllato che questa rispecchiasse quello descritto dai vari documenti (Product Backlog e Testing).

### Product Backlog Refinement

In questo secondo sprint a differenza del primo sono stati modificati molti aspetti del Backlog:
* Sono state realizzate altre 6 User Story in quanto erano necessarie per alcune attività del backlog
* Sono state cambiate alcune Importance in quanto era necessario realizzare alcune attività prima di altre perché erano collegate tra di loro 
* Sono state unite alcune attività perché ci si è accorto che, come le si sono implementate, venivano comprese una nell'altra 

### Sprint Retrospective

Il lavoro a differenza del primo sprint è stato svolto in modo più organizzato favorendo la produttività e migliorando di molto la velocity. Sono stati realizzati in generale molti commit rispetto al primo sprint in modo da visionare il lavoro costantemente e mettersi d'accordo in caso di incongruenze. 
Per quanto riguarda la metodologia agile ci siamo trovati molto bene, forse inizialmente un po' difficoltosa nel capirla ma molto comoda per la divisione del lavoro e del progetto stesso. Per il prossimo Sprint ci auguriamo di migliorare ulteriormente la web app sistemando alcuni piccoli problemi e realizzando altre funzionalità fornite dal Product Owner in modo da rendere il servizio ancora più completo.


## Sezione finale


### Diagramma infrastrutturale del deploy finale
![infrastruttura](https://github.com/s-angheben/PlayAndGomme/blob/main/wiki_images/infrastruttura.png)


### CI/CD
Abbiamo provato sia travis che le github actions. Infine per vari motivi si e' deciso di utilizzare le github actions.
Inizialmente e' stata configurata la continuous integration nel branch main, dopodiche' e' stata aggiunta anche al branch principale (pre-main) dello sprint 2 (baseSprint2) per verificare i risultati dei test.
Sucessivamente e' stata aggiunto il continuous deployment dell'applicazione, dopo aver effettuato i test il codice viene caricato su heroku. 

### stack tecnologico utilizzato
Back-End: nodejs \
Front-End basic: html, css, javascript \
Front-End Vue: Vue 

### Conclusioni

Concludendo possiamo dire che questa fase degli Sprint è andata bene con molti problemi iniziali dovuti alla poca esperienza e la poca conoscenza in questo ambito e successivamente colmati con il secondo Sprint che ha aumentato quasi esponenzialmente la velocity del gruppo grazie anche all'organizzazione che ci siamo imposti e anche alle conoscenze che abbiamo acquisito nello Sprint precedente. Ci sono stati alcuni problemi con le dedline e con la comunicazione tra alcuni membri del gruppo che hanno rallentato un po' il lavoro soprattutto nella vicinanza delle consegne.

