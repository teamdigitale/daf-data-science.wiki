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
