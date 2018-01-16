# Registro Nazionale Aiuti di Stato
A partire da **agosto 2017** è stato introdotto il [**"Registro Nazionale Aiuti di Stato"**](http://www.sviluppoeconomico.gov.it/index.php/it/198-notizie-stampa/2036901-registro-nazionale-aiuti-di-stato).

Il nuovo Registro è operativo dal 12 agosto 2017 sul sito http://www.rna.gov.it

Il registro Nazionale Aiuti di Stato è il **primo strumento informatizzato attivato da un Paese membro** per il **controllo** e la pubblicità degli aiuti di Stato, Il Registro permette di verificare che le agevolazioni pubbliche siano concesse nel rispetto delle disposizioni previste dalla normativa comunitaria, specie al fine di evitare il cumulo dei benefici e, nel caso degli aiuti de minimis, il superamento del massimale di aiuto concedibile imposto dall’Unione europea.

Sul sito viene fornito un form di ricerca attraverso il quale è possibile interrogare il registro per consultare gli aiuti e le misure in modo testuale. Non è possibile effettuare un'analisi geografica.

I dati consultabili partono da ottobre 2009.

## Obiettivi:

Fornire uno strumento che permetta di condurre un'analisi esplorativa anche base geografica di come sono stati assegnati gli aiuti di stato

1. Arricchire i dati sugli aiuti attraverso l'integrazione con sorgenti dati esterne. 

2. Ribadire l'importanza di pubblicare in formato OPEN DATA i dati in modo da agevolare lo scambio di informazioni e la creazione di valore aggiunto tra le PA attraverso l'utilizzo di uno strumento condivisp (DA).

In particolar modo in questo contesto sarebbe utile poter interagire con i dati relativi a:
    - anagrafiche delle aziende (PIVA e CODICI FISCALI): il servizio offerto non è gratuito. Ad oggi non è possibile accedere gratuitamente all'anagrafica di una realtà commerciale tramite la P.IVA o il Codice Fiscale.
    - dati fiscali delle azienda Agenzia delle Entrate: controllare se i riceventi dell'aiuto hanno avuto un beneficio nella propria azienda (impatto sul territorio in termini occupazionali,  aumento di fatturato...)
        
3. Geo localizzare i beneficiari per estrarre comune, provincia, regione:
Nel dataset non è presente l'informazione geografica: l'indirizzo e comune dell'azienda che ha ricevuto l'aiuto non è presente, esiste unicamente la ragione sociale e la regione.
Introducendo il campo comune si puo' offire una nuova funzionalita' di ricerca rispetto a quella presente nella form web offerto dal Registro sugli Aiuti di Stato.

Assumption:<del> per gli aiuti in cui è presente il codice fiscale beneficiario stabiliamo che il luogo di nascita coincide con la sede dell'azienda.</del> Per estrarre informazioni delle partite iva comunitarie si è utilizzato il servizio web della comunità europea (vedi [link](http://ec.europa.eu/taxation_customs/vies/vatResponse.html)), mentre per estrarre informazioni da codici fiscali e partite iva non comunitarie si è utilizzato un servizio web privato (vedi [link](https://www.icribis.com/it/)).

4. Analisi su imprese contenente i codici fiscali
	
	- analizzare la distribuzione tra aziende e persone fisiche
	- analisi demografica dei fondi destinati alle persone fisiche. 

    - quale e' la distribuzione rispetto al sesso e alla posizione geografica? 
    - imprenditoria femminile/maschile? 
    - Anno di nascita di imprenditori, distribuzione?

5. Analisi dei dati per codice NACE (simile codice ATECO):
	
   - capire la distribuzione dei fondi rispetto al codice di attivita' delle aziende (Quale categorie di aziende stanno chiedendo aiuti allo stato) ?
    - capire se i fondi sono stati assegnati su categorie di interesse per le aziende italiane? 

6. analisi dei campi testuali su "DESCRIZIONE PROGETTO":

	- correlare la distribuzione dei termini rispetto ai dati geografici
	- quali sono le parole che si mi danno un maggiore ritorno economino e maggiore possibilita' in termini fondi? Perche': io come azienda capirei su cosa investire
8. cercare se l'azienda ha un sito web (pagina facebook, account instagram), come proxy per capire se l'azienda e' ancora attiva:
Perche':
	- in questo modo si puo' capire se l'aiuto ha dato vantaggio				

Generale: Ognuna di questa analisi deve permette la visione dei trend sugli anni
Il MiSe ci ha comunicato che i dati contenuti nel registro sono affidabili solo a partire da agosto 2017 poichè prima non c'era l'obbligo di registrare l'aiuto.

FUTURE Works
- incrocio con dati di OpenCoesione
- incrociare i dati con i dati delle agenzie delle entrate per misurari vantaggi derivanti dagli aiuti.	
- beneifici sul territorio dei fondi assegnati. Esempio quanto questa azienda crea per il territorio in termini di occupazione o altro
- avere accesso a chi a presentato le domande fondi per capire se ci  sono aziende che in maniera sistematica cercano fondi (possibili tentativi di frode e comportamento anomalo)

Utilità lato azienda:

- sono una azienda e devo chiedere fondi, quale amministrazione, posizione geografica e quale fondo massimizza la mia possibilita' di ottenere i fondi?

Revisione:
Draft: Fabio Fumarola
versione 1.0: Maria Claudia Bodino