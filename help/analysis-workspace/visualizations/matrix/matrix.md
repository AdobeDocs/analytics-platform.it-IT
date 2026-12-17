---
title: Panoramica della visualizzazione a matrice in Analysis Workspace
description: Scopri la visualizzazione a matrice in Customer Journey Analytics Analysis Workspace, compresi cosa mostra, quando utilizzarla e come si confronta con altre visualizzazioni.
feature: Visualizations
role: User
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
subfeature_v2:
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: f0d52263c41937e480bca0da7f5884c49c3fec11
workflow-type: tm+mt
source-wordcount: '1816'
ht-degree: 1%
---

# Panoramica sulla matrice {#matrix-overview}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_button"
>title="Matrice"
>abstract="Mostra in che modo gli elementi dimensionali di due dimensioni si sovrappongono o sono correlati, in base a una metrica scelta."

<!-- markdownlint-enable MD034 -->

La visualizzazione della matrice in Analysis Workspace consente di visualizzare in che modo gli elementi dimensionali di due dimensioni si sovrappongono o si correlano tra loro.

Gli elementi Dimension per una dimensione vengono visualizzati come righe (lungo l’asse Y), mentre gli elementi dimensione per l’altra dimensione vengono visualizzati come colonne (lungo l’asse X). Ogni cella che si interseca mostra dati di sovrapposizione o dati di correlazione, in base alla metrica scelta.

Ad esempio, la seguente visualizzazione della matrice mostra il conteggio di sovrapposizione degli eventi per i nomi dei dispositivi in base al codice del paese.

* Dimension 1 (dimensione riga): nome dispositivo

* Dimension 2 (dimensione colonna): codice paese

* Metrica: Eventi

![Panoramica matrice](assets/matrix-overview.png)

## Funzioni chiave

* **Confronta due dimensioni diverse**: scopri in che modo gli elementi dimensionali di una dimensione si relazionano con gli elementi dimensionali di un&#39;altra dimensione.

* **Confrontare una dimensione con se stessa**: vedere le relazioni tra gli elementi dimensionali nella stessa dimensione.

* **Scegliere gli elementi dimensionali da confrontare**: per impostazione predefinita, gli elementi dimensionali con i valori metrici più elevati sono inclusi nella matrice. In alternativa, puoi cercare gli elementi dimensionali specifici che desideri confrontare. Per ulteriori informazioni, vedere [Creare una visualizzazione della matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization).

* **Sovrapposizione**: visualizza il valore della metrica scelta per le persone, le sessioni o gli eventi che includono sia un elemento dimensione riga che un elemento dimensione colonna. Per ulteriori informazioni, vedere [Comprendere il conteggio delle sovrapposizioni e la forza di correlazione](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Correlazione**: verifica la correlazione tra gli elementi dimensionali su una scala da -1 (spostarsi sempre in direzioni opposte) a +1 (spostarsi sempre insieme). Per ulteriori informazioni, vedere [Comprendere il conteggio delle sovrapposizioni e la forza di correlazione](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Colori mappa di calore**: il colore della cella indica se la sovrapposizione è alta o bassa oppure se la correlazione è positiva o negativa e quanto è forte. Sovrapposizione e correlazione hanno palette di colori separate. Per ulteriori informazioni, vedere [Comprendere il conteggio delle sovrapposizioni e la forza di correlazione](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

## Insight potenziali

### Sovrapposizione

Scegliere [!UICONTROL **Conteggio sovrapposizioni**] quando si crea la visualizzazione della matrice per individuare la posizione in cui si trovano gli elementi dimensionali all&#39;interno del contenitore selezionato.

| Insight | Esempi | Configurazione matrice |
|---------|----------|---------|
| Analizza quali prodotti vengono acquistati o visualizzati insieme. | <ul><li>Quali prodotti vengono acquistati insieme nello stesso ordine?</li><li>Quali coppie di prodotti vengono visualizzate, aggiunte al carrello o acquistate dalle stesse persone in qualsiasi combinazione?</li></ul> | Ad esempio, quando [configuri la visualizzazione della matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puoi utilizzare i seguenti componenti e valori per vedere quali prodotti vengono acquistati insieme nello stesso ordine:<ul><li>[!UICONTROL **Tipo di matrice**]: [!UICONTROL **Conteggio sovrapposizioni**]</li><li>[!UICONTROL **Dimensione riga**]: _Nome prodotto_</li><li>[!UICONTROL **Dimensione colonna**]: _Nome prodotto_</li><li>[!UICONTROL **Metrica**]: _Ordini_</li><li>[!UICONTROL **Contenitore**]: [!UICONTROL **Evento**]</li></ul><p>Ogni cella mostra il numero di ordini che includevano entrambi i prodotti.</p><p>Per vedere con quali coppie di prodotti interagiscono le stesse persone, utilizza _Persone_ come metrica e [!UICONTROL **Persona**] come contenitore. Ogni cella mostra il numero di persone che avevano entrambi i prodotti in uno qualsiasi dei loro eventi, ad esempio visualizzando un prodotto e acquistando l’altro.</p> |
| Analizzare il comportamento tra canali diversi. | <ul><li>Quante persone provengono da ogni combinazione di canali di marketing?</li><li>Quante persone utilizzano ogni combinazione di dispositivi o origini dati (ad esempio un telefono cellulare e un tablet) nella stessa sessione?</li></ul> | Ad esempio, quando [configuri la visualizzazione della matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puoi utilizzare i seguenti componenti e valori per vedere quante persone provengono da ogni combinazione di canali di marketing:<ul><li>[!UICONTROL **Tipo di matrice**]: [!UICONTROL **Conteggio sovrapposizioni**]</li><li>[!UICONTROL **Dimensione riga**]: _Canale marketing_</li><li>[!UICONTROL **Dimensione colonna**]: _Canale marketing_</li><li>[!UICONTROL **Metrica**]: _Persone_</li><li>[!UICONTROL **Contenitore**]: [!UICONTROL **Persona**]</li></ul><p>Ogni cella mostra il numero di persone provenienti da entrambi i canali di marketing.</p><p>Puoi utilizzare i componenti e i valori seguenti per vedere quante persone utilizzano ciascuna combinazione di dispositivi o origini dati (ad esempio un telefono cellulare e un tablet) all’interno della stessa sessione:</p> <ul><li>[!UICONTROL **Tipo di matrice**]: [!UICONTROL **Conteggio sovrapposizioni**]</li><li>[!UICONTROL **Dimensione riga**]: _Dispositivo_</li><li>[!UICONTROL **Dimensione colonna**]: _Dispositivo_</li><li>[!UICONTROL **Metrica**]: _Persone_</li><li>[!UICONTROL **Contenitore**]: [!UICONTROL **Sessione**]</li></ul> <p>Ogni cella mostra il numero di persone che hanno utilizzato entrambi i dispositivi nella stessa sessione.</p> |
| Trovate le serie e gli spazi vuoti tra due dimensioni. | <ul><li>Quali campagne ottengono buoni risultati in alcune aree geografiche ma non in altre?</li><li>Quali tipi di contenuto hanno prestazioni migliori su ciascun tipo di dispositivo?</li></ul> | Ad esempio, quando [configuri la visualizzazione della matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puoi utilizzare i seguenti componenti e valori per vedere quali campagne funzionano bene in alcune aree geografiche ma non in altre:<ul><li>[!UICONTROL **Tipo di matrice**]: [!UICONTROL **Conteggio sovrapposizioni**]</li><li>[!UICONTROL **Dimensione riga**]: _Campagna_</li><li>[!UICONTROL **Dimensione colonna**]: _Area geografica_</li><li>[!UICONTROL **Metrica**]: _Ordini_</li><li>[!UICONTROL **Contenitore**]: [!UICONTROL **Sessione**]</li></ul><p>Ogni cella mostra gli ordini delle sessioni che includevano sia la campagna che l’area. Confronta le celle nella riga di una campagna per visualizzare le aree in cui la campagna ha prestazioni buone o cattive.</p> |

{style="table-layout:auto"}

### Correlazione

Scegli [!UICONTROL **Forza di correlazione**] quando crei la visualizzazione della matrice per trovare elementi dimensionali le cui linee di tendenza si spostano insieme o in direzioni opposte. Puoi fare clic con il pulsante destro del mouse su qualsiasi cella della visualizzazione per [visualizzare i dati di tendenza](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#view-trend-data).

| Insight | Esempi | Configurazione matrice |
|---------|----------|---------|
| Confrontare le spese di marketing per canale, ad esempio i dati di spesa utilizzati in [Adobe Marketing Campaign Analytics](https://experienceleague.adobe.com/it/docs/marketing-campaign-analytics/using/overview). | <ul><li>Quali canali di marketing hanno speso somme che tendono insieme? Questo potrebbe aiutarti a capire domande come, la TV e il social a pagamento spendono entrambi aumentare durante una campagna di vacanza?</li><li>Quali canali hanno speso che si muove indipendentemente dagli altri canali, o nella direzione opposta? Questo potrebbe aiutarti a capire domande come, quando passi il budget dalla TV al social a pagamento, la spesa TV diminuisce all&#39;aumentare della spesa sociale a pagamento?</li></ul> | Ad esempio, quando [configuri la visualizzazione della matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puoi utilizzare i seguenti componenti e valori per vedere quali canali di marketing hanno speso somme che tendono insieme:<ul><li>[!UICONTROL **Tipo di matrice**]: [!UICONTROL **Forza di correlazione**]</li><li>[!UICONTROL **Dimensione riga**]: _Canale marketing_</li><li>[!UICONTROL **Dimensione colonna**]: _Canale marketing_</li><li>[!UICONTROL **Metrica**]: _Spesa_</li></ul><p>Ogni cella mostra la spesa molto vicina per le tendenze dei due canali di marketing insieme, da -1 a +1.</p> |
| Confronta la tendenza di pagine o prodotti. | <ul><li>Quali pagine presentano visualizzazioni di pagina che presentano questa tendenza insieme? Questo potrebbe aiutarti a capire domande come, quando le visualizzazioni di pagina per una nuova pagina di prodotto aumentano dopo un lancio, aumentano anche le visualizzazioni di pagina per la pagina FAQ del prodotto?</li><li>Quali prodotti hanno vendite che tendono insieme, e quale tendenza in direzioni opposte? Questo potrebbe aiutarti a capire domande come, quando aumentano le vendite di un nuovo modello di telefono, diminuiscono le vendite del modello precedente?</li></ul> | Ad esempio, quando [configuri la visualizzazione della matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puoi utilizzare i seguenti componenti e valori per vedere quali pagine presentano visualizzazioni di pagina che presentano tendenze insieme:<ul><li>[!UICONTROL **Tipo di matrice**]: [!UICONTROL **Forza di correlazione**]</li><li>[!UICONTROL **Dimensione riga**]: _Pagina_</li><li>[!UICONTROL **Dimensione colonna**]: _Pagina_</li><li>[!UICONTROL **Metrica**]: _Visualizzazioni pagina_</li></ul><p>Ogni cella mostra la tendenza complessiva delle visualizzazioni di pagina per le due pagine, da -1 a +1.</p> |
| Trova un’influenza esterna condivisa, ad esempio stagionalità o campagna. Gli elementi di Dimension possono avere tendenze insieme anche quando si verificano raramente insieme. | <ul><li>Quali prodotti hanno vendite che crescono e diminuiscono insieme, anche se raramente vengono acquistati insieme? Questo potrebbe aiutarti a capire domande come, le vendite di protezione solare e costumi da bagno aumentano entrambi in estate?</li></ul> | Ad esempio, quando [configuri la visualizzazione della matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puoi utilizzare i seguenti componenti e valori per vedere quali prodotti hanno vendite che aumentano e diminuiscono insieme:<ul><li>[!UICONTROL **Tipo di matrice**]: [!UICONTROL **Forza di correlazione**]</li><li>[!UICONTROL **Dimensione riga**]: _Nome prodotto_</li><li>[!UICONTROL **Dimensione colonna**]: _Nome prodotto_</li><li>[!UICONTROL **Metrica**]: _Ricavi_</li></ul><p>Ogni cella mostra l’andamento congiunto dei ricavi per i due prodotti, da -1 a +1. Una forte correlazione tra prodotti che raramente vengono acquistati insieme può indicare una comune influenza esterna, come la stagionalità.</p> |

{style="table-layout:auto"}

<!-- SME CHECK: The SME said that marketing spend by channel (for Marketing Campaign Analytics) is one of the main use cases. Where does the spend data come from (such as summary data), and which metric and dimension do users typically choose (the table uses Marketing Channel and Spend as placeholders)? Is there a reason to call out, such as channels whose spend moves together being hard to separate in a mix model? Marketing Campaign Analytics spend data is often weekly. Should the doc tell users to select Week or a coarser Correlation granularity for spend data to correlate meaningfully? -->

## Scegli tra visualizzazioni a matrice, tabella a forma libera, Venn o a dispersione

La visualizzazione della matrice ha analogie con [l&#39;utilizzo di più colonne di dimensione in una tabella a forma libera](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md), la [visualizzazione Venn](/help/analysis-workspace/visualizations/venn.md) e la [visualizzazione a dispersione](/help/analysis-workspace/visualizations/scatterplot.md). Tutte queste visualizzazioni mostrano la correlazione tra i componenti, ma differiscono nei componenti utilizzati e nel modo in cui visualizzano i risultati.

### Quando utilizzare ciascuna visualizzazione

Scegli la visualizzazione più adatta alla tua analisi:

| Visualizzazione | Quando utilizzare |
| --- | --- |
| **Matrice** | Per una data metrica, vedi in che modo ogni elemento dimensionale in una dimensione si relaziona con ogni elemento dimensionale in un’altra, compresi gli spazi vuoti e gli elementi dimensionali che presentano tendenze insieme.<p>![Visualizzazione matrice che mostra una griglia di elementi dimensionali da 2 dimensioni](assets/matrix-overview.png){width="600"}</p> |
| **Tabella a forma libera con più colonne di dimensione** | Puoi aggiungere fino a 5 dimensioni come colonne separate in una tabella a forma libera. Gli elementi Dimension visualizzati nella stessa riga della tabella vengono concatenati. Aggiungi alla tabella un numero qualsiasi di metriche per visualizzare i dati delle metriche per ciascun elemento della dimensione concatenato. Filtra, ordina e aggiungi suddivisioni agli elementi dimensionali concatenati.<p>![Tabella a forma libera con più colonne di dimensione, in cui ogni riga combina un elemento di dimensione da ogni dimensione](../freeform-table/assets/multi-dim-example.png){width="600"}</p> |
| **Venn** | Per una singola metrica, visualizza la sovrapposizione di fino a 3 segmenti.<p>![Visualizzazione Venn con sovrapposizione di 3 segmenti](../assets/venn.png){width="600"}</p> |
| **A dispersione** | Confronta gli elementi dimensionali su due o tre metriche per trovare pattern e outlier.<p>![Visualizzazione a dispersione che traccia gli elementi dimensionali per 2 metriche](../assets/scatter.png){width="600"}</p> |

{style="table-layout:auto"}

### Comprendere le differenze

<!-- SME CHECK: Confirm the Matrix cells: segments can't be used as rows or columns. Container row: confirm that freeform combinations are based on the dimension items that apply to each event. -->

| Funzione | Matrice | Più colonne di dimensione in una tabella a forma libera | Venn | A dispersione |
| --- | --- | --- | --- | --- |
| **Componenti utilizzati** | 2 dimensioni; 1 metrica<p>Confronta elementi dimensionali da 2 dimensioni o da 1 dimensione con se stessa.</p> | Fino a 5 dimensioni; qualsiasi numero di metriche<p>Gli elementi Dimension visualizzati nella stessa riga sono concatenati e si comportano come un singolo elemento dimensionale. Le righe concatenate vengono confrontate in base ai loro valori di metrica.</p> | Fino a 3 segmenti; 1 metrica<p>Confronta la sovrapposizione tra segmenti.</p> | 1 dimensione; fino a 3 metriche<p>Confronta gli elementi dimensionali tra le metriche.</p> |
| **Contenitore** | Impostato nella visualizzazione: Persona (impostazione predefinita), Sessione o Evento<p>Gli elementi di Dimension si sovrappongono solo quando sono presenti entrambi per la stessa persona, nella stessa sessione o nello stesso evento. Per Persona e Sessione, gli elementi dimensionali possono verificarsi in qualsiasi sequenza. Ogni cella funziona come un segmento che include entrambi gli elementi dimensionali all’interno del contenitore.</p><p>Disponibile solo per conteggio sovrapposizioni.</p> | Nessuna impostazione contenitore<p>Ogni riga combina gli elementi dimensionali applicabili allo stesso evento. La metrica scelta, ad esempio Persone o Sessioni, determina ciò che viene conteggiato.</p> | Imposta in ciascun segmento<p>Ogni segmento utilizza il proprio [contenitore](/help/components/segments/seg-overview.md#containers) (persona, sessione o evento). La metrica determina cosa viene conteggiato in ogni sovrapposizione.</p> | Nessuna impostazione contenitore<p>Le metriche scelte determinano il conteggio.</p> |
| **Layout** | Griglia, simile a una tabella pivot<p>Gli elementi Dimension di una dimensione sono righe, mentre gli elementi dimensione dell’altra dimensione sono colonne.</p> | Elenco<p>Ogni riga combina un elemento dimensione da ogni colonna dimensione.</p> | Cerchi sovrapposti | Punti sull&#39;asse X e sull&#39;asse Y |
| **Mostra sovrapposizione** | Sì<p>Mostra la sovrapposizione tra ogni elemento dimensione nelle righe e ogni elemento dimensione nelle colonne.</p><p>Scegliere **[!UICONTROL Conteggio sovrapposizioni]** quando si crea la matrice.</p> | Sì<p>Mostra la metrica per ogni combinazione di elementi dimensionali, una combinazione per riga.</p> | Sì<p>Mostra la sovrapposizione tra segmenti.</p> | No |
| **Mostra correlazione** | Sì, tra elementi dimensionali<p>Mostra la tendenza degli elementi dimensionali nel tempo, su una scala da -1 (direzioni opposte) a +1 (insieme).</p><p>Scegliere **[!UICONTROL Forza di correlazione]** quando si crea la matrice.</p> | No | No | Sì, tra metriche<p>Mostra la correlazione tra le metriche. Ogni punto è un elemento dimensionale tracciato da un massimo di 3 metriche.</p> |

{style="table-layout:auto"}

