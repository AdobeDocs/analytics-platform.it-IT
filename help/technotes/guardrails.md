---
title: Guardrail Customer Journey Analytics
description: Scopri i guardrail per Customer Journey Analytics
solution: Customer Journey Analytics
feature: Administration
role: Admin
exl-id: f093ac54-7d31-449b-a441-a65856a1d535
TQID: 'https://experienceleague.adobe.com/vNCqAk1-4e34AJrXqzHJgrTDtly-FZTqOGRISjkX5Q8'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: e44e560d-5e5c-4a5f-9a87-eb8adbb817af
    internal-label: Calculated metrics
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ce4c06290385493708dee973ee69de87209ddd8e
workflow-type: tm+mt
source-wordcount: '2491'
ht-degree: 9%
---
# Guardrail Customer Journey Analytics

Questo documento definisce i limiti per i vari componenti di Customer Journey Analytics. Per i guardrail, i parametri di valutazione e i diritti, vedere la [Descrizione del prodotto per Customer Journey Analytics](https://helpx.adobe.com/it/legal/product-descriptions/customer-journey-analytics.html), la [Descrizione del prodotto per Adobe Analytics Add-on: Customer Journey Analytics](https://helpx.adobe.com/it/legal/product-descriptions/adobe-analytics-addon-customer-journey-analytics.html) o la [Descrizione del prodotto per Customer Journey Analytics B2B edition](https://helpx.adobe.com/it/legal/product-descriptions/customer-journey-analytics-b2b.html).

## Tipi di limite

In questo documento sono disponibili due tipi di limiti predefiniti:

| tipo guardrail | Descrizione |
|----------|---------|
| **Guardrail delle prestazioni (limite soft)** | I guardrail di prestazioni sono limiti di utilizzo relativi all’ambito dei tuoi casi d’uso. Quando si superano i guardrail delle prestazioni, è possibile che si verifichi un peggioramento delle prestazioni e della latenza. Adobe non è responsabile di tale degrado delle prestazioni. I clienti che superano costantemente il limite di prestazioni possono scegliere di concedere licenze aggiuntive per evitare il degrado delle prestazioni. |
| **Guardrail imposti dal sistema (limite rigido)** | I guardrail applicati dal sistema vengono applicati dall’interfaccia utente o dall’API di Customer Journey Analytics. Si tratta di limiti che non possono essere superati poiché l’interfaccia utente e l’API non consentono di farlo o restituiscono un errore. |

{style="table-layout:auto"}

Alcune delle funzioni e il valore associato per il limite dipendono dal pacchetto Customer Journey Analytics a cui hai diritto.

>[!NOTE]
>
>I valori descritti in questo documento sono soggetti a modifiche in base ai continui miglioramenti apportati al prodotto. Controlla regolarmente la disponibilità di aggiornamenti. Se ti interessa conoscere i limiti personalizzati, contatta il rappresentante dell’assistenza clienti.

## Query SQL ad hoc

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Timeout Riprova | 90 | Guarddrail imposto dal sistema | Numero massimo di secondi prima che il motore di reporting risponda che la richiesta impiega troppo tempo per restituire i risultati (probabilmente a causa di altre richieste simultanee); è possibile effettuare nuovamente la richiesta. |
| Non riprovare Timeout | 600 | Guarddrail imposto dal sistema | Numero massimo di secondi prima del timeout delle query SQL ad hoc. In caso contrario, il numero massimo di secondi prima che i motori di reporting riferiscano che la richiesta ha impiegato troppo tempo per restituire i risultati e non deve essere ritentata. Molto probabilmente la richiesta non restituisce mai risultati a causa di problemi nel processo in background. |
| Metriche | 150 | Guarddrail imposto dal sistema | Numero massimo di metriche in una richiesta. |
| Righe output query interattive | 50.000 | Guarddrail imposto dal sistema | Numero predefinito di righe restituite, se non specificato diversamente. |

{style="table-layout:auto"}

## Progetti Analysis Workspace

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Righe visibili per tabella | 400 | Guarddrail imposto dal sistema | Numero massimo di righe visibili in una tabella a forma libera in un progetto Analysis Workspace. |
| Righe esportabili per tabella | 50.000 | Guarddrail imposto dal sistema | Numero massimo di righe che possono essere esportate per singola dimensione. |
| Pannelli per progetto | 15 | Guarddrail imposto dal sistema | Numero massimo di [pannelli](../analysis-workspace/home.md#panels) per progetto. |
| Visualizzazioni per pannello | 25 | Guarddrail imposto dal sistema | Numero massimo di [visualizzazioni](../analysis-workspace/home.md#visualizations) per pannello. |
| Campi derivati per tabella a forma libera | 5 | Guarddrail imposto dal sistema | Numero massimo di campi derivati diversi in una singola tabella a forma libera. |
| Commenti per progetto | 1.000 | Guarddrail imposto dal sistema | Numero massimo di commenti per progetto. |
| Risposte per commento | 100 | Guarddrail imposto dal sistema | Numero massimo di risposte per commento. |
| Immagini per commento | 5 | Guarddrail imposto dal sistema | Numero massimo di immagini per commento. |
| Dimensioni immagine | 2 | Guarddrail imposto dal sistema | Dimensione massima del caricamento per immagine in MB. |

{style="table-layout:auto"}


<!-- at flatview GA, add: - Dimension columns per freeform table - 5 - System-enforced guardrail - Maximum number of dimensions per freeform table. -->

<!--

## Attribution AI

| Name |  Value | Description | PD? |
|---|--:|---|:---:|
| Attribution AI models | 35 | Maximum number of Attribution AI Model per year to analyze the impact of up to an average of 60 independent touchpoints on a specified conversion event.  | ![check](/help/assets/icons/Checkmark.svg)  |
| Region based iterations | 10 | Maximum number of region-based iterations of each Attribution AI model. | ![check](/help/assets/icons/Checkmark.svg)  |
| Export Insights batches | 12 | Maximum number of export batches times the number of authorized Attribution AI Insights per year. | ![check](/help/assets/icons/Checkmark.svg) |

-->

## Tipi di pubblico

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Segmenti di pubblico | 20 | Guarddrail imposto dal sistema | Numero massimo di [segmenti](../components/segments/seg-overview.md) per pubblico. |
| Numero di identità del pubblico | 20 milioni | Guarddrail imposto dal sistema | Numero massimo di identità per pubblico. |
| Frequenza aggiornamento pubblico | 4 | Guarddrail imposto dal sistema | Frequenza massima in ore un [pubblico](../components/audiences/audiences-overview.md) può essere aggiornato. |
| Intervallo di lookback aggiornamento pubblico | 90 | Guarddrail imposto dal sistema | Numero massimo di giorni per l’intervallo di lookback dell’aggiornamento. |
| Aggiornamento della data di scadenza del pubblico | 13 | Guarddrail imposto dal sistema | Numero massimo di mesi in cui il pubblico non viene più aggiornato dalla data di creazione. I clienti possono estenderla per altri 13 mesi. |
| Numero di tipi di pubblico di aggiornamento | 75 - 150 | Guarddrail imposto dal sistema | Numero massimo di [tipi di pubblico configurati per l&#39;aggiornamento](/help/components/audiences/publish.md#audience-builder) su una frequenza pianificata (gli aggiornamenti una tantum non vengono conteggiati per questo limite). Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |

{style="table-layout:auto"}

Consulta anche Experience Platform [Guardrail di Real-time Customer Data Platform](https://experienceleague.adobe.com/it/docs/experience-platform/rtcdp/guardrails/overview).


## Scadenza set di dati automatizzato

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|:---:|
| Ordini di lavoro | 20 | Guarddrail imposto dal sistema | Numero massimo di ordini di lavoro con scadenza set di dati automatizzati al mese. |

{style="table-layout:auto"}



## Connessioni, visualizzazioni dati, progetti

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Progetti | 50.000 | Guarddrail imposto dal sistema | Numero massimo di progetti per un’organizzazione. |
| Visualizzazioni dati per organizzazione | 5.000 | Guarddrail imposto dal sistema | Numero massimo di [visualizzazioni dati](../data-views/data-views.md) per un&#39;organizzazione. |
| Visualizzazioni dati per connessione | 500-1000 | Guarddrail imposto dal sistema | Numero massimo di visualizzazioni dati per una connessione. Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |
| Set di dati | 100 | Guarddrail imposto dal sistema | Numero massimo di [set di dati](https://experienceleague.adobe.com/docs/experience-platform/catalog/datasets/overview.html?lang=it) per connessione. |
| Connessioni | 1000 | Guarddrail imposto dal sistema | Numero massimo di [connessioni](../connections/overview.md) per un&#39;organizzazione. |
| Titolo connessione | 500 | Guarddrail imposto dal sistema | Numero massimo di caratteri per un titolo di connessione. |
| Metriche | 5.000 | Guarddrail imposto dal sistema | Numero massimo di metriche in una visualizzazione dati. |
| Dimensioni | 5.000 | Guarddrail imposto dal sistema | Numero massimo di dimensioni in una visualizzazione dati. |
| Titolo annotazione | 100 | Guarddrail imposto dal sistema | Numero massimo di caratteri per un titolo di annotazione. |
| Descrizione annotazione | 250 | Guarddrail imposto dal sistema | Numero massimo di caratteri per una descrizione di annotazione. |
| Campi schema | 10 | Guarddrail imposto dal sistema | Numero massimo di campi schema (esclusi i campi standard) durante la definizione delle regole per un [campo derivato](../data-views/derived-fields/derived-fields.md). |
| Campi ricerca/profilo | 3 | Guarddrail imposto dal sistema | Numero massimo di campi dello schema di ricerca o profilo all’interno del numero massimo di campi dello schema (esclusi i campi standard) durante la definizione delle regole per un campo derivato. |
| Campi derivati | 100 - 500 | Guarddrail imposto dal sistema | Numero massimo di campi derivati per connessione. Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |

{style="table-layout:auto"}


## Limiti di trasferimento dei dati

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Campi | 10.000 | Guarddrail imposto dal sistema | Numero massimo di proprietà o campi per riga in un set di dati. |
| Stringhe univoche | 10 milioni - 1 miliardo | Guarddrail imposto dal sistema | Numero massimo di chiavi univoche per set di dati di ricerca. Dipende dalla confezione di Customer Journey Analytics (vedi Descrizione del prodotto).<ul><li>Fondazione: 10 milioni.</li><li>Select: 100 milioni.</li><li>Prime: 250 milioni.</li><li>Ultimate: 1 miliardo</li><ul> |
| Righe per persona | 1 milione | Guarddrail imposto dal sistema | Numero massimo di righe per ID persona univoco in un dato mese all’interno di una connessione. |
| Righe al giorno | 2,5 miliardi | Guardrail delle prestazioni | Numero medio massimo di righe al giorno in una connessione. |
| Righe per connessione all&#39;anno | Varia in base al centro dati assegnato (per ulteriori informazioni, consulta la descrizione) | Guardrail delle prestazioni | Limite di righe all’anno in una connessione. I limiti elencati di seguito possono aumentare nel tempo per consentire più righe per connessione. <p>Il limite di righe varia a seconda del centro dati assegnato, come segue:</p><ul><li>**Stati Uniti Azure (impostazione predefinita per i clienti statunitensi)**: circa 500 miliardi (circa 42 miliardi al mese)</li><li>**Stati Uniti AWS (disponibile su richiesta per i clienti statunitensi)**: circa 250 miliardi (circa 21 miliardi al mese)</li><li>**Amsterdam**: circa 250 miliardi (circa 21 miliardi al mese)</li><li>**Canada**: circa 250 miliardi (circa 21 miliardi al mese)</li><li>**Tutti gli altri data center**: 25 miliardi (circa 2 miliardi al mese)</li></ul><p>Se prevedi di superare questi limiti e vuoi evitare problemi di degrado delle prestazioni, contatta il team del tuo account Adobe per discutere di configurazioni alternative.</p><p>Le organizzazioni possono scegliere il proprio centro dati quando implementano inizialmente AEP+App. Questa decisione si basa in genere sui requisiti di residenza dei dati di ciascun cliente. Quando si sceglie un data center, è necessario considerare tutti i casi d’uso AEP+Apps (non solo i volumi delle righe in Customer Journey Analytics).</p><p>Per informazioni su come visualizzare il centro dati a cui sei assegnato, consulta [Percorsi di hosting Customer Journey Analytics](/help/technotes/data-centers.md).</p> |
| Dimensione riga | 2 | Guarddrail delle prestazioni / Guarddrail imposto dal sistema | Dimensione media in kilobyte per riga di dati acquisiti in Customer Journey Analytics (limite soft). Un limite statico per la dimensione della riga è determinato dai guardrail per l’acquisizione dei dati in Experience Platform. |

{style="table-layout:auto"}

Consulta anche Experience Platform [Guardrail per l&#39;acquisizione dei dati](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=it).


## Esportazione dei dati delle destinazioni

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Esportazione dati | Archiviazione totale del data lake autorizzato | Guardrail delle prestazioni | Il cliente può utilizzare l’esportazione del set di dati di destinazione per esportare i dati del cliente nel data lake fino allo storage totale autorizzato del data lake. |
| Set di dati disponibili | Profilo ed evento | Guarddrail imposto dal sistema | Set di dati di evento, profilo o ricerca creati nell’interfaccia utente di Experience Platform dopo l’acquisizione o la raccolta di dati tramite Origini, Web SDK, Mobile SDK, Connettore dati di Analytics e Audience Manager. |

{style="table-layout:auto"}

Vedi anche guardrail di esportazione del set di dati di Experience Platform [&#128279;](https://experienceleague.adobe.com/it/docs/experience-platform/destinations/guardrails#dataset-exports)


## Zona di destinazione dati

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Data Landing Zone per Sandbox | 1 | Guarddrail imposto dal sistema | Numero massimo di zone di destinazione dati per sandbox. |
| Archiviazione dati | 7 | Guarddrail imposto dal sistema | Numero massimo di giorni in cui i dati vengono memorizzati nella zona di destinazione dati prima di essere eliminati. |

{style="table-layout:auto"}


## Unione delle identità basata sui campi

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Set di dati uniti | 5 - 50 | Guarddrail imposto dal sistema | Numero massimo di set di dati uniti per cliente. Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |
| Lunghezza retrocompilazione | 6 - 25 | Guarddrail imposto dal sistema | Numero massimo di mesi di dati di backfill. Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |
| Finestra di riproduzione/Frequenza di riproduzione | 1/1 - 30/7 | Guarddrail imposto dal sistema | Intervallo di lookback massimo in giorni/Frequenza di ripetizione. Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |

{style="table-layout:auto"}


## Unione delle identità basata su grafo

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Set di dati uniti | 15 - 50 | Guarddrail imposto dal sistema | Numero massimo di set di dati uniti per cliente. Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |
| Lunghezza retrocompilazione | 6 - 25 | Guarddrail imposto dal sistema | Numero massimo di mesi di dati di backfill. Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |
| Finestra di riproduzione/Frequenza di riproduzione | 1/1 - 30/7 | Guarddrail imposto dal sistema | Intervallo di lookback massimo in giorni/Frequenza di ripetizione. Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |


## Unione persona-account B2B

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Finestra di ripetizione a breve termine/Frequenza di ripetizione | 7/7 | Guarddrail imposto dal sistema | Intervallo di lookback in giorni/frequenza di ripetizione in giorni. Ogni settimana, [persona B2B con unione account](../stitching/b2b/b2b-person-to-account-stitching.md#data-update-schedule) aggiorna i dati degli ultimi 7 giorni. |
| Finestra di ripetizione a lungo termine/Frequenza di ripetizione | 3 - 6 mesi / mensile | Guarddrail imposto dal sistema | Ogni mese, la persona B2B che unisce l’account aggiorna i dati degli ultimi 3 mesi (Prime) o 6 mesi (Ultimate). |

{style="table-layout:auto"}


## Segmenti e metriche calcolate

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Contenitori per segmento | 50 | Guarddrail imposto dal sistema | Numero massimo di contenitori per segmento. |
| Metriche per metrica calcolata | 25 | Guarddrail imposto dal sistema | Numero massimo di metriche per metrica calcolata. |
| Metriche e dimensioni per segmento | 25 | Guarddrail imposto dal sistema | Numero massimo di metriche e dimensioni univoche per segmento. |
| Contenitori nidificati per segmento | 10 | Guarddrail imposto dal sistema | Numero massimo di contenitori nidificati per segmento. |
| Regole per segmento | 100 | Guarddrail imposto dal sistema | Numero massimo di regole per segmento. |
| Confronti di stringhe per Dimension per segmento | 100 | Guarddrail imposto dal sistema | Numero massimo di confronti di stringhe per dimensione per segmento. |
| Metriche calcolate | 50.000 | Guarddrail imposto dal sistema | Numero massimo di metriche calcolate per un’organizzazione. |
| Segmenti | 50.000 | Guarddrail imposto dal sistema | Numero massimo di segmenti che è possibile definire per un’organizzazione. |
| Chiamate API | 120 | Guarddrail imposto dal sistema | Richieste API al minuto (12 richieste ogni 6 secondi). |

{style="table-layout:auto"}


## Applicazione mobile

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Riquadri | 16 | Guarddrail imposto dal sistema | Numero massimo di sezioni per scorecard. |
| Segmenti | 10 | Guarddrail imposto dal sistema | Numero massimo di segmenti per scorecard. |
| Dimensioni | 10 | Guarddrail imposto dal sistema | Numero massimo di dimensioni per scorecard. |

{style="table-layout:auto"}

## Report Builder

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Dimensione file cartella di lavoro | 5 | Guarddrail imposto dal sistema | Dimensione massima del file in MB di una cartella di lavoro pianificata. |
| Blocchi di dati | 1000 | Guarddrail imposto dal sistema | Numero massimo di [blocchi di dati](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=it) per cartella di lavoro. |
| Metriche | 20 | Guarddrail imposto dal sistema | Numero massimo di metriche per blocco di dati. |
| Intervallo date | 13 | Guarddrail imposto dal sistema | Numero massimo di mesi che un intervallo di date può estendere per blocco di dati. |
| Righe | 50.000 | Guarddrail imposto dal sistema | Numero massimo di righe per blocco di dati. |

{style="table-layout:auto"}


## Esportazione tabella completa

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Righe per report | 3 milioni - 300 milioni | Guarddrail imposto dal sistema | Numero massimo di righe di reporting per report. Il valore varia a seconda del pacchetto Customer Journey Analytics (vedi Descrizione del prodotto). |
| Dimensioni per tabella | 10 | Guarddrail imposto dal sistema | Numero massimo di dimensioni per tabella. |
| Metriche per tabella | 10 | Guarddrail imposto dal sistema | Numero massimo di metriche per tabella. |
| Frequenza Schedule | 1 | Guarddrail imposto dal sistema | Le esportazioni possono essere programmate una volta (1) al giorno o con una pianificazione più lunga (ad esempio, una volta ogni 2 giorni o settimanalmente). |

{style="table-layout:auto"}


## Metriche e dimensioni condivise

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Libreria condivisa | 1 | Guarddrail imposto dal sistema | Numero massimo di librerie condivise per una connessione. |
| Metrica condivisa | 10.000 | Guarddrail imposto dal sistema | Numero massimo di metriche condivise per libreria condivisa. |
| Dimensioni condivise | 10.000 | Guarddrail imposto dal sistema | Numero massimo di dimensioni condivise per libreria condivisa. |

{style="table-layout:auto"}


## Agente Data Insights

<!-- FOLLOW-UP: Data Insights Agent has been replaced by Coworker, but the data view setting is still in the UI. Confirm with the SME whether this guardrail still applies. -->

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Visualizzazioni dati | 50 | Guarddrail imposto dal sistema | Numero massimo di visualizzazioni dati che possono essere abilitate per Data Insights Agent. Quando sono abilitate più visualizzazioni dati, in Data Insights Agent sono disponibili solo le visualizzazioni dati più utilizzate. Questo guardrail non influisce sulle [guardrail che definiscono il numero massimo di visualizzazioni dati che è possibile definire per una connessione o all&#39;interno dell&#39;organizzazione](#connections-data-views-projects). |


## Customer Journey Analytics B2B Edition

| Nome | Valore | Tipo limite | Descrizione |
|---|--:|---|---|
| Righe dichiarabili del profilo aziendale (BPP) | 1 milione | Guardrail delle prestazioni | Numero medio di righe segnalabili per 1000 profili di persona aziendale segnalabile. |
| Righe da segnalare per account | 1 milione - 3 milioni | Guardrail delle prestazioni | Numero massimo di righe da segnalare per account in un dato mese (limite non permanente). |


## Latenze

>[!NOTE]
>
>I tempi di elaborazione riportati di seguito sono guardrail e non accordi contrattuali sul livello di servizio (SLA). La latenza varia a seconda della configurazione del cliente, dei volumi di dati e delle applicazioni consumer. I tempi di elaborazione effettivi sono spesso più rapidi. Per informazioni sui termini contrattuali e gli SLA specifici, consultare il contratto Customer Journey Analytics. Per ulteriori informazioni, vedi [Guardrail di Experience Platform per l&#39;acquisizione dei dati](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=it).

| Flusso di dati | Latenza prevista |
|---|---|
| Connettore da Adobe Analytics ad Adobe Analytics Source (A4T abilitato) | &lt; 30 minuti |
| Connettore Source Adobe Analytics per Real-time Customer Profile (A4T non abilitato) | &lt; 2 minuti |
| Connettore Source Adobe Analytics per Real-time Customer Profile (abilitato A4T) | &lt; 30 minuti |
| Acquisizione dei dati nel Data Lake da Edge Network o acquisizione in streaming | &lt; 60 minuti |
| Acquisizione dei dati nel data lake da Adobe Analytics Source Connector | &lt; 2,25 ore |
| Acquisizione dei dati in Customer Journey Analytics da Data Lake | &lt; 90 minuti |
| Unione (funzionalità facoltativa; per ulteriori informazioni, vedere [Panoramica dell&#39;unione](../stitching/overview.md)) | &lt; 4 ore |
| Backfill del connettore Source di Adobe Analytics di meno di 10 miliardi di eventi (massimo 13 mesi di dati storici) | &lt; 4 settimane |
| Pubblicazione di tipi di pubblico su Real-time Customer Profile, inclusa la creazione automatica del segmento di streaming e la possibilità per il segmento di essere pronto a ricevere i dati. | ≈ 60 minuti |
| Frequenza di aggiornamento per i tipi di pubblico | Aggiorna ogni 4 ore, ogni giorno, settimana, mese. |

| Latenze di reporting in tempo reale | Latenza prevista |
|---|---|
| SDK/API di Edge Network in Edge Network | &lt; 7 minuti |
| Connettori di streaming | &lt; 17 minuti |
| Connettore sorgente Adobe Analytics | &lt; 17 minuti |
| Altri connettori di origine (inclusi i dati batch) | &lt; 25 ore |

{style="table-layout:auto"}
