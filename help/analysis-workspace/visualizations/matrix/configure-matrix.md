---
title: Configurare una visualizzazione a matrice in Analysis Workspace
description: Scopri come configurare la visualizzazione a matrice in Customer Journey Analytics Analysis Workspace, inclusi i componenti, le opzioni di visualizzazione e le impostazioni.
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
source-git-commit: d506cd3cb3024b970e4ef8af2fcd5be7d5ea3016
workflow-type: tm+mt
source-wordcount: '2073'
ht-degree: 9%
---

# Configurare una visualizzazione a matrice

La visualizzazione della matrice è una griglia di valori che mostra in che modo gli elementi dimensionali di due dimensioni si sovrappongono o si correlano tra loro. Ogni cella mostra l’intersezione dell’elemento dimensione della riga con quello dell’elemento dimensione della colonna.

![Visualizzazione matrice](assets/matrix-overview.png)

## Panoramica sulla matrice

Consulta [Panoramica matrice](/help/analysis-workspace/visualizations/matrix/matrix.md) per ulteriori informazioni sulla visualizzazione della matrice, tra cui:

* Funzioni chiave

* Insight potenziali

* Differenze tra le visualizzazioni a matrice, a forma libera, a Venn e a dispersione

## Creare una visualizzazione a matrice

1. Aggiungi un pannello vuoto al progetto, seleziona l&#39;icona [!UICONTROL **Visualizzazioni**] nella barra a sinistra, quindi trascina la visualizzazione [!UICONTROL **Matrice**] nel pannello. <!-- FOLLOW-UP: add the Matrix icon before the name when it's available in help/assets/icons. -->

   Oppure

   Aggiungere una visualizzazione della matrice in uno dei modi descritti nella sezione [Aggiungere visualizzazioni a un pannello](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel) in [Panoramica delle visualizzazioni](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md).

   <!-- add screenshot of the Matrix configuration fields -->

1. Specifica le seguenti informazioni per configurare la visualizzazione della matrice. Ad esempio le configurazioni, consulta [Informazioni potenziali](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) in [Panoramica matrice](/help/analysis-workspace/visualizations/matrix/matrix.md).

   | Campo | Funzione |
   |---------|----------|
   | [!UICONTROL **Tipo di matrice**] | Se la visualizzazione della matrice mostra il conteggio di sovrapposizione o la forza di correlazione. Alcune impostazioni sono disponibili solo per un tipo.<ul><li>[!UICONTROL **Conteggio sovrapposizioni**]: ogni cella mostra la sovrapposizione tra l&#39;elemento dimensione riga e l&#39;elemento dimensione colonna, come valore della metrica selezionata.</li><li>[!UICONTROL **Forza di correlazione**]: in ogni cella viene mostrata la correlazione nel tempo tra la metrica selezionata per l&#39;elemento dimensione riga e l&#39;elemento dimensione colonna.</li></ul><p>Per ulteriori informazioni, vedere [Comprendere il conteggio delle sovrapposizioni e la forza di correlazione](#understand-overlap-count-and-correlation-strength).</p><!-- FOLLOW-UP: Placeholder. The field name, its options, its position in the build settings, and the default type are TBD. --> |
   | [!UICONTROL **Dimensione riga**] | Dimensione i cui elementi vengono visualizzati come righe nella matrice. |
   | [!UICONTROL **Dimensione colonna**] | Dimensione i cui elementi vengono visualizzati come colonne nella matrice. <p>Se selezioni la stessa dimensione sia per la dimensione riga che per la dimensione colonna, la visualizzazione Matrice confronta gli elementi dimensionali tra loro. Ad esempio, se entrambe le dimensioni sono _Tipo dispositivo_, ogni cella mostra la sovrapposizione o la correlazione tra due tipi di dispositivi, ad esempio _Telefono cellulare_ e _Tablet_. I valori sopra e sotto la diagonale si riflettono a vicenda.</p> |
   | [!UICONTROL **Metrica**] | La metrica visualizzata da ogni cella per la combinazione del relativo elemento dimensione riga e elemento dimensione colonna.<ul><li>**Conteggio sovrapposizioni:** La metrica viene calcolata per le persone, le sessioni o gli eventi (a seconda del contenitore) che avevano sia l&#39;elemento dimensione riga che l&#39;elemento dimensione colonna. Con il contenitore Persona o Sessione, sono inclusi tutti gli eventi di tali persone o sessioni, inclusi gli eventi con altri elementi dimensionali. Per contare le persone o le sessioni, scegliere _Persone_ o _Sessioni_.</li><li>**Forza di correlazione:** La metrica presenta tendenze nel tempo per ogni elemento dimensione.</li></ul><p>Per ulteriori informazioni, vedere [Comprendere il conteggio delle sovrapposizioni e la forza di correlazione](#understand-overlap-count-and-correlation-strength).</p> |
   | [!UICONTROL **Contenitore**]<p>Disponibile solo per conteggio sovrapposizioni</p> | Contenitore che determina l’ambito della sovrapposizione tra elementi dimensione riga e elementi dimensione colonna. Ogni cella funziona come un segmento di persone, sessioni o eventi che avevano entrambi gli elementi dimensionali e mostra il valore della metrica selezionata per quel segmento. Se i nomi dei contenitori sono diversi da quelli predefiniti mostrati di seguito, significa che sono stati personalizzati nella visualizzazione dati.<ul><li>**Persona:** (impostazione predefinita) un elemento dimensione riga e un elemento dimensione colonna si sovrappongono quando la stessa persona aveva entrambi, in qualsiasi ordine e in un numero qualsiasi di sessioni. Ad esempio, i prodotti visualizzati o acquistati dalla stessa persona.</li><li>**Sessione:** un elemento dimensione riga e un elemento dimensione colonna si sovrappongono quando entrambi si verificano nella stessa sessione, in qualsiasi ordine. Ad esempio, i prodotti visualizzati nella stessa sessione.</li><li>**Evento:** Un elemento dimensione riga e un elemento dimensione colonna si sovrappongono quando si verificano entrambi nello stesso evento. Ad esempio, i prodotti acquistati nello stesso ordine.</li></ul><!-- SME CHECK: Person container behavior was confirmed in the UI (Dec 7, 2026). Confirm Session and Event container behavior. --> |

1. (Facoltativo) Scegli gli elementi dimensionali da visualizzare come righe o colonne. Per impostazione predefinita, la visualizzazione della matrice mostra gli elementi dimensionali con i valori più alti per la metrica selezionata. Per visualizzare invece elementi dimensionali specifici o solo elementi dimensionali che corrispondono a una ricerca:

   1. Select l&#39;icona **Filtro** ![Filtro](/help/assets/icons/Filter.svg) accanto ai campi [!UICONTROL **Dimensione riga**] o [!UICONTROL **Dimensione colonna**]. L&#39;icona viene visualizzata dopo aver selezionato una quota. Non è disponibile per le dimensioni temporali, ad esempio _Giorno_ o _Settimana_.

   1. Nella finestra di dialogo [!UICONTROL **Ricerca**] immettere una parola o una frase in [!UICONTROL **Parola o frase di ricerca**].

      Per eseguire ricerche in base a più criteri o per escludere sempre elementi dimensionali specifici, selezionare [!UICONTROL **Mostra elementi avanzati**]. Le opzioni avanzate sono le stesse di quando si filtra una tabella a forma libera. Per ulteriori informazioni, vedere [Applicare un filtro semplice o avanzato a una tabella](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#apply-simple-or-advanced-filtering-to-a-table).

      Per visualizzare elementi di dimensione specifici, aggiungere un criterio [!UICONTROL **È uguale a**] per ogni elemento di dimensione, quindi selezionare [!UICONTROL **Se sono soddisfatti i criteri**] per [!UICONTROL **Corrispondenza**].

   1. Seleziona [!UICONTROL **Applica**].

   <!-- SME CHECK: Does Row limit still apply to the dimension items that match the search (for example, 15 matches show only the top 10)? Is there a column limit (a built Matrix showed 10 rows but 9 columns)? The Include unspecified (none) check box appeared unavailable in the Search dialog; when is it available? Does the Filter icon change to show that a search is applied? -->

1. (Facoltativo) Modificare una delle seguenti impostazioni:

   | Campo | Funzione |
   |---------|----------|
   | [!UICONTROL **Limite righe**] | Il numero massimo di righe mostrato nella visualizzazione della matrice. Il valore predefinito è 10 e il massimo è 25. |
   | [!UICONTROL **Tavolozza di sovrapposizione**]<p>Disponibile solo per conteggio sovrapposizioni</p> | Scala colori per le celle che mostrano [conteggio sovrapposizioni](#understand-overlap-count-and-correlation-strength). |
   | [!UICONTROL **Tavolozza di correlazione**]<p>Disponibile solo per la forza di correlazione</p> | Scala di colori per le celle che mostrano [forza di correlazione](#understand-overlap-count-and-correlation-strength). Le correlazioni negative e positive utilizzano colori diversi. |
   | [!UICONTROL **Granularità correlazione**]<p>Disponibile solo per la forza di correlazione</p> | Granularità temporale utilizzata per calcolare [la forza di correlazione](#understand-overlap-count-and-correlation-strength). Per impostazione predefinita, viene selezionata la granularità che meglio corrisponde all’intervallo di date del pannello. Puoi selezionare una granularità diversa. <p>Sono disponibili le seguenti granularità:</p><ul><li>[!UICONTROL **Ora**]: impostazione predefinita per intervalli di date di 7 giorni o meno</li><li>[!UICONTROL **Giorno**]: impostazione predefinita per intervalli di date superiori a 7 giorni, fino a 3 mesi</li><li>[!UICONTROL **Settimana**]: impostazione predefinita per intervalli di date superiori a 3 mesi, fino a 1 anno</li><li>[!UICONTROL **Mese**]: impostazione predefinita per intervalli di date superiori a 1 anno</li></ul><p>Per ulteriori informazioni su come la granularità influisce sulla correlazione, vedere [Comprendere il conteggio delle sovrapposizioni e la forza di correlazione](#understand-overlap-count-and-correlation-strength).</p><!-- SME CHECK: The SME said on Dec 4, 2026 that this setting will be a drop-down list where users choose the granularity, with a default based on the panel date range (the prototype set it automatically). The SME is confirming which granularity options will be available. Also confirm the default for each date range (the thresholds in this list are a best guess; a 14-day panel date range used Day in the prototype), and whether a granularity that you select changes if you later change the panel date range. --> |
   | [!UICONTROL **Valori cella diagonale**] | Come la visualizzazione della matrice mostra le celle in cui un elemento dimensione si incontra da solo. Questa impostazione è disponibile solo quando la dimensione riga e la dimensione colonna sono uguali.<ul><li>**[!UICONTROL Mostra]:** Mostra il valore.</li><li>**[!UICONTROL Trattino]:** Mostra un trattino invece del valore.</li><li>**[!UICONTROL Vuoto]:** Lascia vuota la cella.</li></ul> |

1. Seleziona [!UICONTROL **Genera**].

   <!-- add screenshot -->

1. Continua con la sezione seguente, [Comprendere il conteggio delle sovrapposizioni e la forza di correlazione](#understand-overlap-count-and-correlation-strength).

## Comprendere il conteggio delle sovrapposizioni e la forza di correlazione

<!-- FOLLOW-UP: This popover was written for the info icon on the overlap/correlation toggle, which was removed. Confirm where the info icon appears now (for example, next to the Matrix type field in the build settings). -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_overlap_correlation"
>title="Conteggio delle sovrapposizioni rispetto al grado di correlazione"
>abstract="<p>**Conteggio sovrapposizioni** è il valore della metrica selezionata per persone, sessioni o eventi (a seconda del contenitore) che avevano sia l&#39;elemento dimensione riga che l&#39;elemento dimensione colonna. Per persone e sessioni, questo include tutti i loro eventi, non solo gli eventi con quei due elementi dimensionali.</p><p>Il **grado di correlazione** è una correlazione lineare, da -1 a +1, che indica quanto strettamente la metrica per i due elementi della dimensione varia insieme nel tempo. Un valore pari a +1 indica che aumentano e diminuiscono insieme, 0 indica che non esiste alcuna relazione e -1 indica che si muovono in direzioni opposte. Il grado di correlazione viene calcolato separatamente rispetto alla sovrapposizione, quindi gli elementi dimensionali con una scarsa sovrapposizione possono avere comunque una forte correlazione.</p>"

<!-- markdownlint-enable MD034 -->

Quando [crei una visualizzazione della matrice](#build-a-matrix-visualization), scegli se mostrare il conteggio di sovrapposizione o la forza di correlazione nel campo [!UICONTROL **Tipo di matrice**].

* [!UICONTROL **Conteggio sovrapposizioni**]: mostra il livello di sovrapposizione esistente per ogni elemento dimensione riga con ogni elemento dimensione colonna all&#39;interno del contenitore selezionato. Ogni cella mostra il valore della metrica selezionata per le persone, le sessioni o gli eventi (a seconda del contenitore) che avevano sia l’elemento dimensione riga che l’elemento dimensione colonna. Con il contenitore Persona o Sessione, sono inclusi tutti gli eventi di tali persone o sessioni, inclusi gli eventi con altri elementi dimensionali. Per modificare le persone, le sessioni o gli eventi da considerare come sovrapposizioni, modificare l&#39;impostazione [!UICONTROL **Contenitore**]. Per ulteriori informazioni, vedere [Creare una visualizzazione della matrice](#build-a-matrix-visualization).

* [!UICONTROL **Intensità di correlazione**]: mostra con quale precisione la metrica selezionata per ogni elemento dimensione riga e per ogni elemento dimensione colonna si sposta insieme nell&#39;intervallo di date del pannello, come correlazione lineare da -1 a +1. Un valore pari a +1 indica che i due elementi dimensionali si alzano e cadono sempre insieme, 0 significa che non c’è alcuna relazione e -1 significa che si muovono sempre in direzioni opposte. La forza di correlazione viene calcolata separatamente dalla sovrapposizione, pertanto gli elementi dimensionali con poca sovrapposizione possono avere ancora una forte correlazione. <!-- SME CHECK: Confirm that the linear correlation is Pearson. -->

  La correlazione viene calcolata utilizzando la granularità temporale selezionata nell&#39;impostazione [!UICONTROL **Granularità correlazione**], che può influenzare il risultato. Ad esempio, i dati giornalieri in genere fluttuano più dei dati mensili, pertanto gli stessi due elementi dimensionali potrebbero mostrare una correlazione più debole con la granularità del giorno e una correlazione più forte con la granularità del mese. Per impostazione predefinita, la granularità si basa sull’intervallo di date del pannello, pertanto la modifica dell’intervallo di date può anche modificare l’intensità della correlazione. Per visualizzare la correlazione con una granularità diversa, modifica l&#39;impostazione [!UICONTROL **Granularità correlazione**]. Per ulteriori informazioni, vedere [Modifica impostazioni matrice](#edit-the-matrix-settings).

Una legenda nell’angolo superiore destro della visualizzazione della matrice mostra la scala di colori: da basso a alto per il conteggio di sovrapposizione, da negativo (-1) a positivo (+1) per la forza di correlazione.

Ad esempio le configurazioni, consulta [Informazioni potenziali](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) in [Panoramica matrice](/help/analysis-workspace/visualizations/matrix/matrix.md).

## Visualizza approfondimenti

<!-- FOLLOW-UP: Draft based on a prototype screenshot. Add a screenshot of the insight card. -->

Una scheda di insight nella parte inferiore della visualizzazione della matrice descrive i pattern rilevanti nei dati della matrice.

<!-- SME CHECK: How are insights generated (AI)? What does the label on the card (such as ABSOLUTE) mean, and what other labels are there? Do the insights differ between the Overlap count and Correlation strength views? Are they updated when you change the settings or the panel date range? Can you hide the card? Are any permissions, entitlements, or AI settings required? -->

Per visualizzare le informazioni:

1. In una visualizzazione a matrice, visualizza la scheda insight nella parte inferiore della visualizzazione.

1. Utilizza le frecce sulla scheda insight per scorrere gli approfondimenti disponibili.

## Modificare le impostazioni della matrice

Dopo aver generato una visualizzazione Matrice, puoi modificarne le impostazioni, ad esempio il tipo, le dimensioni, la metrica o il contenitore.

Per modificare le impostazioni della matrice:

1. In una visualizzazione a matrice, seleziona ![Modifica](/help/assets/icons/Edit.svg) accanto al sottotitolo nella parte superiore della visualizzazione. Il sottotitolo riepiloga le impostazioni correnti, ad esempio la metrica e le dimensioni.

1. Modificare le impostazioni descritte in [Creare una visualizzazione della matrice](#build-a-matrix-visualization).

1. Seleziona [!UICONTROL **Genera**].

<!-- SME CHECK: Confirm that the Edit icon reopens the build settings. Can you change the Matrix type when you edit the settings (the writer assumes yes), or do you need to build a new Matrix visualization? -->

## Visualizzare dati di tendenza

Puoi visualizzare i dati di tendenza per una cella in una [visualizzazione righe](/help/analysis-workspace/visualizations/line.md). La visualizzazione delle linee mostra come cambia la metrica selezionata nell’intervallo di date del pannello. Le righe visualizzate dipendono dal fatto che la matrice mostri [conteggio di sovrapposizione o forza di correlazione](#understand-overlap-count-and-correlation-strength).

Per visualizzare i dati di tendenza:

1. In una visualizzazione a matrice, fai clic con il pulsante destro del mouse sulla cella per la quale desideri visualizzare i dati delle tendenze.

1. Seleziona [!UICONTROL **Tendenza**].

   Al pannello, sopra la visualizzazione della matrice, viene aggiunta una visualizzazione a linee:

   * [!UICONTROL **Conteggio sovrapposizioni**]: una singola riga mostra la metrica selezionata, filtrata sia dall&#39;elemento dimensione riga che dall&#39;elemento dimensione colonna.

   * [!UICONTROL **Forza di correlazione**]: due righe mostrano la metrica selezionata, una per l&#39;elemento dimensione riga e una per l&#39;elemento dimensione colonna. Confronta le righe per vedere con quale intensità i due elementi dimensionali tendono insieme.

   <!-- SME CHECK: Does the overlap count filter use the Matrix container? Is the time granularity the panel default or the Correlation granularity? Can you select multiple cells? Is the option available for diagonal cells? -->

## Visualizzare la sovrapposizione in una visualizzazione Venn

È possibile visualizzare la sovrapposizione tra l&#39;elemento dimensione riga e l&#39;elemento dimensione colonna per una cella in una [visualizzazione Venn](/help/analysis-workspace/visualizations/venn.md).

Per ulteriori informazioni su quando utilizzare una visualizzazione Matrice o Venn, vedere [Scegliere tra le visualizzazioni Matrice, Tabella a forma libera, Venn o Dispersione](/help/analysis-workspace/visualizations/matrix/matrix.md#choose-between-matrix-freeform-table-venn-or-scatter-visualizations) in [Panoramica matrice](/help/analysis-workspace/visualizations/matrix/matrix.md).

Per visualizzare la sovrapposizione in una visualizzazione Venn:

1. In una visualizzazione a matrice, fai clic con il pulsante destro del mouse sulla cella di cui desideri visualizzare la sovrapposizione.

1. Select [!UICONTROL **Mostra a Venn**].

   Al pannello viene aggiunta una visualizzazione Venn. Un cerchio rappresenta l’elemento dimensione riga e l’altro cerchio rappresenta l’elemento dimensione colonna. La visualizzazione di Venn utilizza la stessa metrica della visualizzazione della matrice. <!-- SME CHECK: Where is the Venn visualization added? Are segments created for each dimension item, and do they use the Matrix container? Is the option available for diagonal cells and in the Correlation strength view? -->

## Applicare un raggruppamento

È possibile suddividere i dati di una cella per un’altra dimensione per vedere quali elementi dimensionali contribuiscono al valore della cella.

Per applicare una suddivisione:

1. In una visualizzazione a matrice, fai clic con il pulsante destro del mouse sulla cella per la quale desideri applicare un raggruppamento.

1. Seleziona [!UICONTROL **Raggruppamento**].

1. Seleziona la dimensione da utilizzare per il raggruppamento.

   Gli elementi dimensionali principali per la dimensione di raggruppamento sono mostrati in una nuova tabella a forma libera. <!-- SME CHECK: Where is the table added? Does the breakdown use the Matrix metric and container? Can you select multiple cells? Is the option available for diagonal cells and in the Correlation strength view? -->

## Crea un segmento

Puoi creare un segmento basato sull’elemento dimensione riga e sull’elemento dimensione colonna per una cella. Una volta creato il segmento, puoi utilizzarlo ovunque in Analysis Workspace.

<!-- SME CHECK: Is the segment definition the row dimension item AND the column dimension item? Does it use the Matrix container (Person, Session, or Event)? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Confirm the exact menu label. -->

Per creare un segmento:

1. In una visualizzazione a matrice, fai clic con il pulsante destro del mouse sulla cella da utilizzare per creare il segmento.

1. Select [!UICONTROL **Crea segmento**].

   Viene visualizzato il Generatore di segmenti. Nella sezione [!UICONTROL **Definition**], la definizione del segmento viene creata in base all&#39;elemento dimensione riga e all&#39;elemento dimensione colonna per la cella selezionata.

1. Specifica un titolo per il segmento e apporta eventuali altre modifiche. Per ulteriori informazioni sulla creazione di un segmento, consulta [Generatore di segmenti](/help/components/segments/seg-builder.md).

1. Seleziona [!UICONTROL **Salva**] per salvare il segmento.

## Creazione di un pubblico

Puoi creare un pubblico di persone incluse in una cella, in base all’elemento dimensione riga e all’elemento dimensione colonna per la cella.

<!-- SME CHECK: Does the audience definition use the row dimension item AND the column dimension item, and the Matrix container? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Does the Journey canvas note about calculated metrics and summary dataset metrics apply here? Confirm the exact menu label. -->

Per creare un pubblico:

1. In una visualizzazione a matrice, fai clic con il pulsante destro del mouse sulla cella per la quale desideri creare un pubblico.

1. Select [!UICONTROL **Crea pubblico**].

1. Continuare a creare e pubblicare il pubblico come descritto in [Creare e pubblicare tipi di pubblico](/help/components/audiences/publish.md).


