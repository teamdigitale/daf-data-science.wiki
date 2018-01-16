# Open Civitas
Questo portale contiene i dati relativi a costi e fabbisogni di comuni e province italiane. 
Il portale e’ stato creato come caso di studio per riorganizzare il modo in cui i fondi dei comuni sono distribuiti sul territorio italiano, per favorire una equa distribuzione dei fondi prelevati ai comuni e distribuiti in base ai fabbisogni.

## Pain
La spesa pubblica italiana e’ di 830 miliardi: circa 300 rappresentano il cuore dei servizi pubblici (scuola, sanita’ e forze di polizia) una sessantina di miliardi sono investimenti in conto capitale. La spesa sociale è quasi 340 miliardi e poi gli interessi sul debito [fonte sole 24 ora](http://www.ilsole24ore.com/art/notizie/2017-10-26/gutgeld-spesa-pubblica-italiana-e-830-miliardi-085627.shtml?uuid=AEhpDvvC). 
Con il blocco dei turnover e’ stato diminuito il numero di persone della P.A. 4%, mentre le p.a. locali hanno contribuito per il 17%. Tuttavia, rimane un problema aperto come:

1. ridurre le voci di costo cercando di non ridurre la qualita’ dei servizi offerti
2. non aumentare la pressione fiscale sui contribuenti.

Possibili soluzioni potrebbero voler dire riorganizzare alcune voci di costo come ad esempio quanto fatto per la sanita’ dove nel 2015 tre quarti degli acquisti erano fatti dai singoli ospedali mentre nel 2017 gli acquisti sono centralizzati. 
Un altro esempio e’ quello del comune di Roma dove e’ stato fatta la chiusura-accorpamento 
di 10 stazioni di polizia con la creazione di 5 nuove. Le nuove stazioni sono state aperte privilegiando le aree periferiche che hanno minori costi in termini di affitto e un bisogno oggettivo di controllo sul territorio.
Questo lo si può fare raccogliendo i dati, misurando e incrociando diverse sorgenti dati. 

## Solution
Integrazione e analisi dei dati di Open Civitas per mettere in evidenza pattern geo riferiti sui costi relativi a:
- entrate tributarie
- ufficio tecnico
- anagrafe
- polizia locale
- istruzione
- viabilità
- ambiente
- sociale

Opencivitas contiene dati sui costi sostenuti dai vari comuni per le macro voci sopra e degli indicatori sulla ripartizione dei fabbisogni. I dati sono rappresentati a livello di comune e interpolati a livello provinciale.

In questo modo potremo analizzare i dati avendo una connotazione geografica che permetta di scoprire dei pattern interessanti per la distribuzione delle voci di competenza dei servizi.
In particolare, i dati di open civitas saranno integrati con: [redditi su base comunale](http://www1.finanze.gov.it/finanze2/analisi_stat/index.php?search_class%5B0%5D=cCOMUNE&opendata=yes), posizione geografica dei comuni, [openbilanci.it](https://www.openbilanci.it/).
Si analizzeranno:
- anomalie geografiche
- anomalie tra costi e valori osservati in openbilanci
- disomogeneità tra voci di costo e fabbisogno su base spaziale e demografica. 

Esempi:
- Comuni con un alto investimento sul sociale ti aspetti che ci siano meno persone nella forbice (poveri e ricchi)
- comuni con una forte forbice tra fabbisogni e costi reali.

## Revisione

0.1 draft 10/01/2018 Maria Claudia Bodino
1.0 prima revisione 10/01/2018 Fabio Fumarola



---------
## Da rivedere



# Dati Open Civitas
I dati Open Civitas appartengono al MEF e sono utiliazzati nell'omonimo progetto portato avanti da SOSE.
SOSE è una Spa fondata da MEF e Banca d'Italia che, dal 1999, si occupa di analisi strategica di dati e di supporto metodologico all'Amministrazione finanziaria.

Per avere una visione chiara di Open Civitas, bisogna assolutamente vedere le slides della [RESENTAZIONE_SOSE_CTFS_3MARZO_2016](http://www.mef.gov.it/ministero/commissioni/ctfs/documenti/PRESENTAZIONE_SOSE_CTFS_3MARZO_2016.pdf).

## Note sui dati

1. sono costruiti mediante:
    - Questionari (6.692 comuni 183 unioni)
    - Conti consuntivi
    - Fonti istituzionali (Istat, Miur, Agenzia del territorio etc.)
2. i dati dei comuni e degli enti sono aggregati per ottenere dati a livello provinciale
3. e' stato costruito un modello di regressione per fornire una stima sui fabbisogni per comuni e province. In questo modo e' possibile rispondere alla domanda: **il comune sta spendendo piu' o meno di quanto dovrebbe?**



## Descrizione dei dati

Il range temporale coperto va dal 2010 al 2013, pertanto la serie storica non è eccessivamente lunga e soprattutto, è poco "attuale". Tuttavia, nell'allegato [Nota metodologica aggiornamento fabbisogni standard delle province e delle città metropolitane (20 settembre 2017)](http://www.mef.gov.it/ministero/commissioni/ctfs/documenti/Nota_metodologica_aggiornamento_fabbisogni_standard_province_e_cittx_met....pdf) c'e' un riferimento agli anni dal 2010 al 2015. Sembra quindi che questi dati vengano inviati su base annuale e aggiornati.


I dati hanno due diverse granularità: *comunale* (2010-2013) e *provinciale* (2010) e si possono immediatamente suddividere in due filoni:

- **Fabbisogni**: quantità di risorse necessarie al fine dello svolgimento di attività e servizi finalizzati al perseguimento di fini pubblici.

-  **Spesa**: denaro utilizzato per adempiere ai serivi pubblici.

Per quanto riguarda i fabbisogni, abbiamo, per ogni area di interesse, degli indicatori che dettagliano lo specifico fabbisogno secondo le sue caratteristiche e prestazioni. La spesa è meno dettagliata in quanto offre l'importo speso per il singolo fabbisogno.

### Aree

- Entrate tributarie e servizi fiscali
- Uffici tecnici
- Anagrafe, Stato civile, elettorale
- Servizi generali
- Polizia locale
- Istruzione pubblica
- Viabilità
- Trasporto pubblico e locale
- Gestione del territorio
- Gestione territorio ed ambiente (rifiuti pubblici)

## Dati

### Fabbisogni

I fabbisogni sono calcolati utilizzando una regressione ai minimi quadrati
