---
title: Aggiungere la logica di raccolta dati XDM al tag
description: Scopri come aggiungere la logica di raccolta dati XDM al tag
role: Admin
solution: Customer Journey Analytics
feature: Basics
exl-id: bc6c7568-8bd2-4ee1-ab1b-9fa1f6138811
autotag-review: '2026-05-19T08:20:10.493Z'
TQID: 'https://experienceleague.adobe.com/CZMnHpY8nofEV8fbpLSe7TUZCR7nOd8xKWoMkCzfH0I'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: eed59de6-f140-4dd2-beca-afcbb0f6a2c5
    internal-label: Upgrade
  - id: c0173fff-a288-46f9-94aa-2b9ca0aa9ac1
    internal-label: Basics
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 15411e8ab3a6c728ee5788a7f8ded22dbc49c71e
workflow-type: tm+mt
source-wordcount: '1412'
ht-degree: 63%
---
# Aggiungere la logica di raccolta dati XDM al tag {#upgrade-tag-xdm}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-tag-xdm"
>title="Aggiungere la logica di raccolta dati XDM al tag"
>abstract="Con il tag di caricamento installato sul sito, puoi aggiungere regole ed elementi di dati per compilare un oggetto XDM da inviare a Adobe. Adobe consiglia di mantenere un documento di progettazione della soluzione per tenere traccia del modo in cui vengono configurati i tag.<br><br>Questo passaggio richiede molto lavoro, in quanto comporta la configurazione di tutta la logica Analytics per la proprietà. Potrebbe essere necessario dedicare oltre un mese per stabilire le corrette regole dei tag, testarle e distribuirle sul sito."

<!-- markdownlint-enable MD034 -->

{{upgrade-note-step}}

Dopo [aver creato il tag e aggiunto l’estensione Web SDK](/help/getting-started/cja-upgrade/cja-upgrade-tag-property.md), devi effettuare la configurazione con elementi dati e regole in base a come desideri tenere traccia del sito e inviare dati ad Adobe Experience Platform. Dopo aver configurato gli elementi dati e le regole per il tag, puoi generarlo e pubblicarlo.

## Configurare gli elementi dati

Gli elementi dati sono i blocchi costitutivi per il dizionario dati (o mappa dati). Utilizza elementi dati per raccogliere, organizzare e distribuire dati in tutta la tecnologia marketing e pubblicitaria. Puoi impostare elementi dati nel tag che leggono dal livello dati e possono essere utilizzati per inviare dati ad Adobe Experience Platform. Per ulteriori informazioni sugli elementi dati, consulta [Elementi dati](https://experienceleague.adobe.com/it/docs/experience-platform/tags/ui/data-elements) nella documentazione dei tag.

Le sezioni seguenti descrivono gli elementi dati consigliati e altri elementi dati comuni che puoi configurare.

Esistono diversi tipi di elementi dati. Un elemento dati comune che potresti voler configurare è un elemento che acquisisce il nome della pagina che gli utenti visualizzano sul sito.

Dopo aver configurato l&#39;elemento dati nome pagina, puoi configurare elementi dati aggiuntivi per i dati specifici che desideri acquisire.

Infine, dopo aver definito tutti gli elementi dati desiderati, devi assegnare gli elementi dati allo [schema creato](/help/getting-started/cja-upgrade/cja-upgrade-schema-create.md) in precedenza. A questo scopo, definisci un elemento dati XDM che fornisce una rappresentazione dello schema XDM.

<!-- Assigning data elements to an XDM object. All of the available XDM objects are based on the schema -->

### Creare gli elementi dati suggeriti

Le sezioni seguenti descrivono come creare elementi dati comuni applicabili alla maggior parte delle organizzazioni.

#### Elemento dati Nome pagina

Un elemento dati comune che si applica alla maggior parte delle organizzazioni è un elemento dati che acquisisce il nome della pagina visualizzata dalle persone.

Per creare un elemento dati Nome pagina:

1. Accedi a experience.adobe.com utilizzando le credenziali Adobe ID.

1. In Adobe Experience Platform, vai a **[!UICONTROL Raccolta dati]** > **[!UICONTROL Tag]**.

1. Nella pagina **[!UICONTROL Proprietà tag]**, seleziona il tag appena creato dall&#39;elenco delle proprietà per aprirlo.

1. Select **[!UICONTROL Elementi dati]** nella barra a sinistra.

1. Selezionare **[!UICONTROL Aggiungi elemento dati]**.

1. Nella finestra di dialogo **[!UICONTROL Crea elemento dati]**, specifica le seguenti informazioni:

   * **[!UICONTROL Name]**: nome dell&#39;elemento dati. Ad esempio `Page Name`.

   * **[!UICONTROL Estensione]**: Select **[!UICONTROL Core]** dall&#39;elenco.

   * **[!UICONTROL Tipo di elemento dati]**: Select **[!UICONTROL Informazioni pagina]** dall&#39;elenco.

   * **[!UICONTROL Attributo]**: Select **[!UICONTROL Titolo]** dall&#39;elenco.

     ![Creare un elemento dati utilizzando le informazioni della pagina](assets/create-dataelement-1.png)

     In alternativa, se il tuo sito utilizza [Adobe Client Data Layer](https://experienceleague.adobe.com/en/docs/experience-platform/collection/acdl/overview), avresti potuto utilizzare un valore del livello dati. Installa l&#39;estensione Adobe Client Data Layer, quindi utilizza il tipo di elemento dati [Data Layer calcolato](https://experienceleague.adobe.com/en/docs/experience-platform/tags/extensions/client/client-data-layer/data-element-types#computed-state) con un percorso come `page.name`.

1. Seleziona **[!UICONTROL Salva]**.

1. Continua con [Creare elementi dati aggiuntivi](#create-additional-data-elements).

### Creare elementi dati aggiuntivi

Crea un elemento dati per ogni tipo di dati che desideri raccogliere. Utilizzare lo stesso processo descritto in [Elemento dati nome pagina](#page-name-data-element) per creare ogni elemento dati aggiuntivo.

Per ogni elemento dati creato deve essere presente un campo correlato nello schema.

Gli elementi dati comuni variano a seconda dei requisiti aziendali e di settore. Considera i seguenti elementi dati comuni, organizzati per settore:

**Elementi dati per la vendita al dettaglio**

* Prodotti

* Aggiunte al carrello

* Pagamenti

**Elementi dati finanziari**

* ID transazione

* Data transazione

* Tipo di servizio

**Elementi dati per l’assistenza sanitaria**

* ID provider

* Data della visita

* Tipo di trattamento

Dopo aver creato tutti gli elementi dati necessari per l’implementazione della tua organizzazione, continua con [Elemento dati oggetto XDM](#xdm-object-data-element).

### Elemento dati oggetto XDM

Infine, immagina ora di voler mappare uno degli elementi dati creati allo [schema creato](/help/getting-started/cja-upgrade/cja-upgrade-schema-create.md) in precedenza. A questo scopo, definisci un elemento dati oggetto XDM che fornisca una rappresentazione dello schema XDM.

Per definire un elemento dati oggetto XDM:

1. Accedi a experience.adobe.com utilizzando le credenziali Adobe ID.

1. In Adobe Experience Platform, vai a **[!UICONTROL Raccolta dati]** > **[!UICONTROL Tag]**.

1. Select il nuovo tag creato dall&#39;elenco di [!UICONTROL Proprietà tag] per aprirlo.

1. Select **[!UICONTROL Elementi dati]** nella barra a sinistra.

1. Selezionare **[!UICONTROL Aggiungi elemento dati]**.

1. Nella finestra di dialogo **[!UICONTROL Crea elemento dati]**, specifica le seguenti informazioni:

   * **[!UICONTROL Name]**: nome dell&#39;elemento dati. Ad esempio `XDM - Page View`.

   * **[!UICONTROL Estensione]**: Select **[!UICONTROL Adobe Experience Platform Web SDK]** dall&#39;elenco.

   * **[!UICONTROL Tipo di elemento dati]**: Select **[!UICONTROL Oggetto XDM]** dall&#39;elenco.

   * **[!UICONTROL Sandbox]**: esegui il Select della sandbox dall&#39;elenco.

   * **[!UICONTROL Schema]**: esegui il Select dello schema dall&#39;elenco.

1. Mappa l’attributo `web > webPageDetails > name` all’elemento dati Page Name (Nome pagina), definito nello schema.

   ![Mappa l’elementi dati Page Name (Nome pagina)](assets/map-pagename.png)

1. Seleziona **[!UICONTROL Salva]**.

1. Continua con [Configura regole](#configure-rules).

## **Configura regole**

I tag in Adobe Experience Platform seguono un sistema basato su regole. Cercano le interazione degli utenti e i relativi dati. Quando i criteri descritti nelle tue regole vengono soddisfatti, la regola attiva l’estensione, lo script o il codice lato client identificato. Puoi utilizzare le regole per inviare dati (come un oggetto XDM) in Adobe Experience Platform utilizzando l’estensione Adobe Experience Platform Web SDK.

Per definire una regola:

>[!NOTE]
>
>I passaggi seguenti sono un esempio di definizione di una regola che invia dati XDM, contenenti valori da altri elementi di dati, a Adobe Experience Platform.
>
>Puoi utilizzare le regole in vari modi nel tag per manipolare le variabili (utilizzando gli elementi dati).
>
>Per ulteriori informazioni, consulta la sezione [Regole](https://experienceleague.adobe.com/docs/experience-platform/tags/ui/rules.html?lang=it) per ulteriori informazioni.

1. Accedi a experience.adobe.com utilizzando le credenziali Adobe ID.

1. In Adobe Experience Platform, vai a **[!UICONTROL Raccolta dati]** > **[!UICONTROL Tag]**.

1. Select il nuovo tag creato dall&#39;elenco di [!UICONTROL Proprietà tag] per aprirlo.

1. **[!UICONTROL Regole]** di Select nella barra a sinistra.

1. Select **[!UICONTROL Aggiungi regola]**.

1. Nella finestra di dialogo **[!UICONTROL Crea regola]**, specifica le seguenti informazioni:

   * **[!UICONTROL Nome]**: nome della regola. Ad esempio `Page View`.

   * **[!UICONTROL Eventi]**: Select **[!UICONTROL + Aggiungi]**. Quindi, nella finestra di dialogo **[!UICONTROL Configurazione evento]**, specifica le seguenti informazioni. Al termine, selezionare **[!UICONTROL Mantieni modifiche]**.

     * **[!UICONTROL Estensione]**: Select **[!UICONTROL Core]** dall&#39;elenco.

     * **[!UICONTROL Tipo evento]**: Select **[!UICONTROL Finestra caricata]** dall&#39;elenco.

       ![Regola - Configurazione evento](assets/event-windowloaded-pageview.png)

   * **[!UICONTROL Azioni]**: Select **[!UICONTROL + Aggiungi]**. Quindi, nella finestra di dialogo [!UICONTROL Configurazione azione], specifica le seguenti informazioni. Al termine, selezionare **[!UICONTROL Mantieni modifiche]**.

     * **[!UICONTROL Estensione]**: Select **[!UICONTROL Adobe Experience Platform Web SDK]** dall&#39;elenco.

     * **[!UICONTROL Tipo azione]**: Select **[!UICONTROL Invia evento]** dall&#39;elenco.

     * **[!UICONTROL Tipo]**: Select **[!UICONTROL Visualizzazioni pagina Web Webpagedetails]** dall&#39;elenco.

     * **[!UICONTROL Dati XDM]**: esegui il Select dell&#39;icona del cilindro, quindi seleziona **[!UICONTROL XDM - Visualizzazione pagina]** dall&#39;elenco degli elementi dati.

       ![Regola - Configurazione azione](assets/action-pageview-xdm.png)

       L’aspetto della regola dovrebbe essere il seguente:

       ![Crea regola](assets/rule-pageview.png)

1. Seleziona **[!UICONTROL Salva]**.

1. Ripeti questo processo per ogni regola da aggiungere al sito.

   Per ulteriori informazioni sulle regole, consulta [Regole](https://experienceleague.adobe.com/it/docs/experience-platform/tags/ui/rules) nella documentazione dei tag.

1. Continua con [Creare e pubblicare il tag](#build-and-publish-your-tag).

## Creare e pubblicare il tag

Dopo aver definito gli elementi dati e le regole, devi creare e pubblicare il tag. Quando crei una build della libreria, devi assegnarla a un ambiente. Le estensioni, le regole e gli elementi dati della build vengono quindi compilati e inseriti nell’ambiente assegnato. Ogni ambiente fornisce un codice da incorporare univoco che consente di integrare la build assegnata nel sito.

I tag Adobe Experience Platform supportano flussi di lavoro di pubblicazione semplici o complessi che devono adattarsi alla distribuzione dell’SDK Web di Adobe Experience Platform. Per ulteriori informazioni, consulta la sezione [Panoramica di pubblicazione](https://experienceleague.adobe.com/docs/experience-platform/tags/publish/overview.html?lang=it).

Per generare e pubblicare il tag:

1. Accedi a experience.adobe.com utilizzando le credenziali Adobe ID.

1. In Adobe Experience Platform, vai a **[!UICONTROL Raccolta dati]** > **[!UICONTROL Tag]**.

1. Select il nuovo tag creato dall&#39;elenco di [!UICONTROL Proprietà tag] per aprirlo.

1. Flusso di pubblicazione ]**di Select dalla barra a sinistra.**[!UICONTROL 

1. **[!UICONTROL Aggiungi libreria]** Select.

1. Nella finestra di dialogo **[!UICONTROL Crea libreria]**, specifica le seguenti informazioni:

   * **[!UICONTROL Nome]**: nome della libreria.

   * **[!UICONTROL Ambiente]**: sviluppo (sviluppo)]**Select dall&#39;elenco.**[!UICONTROL 

1. Select **[!UICONTROL + Aggiungi tutte le risorse modificate]**.

   ![Pubblica - Crea libreria](assets/create-library-aep.png)

1. Salvataggio e compilazione di Select **[!UICONTROL in fase di sviluppo]**.

   Il tag viene salvato e quindi creato per il tuo ambiente di sviluppo. Un punto verde indica la corretta compilazione del tag nell’ambiente di sviluppo.

1. È possibile selezionare **[!UICONTROL ...]** per ricompilare la libreria o spostarla in un ambiente di staging o produzione.

   ![Pubblica - Libreria di compilazione](assets/build-library.png)

{{upgrade-final-step}}

