---
title: Creare O Modificare Una Connessione
description: Scopri come creare o modificare una connessione a un set di dati di Experience Platform in Customer Journey Analytics.
exl-id: b4ac37ca-213b-4118-85e1-8e8f98553c6c
solution: Customer Journey Analytics
feature: Connections
role: Admin
TQID: 'https://experienceleague.adobe.com/90JULA8fFxPQSbVLHr3hJ8o5algJAfNz9SjjLFecyJc'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: cb6c7d24-631f-46e5-9e39-3a2705f73962
    internal-label: Calendar
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 95fa3554038b5e0e9336b8685a19c8fb783a8058
workflow-type: tm+mt
source-wordcount: '11058'
ht-degree: 85%
---
# Creare o modificare una connessione {#create-or-edit-a-connection}

>[!CONTEXTUALHELP]
>id="cja_connections_recordsadded"
>title="Record aggiunti"
>abstract="Il numero di record (righe) aggiunti a una connessione durante l’intervallo di tempo selezionato per i set di dati selezionati."

>[!CONTEXTUALHELP]
>id="cja_connections_recordsskipped"
>title="Record ignorati"
>abstract="Il numero di record (righe) ignorati durante il trasferimento di dati per una connessione durante l’intervallo di tempo selezionato per i set di dati selezionati."

>[!CONTEXTUALHELP]
>id="cja_connections_recordsdeleted"
>title="Record eliminati"
>abstract="Il numero di record (righe) rimossi da una connessione durante l’intervallo di tempo selezionato per i set di dati selezionati."

>[!CONTEXTUALHELP]
>id="cja_connection_lastadded"
>title="Ultima aggiunta"
>abstract="La marca temporale dell’ultimo batch da qualsiasi set di dati trasferito a una connessione."

>[!CONTEXTUALHELP]
>id="cja_connection_enablerollingdatawindow"
>title="Abilita finestra di dati continua"
>abstract="Definisci la conservazione dei dati come finestra continua in mesi a livello di connessione."

>[!CONTEXTUALHELP]
>id="cja_connection_averagenumberofdailyuses"
>title="Numero medio di utilizzi giornalieri"
>abstract="Seleziona un intervallo per il numero di eventi giornalieri previsti per l’intera connessione."

>[!CONTEXTUALHELP]
>id="connections_recordsadded"
>title="Record aggiunti"
>abstract="Il numero di record (righe) aggiunti a una connessione durante l’intervallo di tempo selezionato per i set di dati selezionati."

>[!CONTEXTUALHELP]
>id="connections_recordsskipped"
>title="Record ignorati"
>abstract="Il numero di record (righe) ignorati durante il trasferimento di dati per una connessione durante l’intervallo di tempo selezionato per i set di dati selezionati."

>[!CONTEXTUALHELP]
>id="connections_recordsdeleted"
>title="Record eliminati"
>abstract="Il numero di record (righe) rimossi da una connessione durante l’intervallo di tempo selezionato per i set di dati selezionati."

>[!CONTEXTUALHELP]
>id="connection_lastadded"
>title="Ultima aggiunta"
>abstract="La marca temporale dell’ultimo batch da qualsiasi set di dati trasferito a una connessione."

>[!CONTEXTUALHELP]
>id="connection_enablerollingdatawindow"
>title="Abilita finestra di dati continua"
>abstract="Definisci la conservazione dei dati come finestra continua in mesi a livello di connessione."

>[!CONTEXTUALHELP]
>id="connection_averagenumberofdailyuses"
>title="Numero medio di utilizzi giornalieri"
>abstract="Seleziona un intervallo per il numero di eventi giornalieri previsti per l’intera connessione."

>[!CONTEXTUALHELP]
>id="connection_change_personid"
>title="Cambiare le impostazioni di identità "
>abstract="Se si cambia l’impostazione dell’identità, una volta salvate le modifiche nell’interfaccia Connessioni verranno eliminati i dati di connessione per questo set di dati. Sarà quindi necessario avviare manualmente una retrocompilazione dei dati per il set di dati in base alle nuove impostazioni.<br/><br/>È possibile che si verifichi un ritardo nei report fino al completamento del processo di eliminazione."

>[!CONTEXTUALHELP]
>id="connection_change_accountid"
>title="Cambiare ID account"
>abstract="Una modifica dell’ID account elimina tutti i dati esistenti nella connessione e riacquisisce tutti i dati dal set di dati in base al nuovo ID account. Questa azione può avere implicazioni in termini di costi. <br/><br/>Se selezioni **[!UICONTROL Continua]**, la creazione di report può essere ritardata fino al completamento del processo."

>[!CONTEXTUALHELP]
>id="connection_change_globalaccountid"
>title="Cambiare ID account globale"
>abstract="Una modifica dell’ID account globale elimina tutti i dati esistenti nella connessione e riacquisisce tutti i dati dal set di dati in base al nuovo ID account globale. Questa azione può avere implicazioni in termini di costi. <br/><br/>Se selezioni **[!UICONTROL Continua]**, la creazione di report può essere ritardata fino al completamento del processo."

>[!CONTEXTUALHELP]
>id="connection_change_opportunityid"
>title="Cambiare ID opportunità"
>abstract="Una modifica dell’ID opportunità elimina tutti i dati esistenti nella connessione e riacquisisce tutti i dati dal set di dati in base al nuovo ID opportunità. Questa azione può avere implicazioni in termini di costi. <br/><br/>Se selezioni **[!UICONTROL Continua]**, la creazione di report può essere ritardata fino al completamento del processo."

>[!CONTEXTUALHELP]
>id="connection_change_buyinggroupid"
>title="Cambiare ID gruppo acquisti"
>abstract="Una modifica dell’ID gruppo acquisti elimina tutti i dati esistenti nella connessione e riacquisisce tutti i dati dal set di dati in base al nuovo ID gruppo acquisti. Questa azione può avere implicazioni in termini di costi. <br/><br/>Se selezioni **[!UICONTROL Continua]**, la creazione di report può essere ritardata fino al completamento del processo."

>[!CONTEXTUALHELP]
>id="connection_change_persistentid"
>title="Cambiare ID persistente"
>abstract="Una modifica dell’ID persistente elimina tutti i dati esistenti nella connessione e riacquisisce tutti quelli dal set di dati in base al nuovo ID persistente. Questa azione può avere implicazioni in termini di costi. <br/><br/>Se selezioni **[!UICONTROL Continua]**, la creazione di report può essere ritardata fino al completamento del processo."


>[!CONTEXTUALHELP]
>id="connection_use_primary_identity_namespace"
>title="Utilizza lo spazio dei nomi identità primaria"
>abstract="Rileva e utilizza automaticamente uno spazio dei nomi identityMap definito come **[!UICONTROL primario]**, a ciascun livello di evento."
>additional-url="https://experienceleague.adobe.com/it/docs/experience-platform/identity/features/namespaces" text="Panoramica sullo spazio dei nomi delle identità"


<!-- Start of contextual help entries for CJA connection dialogs -->

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo"
>title="Utilizza questa connessione in Customer Journey Analytics"
>abstract="Questa opzione consente di sfruttare le funzionalità di reporting avanzate di Customer Journey Analytics con la connessione Journey Optimizer. Queste funzionalità consentono di:<ul><li>Eseguire un’analisi approfondita dei dati di Journey Optimizer all’interno di Customer Journey Analytics.</li><li>Modificare la connessione Journey Optimizer e le visualizzazioni dati associate.</li><li>Analizzare gli eventi del percorso, i percorsi della conversazione e le prestazioni della campagna.</li></ul>**Attivando questa opzione, ciascuna riga di dati all’interno della connessione verrà conteggiata ogni mese nella licenza di Customer Journey Analytics. E sarà riportata nell’interfaccia utente di Utilizzo connessioni.**<br><br/> Esplora questa opzione solo se hai dimestichezza con l’utilizzo di ulteriori righe di dati in Customer Journey Analytics. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/integrations/ajo){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_ajo"
>title="Rimuovere questa connessione da Customer Journey Analytics"
>abstract="Questa connessione di Journey Optimizer è attualmente utilizzata in Customer Journey Analytics. La connessione consente di:<ul><li>Eseguire un’analisi approfondita dei dati di Journey Optimizer all’interno di Customer Journey Analytics.</li><li>Modificare la connessione Journey Optimizer e le visualizzazioni dati associate.</li><li>Analizzare gli eventi del percorso, i percorsi della conversazione e le prestazioni della campagna.</li></ul>**Se rimuovi la connessione, non sarà più possibile eseguire analisi approfondite in Customer Journey Analytics. La connessione ed eventuali visualizzazioni dati associate vengono ripristinate allo stato predefinito e non possono più essere modificate.**<br/><br/>**La fatturazione per questa connessione in Customer Journey Analytics include l’intero mese durante il quale la connessione viene rimossa.**<br/><br/> La connessione rimane abilitata in Journey Optimizer. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/integrations/ajo){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge"
>title="Utilizza questa connessione in Customer Journey Analytics"
>abstract="Questa opzione ti consente di sfruttare le funzionalità di reporting avanzate di Customer Journey Analytics con la connessione a Brand Concierge. Queste funzionalità consentono di:<ul><li>Eseguire un’analisi approfondita dei dati di Brand Concierge all’interno di Customer Journey Analytics.</li><li>Modificare la connessione di Brand Concierge e le visualizzazioni dati associate.</li><li>Analizzare il coinvolgimento conversazionale, il sentiment e le metriche di conversione.</li></ul>**Attivando questa opzione, ciascuna riga di dati all’interno della connessione verrà conteggiata ogni mese nella licenza di Customer Journey Analytics. E sarà riportata nell’interfaccia utente di Utilizzo connessioni.**<br><br/> Esplora questa opzione solo se hai dimestichezza con l’utilizzo di ulteriori righe di dati in Customer Journey Analytics. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_brand_concierge"
>title="Rimuovere questa connessione da Customer Journey Analytics"
>abstract="Questa connessione Brand Concierge è attualmente utilizzata in Customer Journey Analyics. La connessione consente di:<ul><li>Eseguire un’analisi approfondita dei dati di Brand Concierge all’interno di Customer Journey Analytics.</li><li>Modificare la connessione di Brand Concierge e le visualizzazioni dati associate.</li><li>Analizzare il coinvolgimento conversazionale, il sentiment e le metriche di conversione.</li></ul>**Se rimuovi la connessione, non sarà più possibile effettuare analisi approfondite in Customer Journey Analytics. La connessione ed eventuali visualizzazioni dati associate vengono ripristinate allo stato predefinito e non possono più essere modificate.**<br/><br/>**La fatturazione per questa connessione in Customer Journey Analytics include l’intero mese durante il quale la connessione viene rimossa.**<br/><br/> La connessione rimane abilitata in Brand Concierge. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage"
>title="Utilizza questa connessione in Customer Journey Analytics"
>abstract="Questa opzione ti consente di sfruttare le funzionalità di reporting avanzate di Customer Journey Analytics con la connessione di utilizzo del prodotto. Queste funzionalità consentono di:<ul><li>Esegui un’analisi approfondita dei dati di di utilizzo del prodotto all’interno di Customer Journey Analytics.</li><li>Modificare la connessione di utilizzo del prodotto e le visualizzazioni dati associate.</li></ul>**Attivando questa opzione, ciascuna riga di dati all’interno della connessione verrà conteggiata ogni mese nella licenza di Customer Journey Analytics. E sarà riportata nell’interfaccia utente di Utilizzo connessioni.**<br><br/> Esplora questa opzione solo se hai dimestichezza con l’utilizzo di ulteriori righe di dati in Customer Journey Analytics. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_product_usage"
>title="Rimuovere questa connessione da Customer Journey Analytics"
>abstract="Questa connessione di utilizzo del prodotto è attualmente utilizzata in Customer Journey Analytics. La connessione consente di:<ul><li>Esegui un’analisi approfondita dei dati di di utilizzo del prodotto all’interno di Customer Journey Analytics.</li><li>Modifica la connessione di utilizzo del prodotto e le visualizzazioni dati associate.</li></ul>**Se rimuovi la connessione, non sarà più possibile eseguire analisi approfondite in Customer Journey Analytics. La connessione ed eventuali visualizzazioni dati associate vengono ripristinate allo stato predefinito e non possono più essere modificate.**<br/><br/>**La fatturazione per questa connessione in Customer Journey Analytics include l’intero mese durante il quale la connessione viene rimossa.**<br/><br/> La connessione rimane abilitata per l’utilizzo del prodotto. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_useincja_legal_section_section"
>title="Implicazioni legali"
>abstract="L’utilizzo di Customer Journey Analytics può comportare costi aggiuntivi in base ai volumi di dati di integrazione. Consulta i [dettagli su fatturazione e utilizzo di Customer Journey Analytics](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)"


>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo_learn_more"
>title="Ulteriori informazioni"
>abstract="[Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge_learn_more"
>title="Ulteriori informazioni"
>abstract="[Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates)."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage_learn_more"
>title="Ulteriori informazioni"
>abstract="[Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/tools/product-usage/usage-overview)."

<!-- End of contextual help entries for CJA connection dialogs -->


L’esperienza del flusso di lavoro di creazione e modifica delle connessioni porta tutte le impostazioni di configurazione del set di dati e della connessione al centro della schermata con un flusso di lavoro facilitato. Il flusso di lavoro fornisce un’esperienza dettagliata di selezione, configurazione e revisione dei set di dati. Il flusso di lavoro consente di specificare informazioni critiche come tipo [set di dati](#dataset-types), dimensioni, schema, ID, stato e identità per ridurre gli errori di configurazione. Di seguito una panoramica delle nuove funzionalità:

* Quando si crea la connessione è possibile abilitare una finestra continua di conservazione dei dati.
* È possibile aggiungere e rimuovere i set di dati da una connessione. Quando si rimuove un set di dati, questo viene rimosso dalla connessione e influisce su tutte le visualizzazioni dati associate e sui progetti Analysis Workspace sottostanti.
* Puoi abilitare e richiedere dati di retrocompilazione per set di dati.
* Per richiedere un’altra retrocompilazione, puoi modificare i set di dati.
* Puoi importare dati esistenti per set di dati.


>[!BEGINSHADEBOX]

Vedi ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Connetti a origini dati](https://experienceleague.adobe.com/it/docs/customer-journey-analytics-learn/tutorials/connections/connecting-customer-journey-analytics-to-data-sources-in-platform){target="_blank"} per un video dimostrativo.

>[!ENDSHADEBOX]


## Prerequisiti

Il numero massimo di set di dati che puoi aggiungere a una connessione è limitato a 100. Il mix dipende dal pacchetto di Customer Journey Analytics acquistato dalla tua azienda.

In caso di dubbi sul pacchetto di Customer Journey Analytics di cui disponi, contatta l’amministratore.

| Pacchetto **Select** | Pacchetto **Foundation** |
| --- | --- |
| Qualsiasi combinazione di set di dati evento, profilo, ricerca o riepilogo, per un massimo di 100 | Un set di dati evento per connessione |
|  | Fino a 99 set di dati di profilo, di ricerca o di riepilogo per connessione |

{style="table-layout:auto"}

## Creare una connessione {#create-connection}

Per creare una connessione:

1. In Customer Journey Analytics, seleziona **[!UICONTROL Connessioni]**, facoltativamente da **[!UICONTROL Gestione dati]**, nel menu principale.
1. Seleziona **[!UICONTROL Crea nuova connessione]**.

Ora puoi [modificare i dettagli della connessione](#edit-a-connection).

## Modificare una connessione {#edit-connection}

La modalità di modifica della connessione dipende dal pacchetto Customer Journey Analytics di cui disponi della licenza:

* [Customer Journey Analytics](#customer-journey-analytics)
* [Customer Journey Analytics B2B Edition](#customer-journey-analytics-b2b-edition)

### Customer Journey Analytics

Nella schermata **[!UICONTROL Connessioni]** > **[!UICONTROL *Nome della connessione *]**:

![Impostazioni di connessione senza titolo](assets/create-conn1.png)

1. Configura le impostazioni della connessione.

   | Impostazione | Descrizione |
   | --- | --- |
   | **[!UICONTROL Nome connessione]** | Assegna un nome univoco alla connessione. |
   | **[!UICONTROL Descrizione connessione]** | Descrivi lo scopo di questa connessione. |
   | **[!UICONTROL Tag]** | Specifica i tag da aggiungere alla connessione in modo da poterli utilizzare per cercare la connessione in un secondo momento. |
   | **[!UICONTROL Abilita finestra di dati continua]** | La casella di controllo, se selezionata, consente di definire un’impostazione di conservazione dei dati di Customer Journey Analytics come finestra continua in mesi (1 mese, 3 mesi, 6 mesi, ecc.), a livello di connessione.<p>La conservazione dei dati si basa sulle marche temporali dei set di dati dell’evento e si applica solo ai set di dati dell’evento. Non esiste alcuna impostazione di finestra continua per i set di dati di profilo o di ricerca, in quanto non sono disponibili marche temporali applicabili. Tuttavia, se la connessione include un profilo o set di dati di ricerca (oltre a uno o più set di dati evento), tali dati verranno conservati per lo stesso periodo di tempo.<p> Il vantaggio principale consiste nell’archiviare o generare rapporti solo sui dati applicabili e utili, nonché nell’eliminare i dati meno recenti che non sono più utili. Ti aiuta a rispettare i limiti del tuo contratto e riduce il rischio di sovraccosti.<p><ul><li>Se lasci l’impostazione predefinita (non selezionata), il periodo di conservazione viene sostituito dall’impostazione di conservazione dei dati di Adobe Experience Platform. Se disponi di un valore di 25 mesi di dati in Experience Platform, Customer Journey Analytics può ottenere 25 mesi di dati tramite retrocompilazione. Eliminando 10 di questi mesi in Experience Platform, Customer Journey Analytics mantiene i restanti 15 mesi.</li><li>Se abiliti una finestra di dati continua, in **[!UICONTROL Seleziona il numero di mesi]** specifica il numero di mesi per i quali abiliti tale finestra. |
   | **[!UICONTROL Sandbox]** | Scegli una sandbox in Experience Platform che contiene i set di dati per cui desideri creare una connessione.<p>Adobe Experience Platform fornisce [sandbox](https://experienceleague.adobe.com/it/docs/experience-platform/sandbox/home) che permettono di suddividere una singola istanza di Platform in ambienti virtuali separati, utili per le attività di sviluppo ed evoluzione delle applicazioni dell’esperienza digitale. Puoi considerare le sandbox come “silos di dati” che contengono set di dati. Le sandbox vengono utilizzate per controllare l’accesso ai set di dati.<p>Dopo aver selezionato la sandbox, la barra a sinistra mostra tutti i set di dati nella sandbox da cui puoi richiamarli. |
   | **[!UICONTROL Aggiungere set di dati]** | Seleziona ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL Aggiungi set di dati]** per aggiungere set di dati. Se la connessione non dispone ancora di set di dati, puoi selezionare anche **[!UICONTROL Aggiungi set di dati]** nella tabella dei set di dati. |


   Per i set di dati configurati, la tabella dei set di dati presenta le seguenti colonne:

   | Colonna | Descrizione |
   |---|---|
   | **[!UICONTROL Nome del set di dati]** | Seleziona uno o più set di dati da richiamare in Customer Journey Analytics e seleziona **[!UICONTROL Aggiungi]**.<p>Se sono presenti molti set di dati tra cui scegliere, puoi cercare quelli giusti utilizzando la barra di ricerca apposita sopra l’elenco dei set di dati. |
   | ![Altro](/help/assets/icons/More.svg) | Seleziona ![Altro](/help/assets/icons/More.svg) per aprire un menu di scelta rapida per il set di dati selezionato. In base al tipo di set di dati, puoi selezionare:<ul><li>![CrossSize75](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL Elimina set di dati]** per [eliminare un set di dati](#delete-a-dataset).</li><li>![Modifica](/help/assets/icons/Edit.svg) **[!UICONTROL Modifica set di dati]** per [modificare un set di dati](#edit-a-dataset).</li><li>![Cronologia](/help/assets/icons/History.svg) **[!UICONTROL Retrocompilazioni precedenti]** per visualizzare le [retrocompilazioni precedenti del set di dati](#past-backfills). |
   | **[!UICONTROL Ultimo aggiornamento]** | Solo per i set di dati evento, questa impostazione viene impostata automaticamente sul campo marca temporale predefinito dagli schemi basati su eventi in Experience Platform. “N/A” significa che il set di dati non contiene dati. |
   | **[!UICONTROL Numero di record]** | Totale dei record del mese precedente per il set di dati in Experience Platform. |
   | **[!UICONTROL Schema]** | Lo [schema](https://experienceleague.adobe.com/it/docs/experience-platform/xdm/schema/composition) in base al quale è stato creato il set di dati in Adobe Experience Platform. |
   | **[!UICONTROL Tipo di set di dati]** | Per ogni set di dati aggiunto alla connessione, Customer Journey Analytics imposta automaticamente il [tipo di set di dati](#dataset-types) in base ai dati in arrivo. Esistono 3 tipi diversi di set di dati: dati evento, dati profilo e dati di ricerca. Nella tabella seguente puoi trovare una spiegazione dei tipi di set di dati. |
   | **[!UICONTROL Uniti]** | Se un set di dati è [abilitato per l&#39;unione nell&#39;interfaccia utente della connessione](/help/stitching/use-stitching-ui.md), il valore è **[!UICONTROL true]**. In caso contrario, il valore è **[!UICONTROL false]**. I set di dati uniti che sono il risultato della [richiesta di unione](/help/stitching//use-stitching.md) non sono identificati come uniti in questa tabella e per impostazione predefinita hanno un valore di **[!UICONTROL false]**. |
   | **[!UICONTROL Granularità]** | La granularità dei dati nel set di dati; applicabile solo per i set di dati di riepilogo. |
   | **[!UICONTROL Tipo di origine dati]** | Il tipo di origine dati del set di dati. Non applicabile per i set di dati di riepilogo. |
   | **[!UICONTROL ID persona]** | ID persona utilizzato per supportare la generazione di rapporti basati su persone per il set di dati. |
   | **[!UICONTROL Chiave]** | La chiave utilizzata per un set di dati di ricerca. |
   | **[!UICONTROL Chiave corrispondente]** | La chiave corrispondente utilizzata per un set di dati di ricerca. |
   | **[!UICONTROL Importa nuovi dati]** | Stato dell’importazione di nuovi dati per il set di dati: <p>![Stato verde](assets/status-green.svg)   **[!UICONTROL _x _Attivo]**&#x200B;se il set di dati è configurato per l’importazione di nuovi dati e<p>![Stato grigio](assets/status-gray.svg)   **[!UICONTROL _x Disattivato_]** se il set di dati è configurato per non importare nuovi dati. |
   | **[!UICONTROL Retrocompilazione dei dati]** | Stato dei dati di retrocompilazione per il set di dati.<p>![Stato rosso](assets/status-red.svg)   **[!UICONTROL _x _retrocompilazioni non riuscite]**&#x200B;per il numero di retrocompilazioni non riuscite,<p>![Stato rosso](assets/status-orange.svg)   **[!UICONTROL _x _retrocompilazioni in elaborazione]**&#x200B;per il numero di retrocompilazioni in elaborazione,<p>![Stato verde](assets/status-green.svg)   **[!UICONTROL _x _retrocompilazioni completate]**&#x200B;per il numero di retrocompilazioni completate e<p>![Stato grigio](assets/status-gray.svg)   **[!UICONTROL _Disattivato_]** se non è configurata alcuna retrocompilazione. |

   Puoi cercare un set di dati specifico utilizzando il campo di ![ricerca](/help/assets/icons/Search.svg).

### Customer Journey Analytics B2B Edition

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

Nella schermata **[!UICONTROL Connessioni]** > **[!UICONTROL *Nome della connessione *]**:

![Impostazioni di connessione senza titolo](assets/create-conn1-b2b.png)

1. Configura le impostazioni della connessione.

   | Impostazione | Descrizione |
   | --- | --- |
   | **[!UICONTROL Nome connessione]** | Assegna un nome univoco alla connessione. |
   | **[!UICONTROL Descrizione connessione]** | Descrivi lo scopo di questa connessione. |
   | **[!UICONTROL Tag]** | Specifica i tag da aggiungere alla connessione in modo da poterli utilizzare per cercare la connessione in un secondo momento. |
   | **[!UICONTROL ID primario]** | Seleziona l’ID primario corretto per la connessione: <ul><li>![Utente](/help/assets/icons/User.svg) **[!UICONTROL Persona]** per una connessione basata su persona in genere utilizzata in uno scenario B2C.</li><li> ![Creazione](/help/assets/icons/Building.svg) **[!UICONTROL Account]** per una connessione basata su account in genere utilizzata in uno scenario B2B.</li></ul>Non appena aggiungi uno o più set di dati alla connessione, non potrai più modificare l’ID primario. <br/>La selezione dell&#39;ID primario definisce se la connessione è basata su persona o su account. La base di connessione determina le [impostazioni](#dataset-settings) disponibili per alcuni tipi di set di dati. |
   | **[!UICONTROL Contenitori opzionali]** | Se hai selezionato ![Creazione](/help/assets/icons/Building.svg) **[!UICONTROL Account]** come **[!UICONTROL ID primario]**, seleziona ulteriori contenitori.<ul><li>**[!UICONTROL Account globale]**: abilita la configurazione degli account globali in una connessione.</li><li>**[!UICONTROL Opportunità]**: abilita la configurazione delle opportunità in una connessione.</li><li>**[!UICONTROL Gruppo acquisti]**: abilita la configurazione dei gruppi di acquisto in una connessione.</li><ul> |
   | **[!UICONTROL Sandbox]** | Scegli una sandbox in Experience Platform che contiene i set di dati per cui desideri creare una connessione.<p>Adobe Experience Platform fornisce [sandbox](https://experienceleague.adobe.com/it/docs/experience-platform/sandbox/home) che permettono di suddividere una singola istanza di Platform in ambienti virtuali separati, utili per le attività di sviluppo ed evoluzione delle applicazioni dell’esperienza digitale. Puoi considerare le sandbox come “silos di dati” che contengono set di dati. Le sandbox vengono utilizzate per controllare l’accesso ai set di dati.<p>Dopo aver selezionato la sandbox, la barra a sinistra mostra tutti i set di dati nella sandbox da cui puoi richiamarli. |
   | **[!UICONTROL Abilita finestra di dati continua]** | La casella di controllo, se selezionata, consente di definire un’impostazione di conservazione dei dati di Customer Journey Analytics come finestra continua in mesi (1 mese, 3 mesi, 6 mesi, ecc.), a livello di connessione.<p>La conservazione dei dati si basa sulle marche temporali dei set di dati dell’evento e si applica solo ai set di dati dell’evento. Non esiste alcuna impostazione di finestra continua per i set di dati di profilo o di ricerca, in quanto non sono disponibili marche temporali applicabili. Tuttavia, se la connessione include un profilo o set di dati di ricerca (oltre a uno o più set di dati evento), tali dati verranno conservati per lo stesso periodo di tempo.<p> Il vantaggio principale consiste nell’archiviare o generare rapporti solo sui dati applicabili e utili, nonché nell’eliminare i dati meno recenti che non sono più utili. Ti aiuta a rispettare i limiti del tuo contratto e riduce il rischio di sovraccosti.<p><ul><li>Se lasci l’impostazione predefinita (non selezionata), il periodo di conservazione viene sostituito dall’impostazione di conservazione dei dati di Adobe Experience Platform. Se disponi di un valore di 25 mesi di dati in Experience Platform, Customer Journey Analytics può ottenere 25 mesi di dati tramite retrocompilazione. Eliminando10 di questi mesi in Platform, Customer Journey Analytics mantiene i restanti 15 mesi.</li><li>Se abiliti una finestra di dati continua, in **[!UICONTROL Seleziona il numero di mesi]** specifica il numero di mesi per i quali abiliti tale finestra. |
   | **[!UICONTROL Aggiungere set di dati]** | Seleziona ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL Aggiungi set di dati]** per [aggiungere set di dati](#add-datasets). Se la connessione non dispone ancora di set di dati, puoi selezionare anche **[!UICONTROL Aggiungi set di dati]** nella tabella dei set di dati. |


   Per i set di dati configurati, la tabella dei set di dati presenta le seguenti colonne:

   | Colonna | Descrizione |
   |---|---|
   | **[!UICONTROL Nome del set di dati]** | Seleziona uno o più set di dati da richiamare in Customer Journey Analytics e seleziona **[!UICONTROL Aggiungi]**.<p>Se sono presenti molti set di dati tra cui scegliere, puoi cercare quelli giusti utilizzando la barra di ricerca apposita sopra l’elenco dei set di dati. |
   | ![Altro](/help/assets/icons/More.svg) | Seleziona ![Altro](/help/assets/icons/More.svg) per aprire un menu di scelta rapida per il set di dati selezionato. In base al tipo di set di dati, puoi selezionare:<ul><li>![CrossSize75](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL Elimina set di dati]** per [eliminare un set di dati](#delete-a-dataset).</li><li>![Modifica](/help/assets/icons/Edit.svg) **[!UICONTROL Modifica set di dati]** per [modificare un set di dati](#edit-a-dataset).</li><li>![Cronologia](/help/assets/icons/History.svg) **[!UICONTROL Retrocompilazioni precedenti]** per visualizzare le [retrocompilazioni precedenti del set di dati](#past-backfills). |
   | **[!UICONTROL Ultimo aggiornamento]** | Solo per i set di dati evento, questa impostazione viene impostata automaticamente sul campo marca temporale predefinito dagli schemi basati su eventi in Experience Platform. “N/A” significa che il set di dati non contiene dati. |
   | **[!UICONTROL Numero di record]** | Totale dei record del mese precedente per il set di dati in Experience Platform. |
   | **[!UICONTROL Schema]** | Lo [schema](https://experienceleague.adobe.com/it/docs/experience-platform/xdm/schema/composition) in base al quale è stato creato il set di dati in Adobe Experience Platform. |
   | **[!UICONTROL Tipo di set di dati]** | Per ogni set di dati aggiunto alla connessione, Customer Journey Analytics imposta automaticamente il [tipo di set di dati](#dataset-types) in base ai dati in arrivo. |
   | **[!UICONTROL Granularità]** | La granularità dei dati nel set di dati; applicabile solo per i set di dati di riepilogo. |
   | **[!UICONTROL Tipo di origine dati]** | Il tipo di origine dati del set di dati. Non applicabile per i set di dati di riepilogo. |
   | **[!UICONTROL ID account]** | (visualizzato solo per le connessioni basate su account) L’ID account utilizzato per supportare il reporting basato su account per il set di dati. |
   | **[!UICONTROL ID account globale]** | (visualizzato solo per le connessioni basate su account) L’ID account globale utilizzato per supportare la generazione di rapporti basati su account per il set di dati. |
   | **[!UICONTROL ID gruppo acquisti]** | (visualizzato solo per le connessioni basate su account) L&#39;ID del gruppo acquisti utilizzato per cercare i dati del gruppo acquisti. |
   | **[!UICONTROL ID opportunità]** | (visualizzato solo per le connessioni basate su account) L’ID opportunità utilizzato per cercare i dati dell’opportunità. |
   | **[!UICONTROL ID persona]** | ID persona utilizzato per supportare la generazione di rapporti basati su persone per il set di dati. |
   | **[!UICONTROL Chiave]** | La chiave utilizzata per un set di dati di ricerca. |
   | **[!UICONTROL Chiave corrispondente]** | La chiave corrispondente utilizzata per un set di dati di ricerca. |
   | **[!UICONTROL Importa nuovi dati]** | Stato dell’importazione di nuovi dati per il set di dati: <p>![Stato verde](assets/status-green.svg)   **[!UICONTROL _x _Attivo]**&#x200B;se il set di dati è configurato per l’importazione di nuovi dati e<p>![Stato grigio](assets/status-gray.svg)   **[!UICONTROL _x Disattivato_]** se il set di dati è configurato per non importare nuovi dati. |
   | **[!UICONTROL Retrocompilazione dei dati]** | Stato dei dati di retrocompilazione per il set di dati.<p>![Stato rosso](assets/status-red.svg)   **[!UICONTROL _x _retrocompilazioni non riuscite]**&#x200B;per il numero di retrocompilazioni non riuscite,<p>![Stato rosso](assets/status-orange.svg)   **[!UICONTROL _x _retrocompilazioni in elaborazione]**&#x200B;per il numero di retrocompilazioni in elaborazione,<p>![Stato verde](assets/status-green.svg)   **[!UICONTROL _x _retrocompilazioni completate]**&#x200B;per il numero di retrocompilazioni completate e<p>![Stato grigio](assets/status-gray.svg)   **[!UICONTROL _Disattivato_]** se non è configurata alcuna retrocompilazione. |

   Puoi cercare un set di dati specifico utilizzando il campo di ![ricerca](/help/assets/icons/Search.svg).

## Set di dati {#datasets}

[Aggiungi uno o più set di dati](#add-datasets) o [modifichi i set di dati esistenti](#edit-a-dataset) come parte del flusso di lavoro della connessione.

>[!NOTE]
>
>I valori precedenti al 1900 per i campi Data e Data-ora vengono sostituiti con `null` prima dell’acquisizione.<br/>Le righe di un evento o di un set di dati di riepilogo con una marca temporale prima del 1900 vengono eliminate.


{{relational-model-based}}


>[!CONTEXTUALHELP]
>id="cja_connection_primaryid"
>title="ID primario"
>abstract="Seleziona l’ID primario corretto per la connessione: Persona per uno scenario B2C. Account per uno scenario B2B."

>[!CONTEXTUALHELP]
>id="cja_connection_optionalcontainers"
>title="Contenitori opzionali"
>abstract="Seleziona contenitori aggiuntivi.<br/><br/>**[!UICONTROL Account globale &#x200B;]**: consente la configurazione di account globali in una connessione.<br/>**[!UICONTROL Opportunità]**: consente la configurazione di opportunità in una connessione.<br/>**[!UICONTROL Gruppo acquisti &#x200B;]**: abilita la configurazione dei gruppi di acquisto in una connessione."

>[!CONTEXTUALHELP]
>id="cja_connection_accountid"
>title="ID account"
>abstract="Seleziona un ID account tra i campi di identità non di persona o non di identità disponibili definite negli schemi di set di dati in Experience Platform. I valori contenuti vengono utilizzati come identificatori di account univoci a livello di riga, ogni volta che le informazioni sull’ID account correlate non sono disponibili nel set di dati Da persona ad account."

>[!CONTEXTUALHELP]
>id="cja_connection_accountfield"
>title="Campo account"
>abstract="Seleziona un campo che rappresenta l’ID account (l’identificatore univoco di un account)."

>[!CONTEXTUALHELP]
>id="cja_connection_globalaccountid"
>title="ID account globale"
>abstract="Seleziona un ID account globale (l’identificatore univoco di un account globale) dalle identità disponibili definite nello schema del set di dati in Experience Platform."

>[!CONTEXTUALHELP]
>id="cja_connection_opportunityid"
>title="ID opportunità"
>abstract="Seleziona un ID opportunità (l’identificatore univoco di un’opportunità) dalle identità disponibili definite nello schema del set di dati in Experience Platform."

>[!CONTEXTUALHELP]
>id="cja_connection_buyinggroupid"
>title="ID gruppo di acquisto"
>abstract="Seleziona un ID gruppo acquisti (l’identificatore univoco per un gruppo acquisti) dalle identità disponibili definite nello schema del set di dati in Experience Platform."

>[!CONTEXTUALHELP]
>id="cja_connection_personid"
>title="ID persona"
>abstract="Seleziona un ID persona (l’identificatore univoco di una persona) dalle identità disponibili definite nello schema del set di dati in Experience Platform."

>[!CONTEXTUALHELP]
>id="cja_connection_matchingkey"
>title="Chiave corrispondente"
>abstract="Seleziona un campo da unire in uno dei set di dati dell’evento. Se questo elenco è vuoto, probabilmente non hai aggiunto o configurato un set di dati evento."

>[!CONTEXTUALHELP]
>id="cja_connection_importnewdata"
>title="Importa nuovi dati"
>abstract="Eventuali nuovi batch aggiunti al set di dati di Experience Platform verranno aggiunti automaticamente a questa connessione e resi disponibili per l’analisi."

>[!CONTEXTUALHELP]
>id="cja_connection_datasetbackfill"
>title="Retrocompilazione set di dati"
>abstract="Questa opzione esegue la retrocompilazione dei dati esistenti (storici) da Experience Platform per questo set di dati nella connessione."

>[!CONTEXTUALHELP]
>id="cja_connection_transformdataset"
>title="Trasforma set di dati"
>abstract="Questa opzione trasforma il set di dati in modo che possa essere utilizzato per ricerche basate su persone in scenari B2B. Una volta attivata questa opzione, la trasformazione del set di dati è irreversibile."

>[!CONTEXTUALHELP]
>id="cja_connection_connectionmap"
>title="Mappa della connessione"
>abstract="La Mappa di connessione visualizza le relazioni tra evento, persona, account e set di dati di ricerca rilevanti (come opportunità, membri della campagna e altro)."

>[!CONTEXTUALHELP]
>id="connection_primaryid"
>title="ID primario"
>abstract="Seleziona l’ID primario corretto per la connessione: Persona per uno scenario B2C. Account per uno scenario B2B."

>[!CONTEXTUALHELP]
>id="connection_optionalcontainers"
>title="Contenitori opzionali"
>abstract="Seleziona contenitori aggiuntivi.<br/><br/>**[!UICONTROL Account globale &#x200B;]**: consente la configurazione di account globali in una connessione.<br/>**[!UICONTROL Opportunità]**: consente la configurazione di opportunità in una connessione.<br/>**[!UICONTROL Gruppo acquisti &#x200B;]**: abilita la configurazione dei gruppi di acquisto in una connessione."

>[!CONTEXTUALHELP]
>id="connection_personid"
>title="ID persona"
>abstract="Seleziona un ID persona tra le identità disponibili definite negli schemi di set di dati in Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_accountid"
>title="ID account"
>abstract="Seleziona un ID account (identificatore univoco per un account) dalle identità disponibili definite nello schema del set di dati in Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_personid"
>title="ID persona persistente"
>abstract="Seleziona un campo di tipo identità o identityMap disponibile su tutti gli eventi, ad esempio il campo contenente gli ECID. Questi identificatori saranno elevati agli ID persona dello spazio dei nomi dell’identificatore della persona configurato in precedenza."

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_accountid"
>title="ID account"
>abstract="Facoltativamente, seleziona un ID account dai campi di identità non di persona o non di identità disponibili definiti nello schema XDM. I valori contenuti verranno utilizzati come identificatore univoco dell’account a livello di riga, ogni volta che le informazioni sull’ID account correlate non sono disponibili nel set di dati da persona ad account."

>[!CONTEXTUALHELP]
>id="connection_accountfield"
>title="Campo account"
>abstract="Seleziona un campo che rappresenta l’ID account (l’identificatore univoco di un account)."

>[!CONTEXTUALHELP]
>id="connection_globalaccountid"
>title="ID account globale"
>abstract="Seleziona un ID account globale (l’identificatore univoco di un account globale) dalle identità disponibili definite nello schema del set di dati in Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_opportunityid"
>title="ID opportunità"
>abstract="Seleziona un ID opportunità (l’identificatore univoco di un’opportunità) dalle identità disponibili definite nello schema del set di dati in Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_buyinggroupid"
>title="ID gruppo di acquisto"
>abstract="Seleziona un ID gruppo acquisti (l’identificatore univoco per un gruppo acquisti) dalle identità disponibili definite nello schema del set di dati in Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_matchingkey"
>title="Chiave corrispondente"
>abstract="Seleziona un campo da unire in uno dei set di dati dell’evento. Se questo elenco è vuoto, probabilmente non hai aggiunto o configurato un set di dati evento."

>[!CONTEXTUALHELP]
>id="connection_matchingkeytype"
>title="Tipo di chiave di corrispondenza"
>abstract="Seleziona la modalità di unione: in base a una corrispondenza per campo o per contenitore.<br/><br/>**[!UICONTROL Corrispondenza per campo &#x200B;]**: seleziona un campo da unire in uno dei set di dati dell’evento. Se questo elenco è vuoto, probabilmente non hai aggiunto o configurato un set di dati evento.<br/>**[!UICONTROL Corrispondenza per contenitore]**: seleziona un contenitore da utilizzare per l’unione con uno dei set di dati dell’evento."

>[!CONTEXTUALHELP]
>id="connection_importnewdata"
>title="Importa nuovi dati"
>abstract="Eventuali nuovi batch aggiunti al set di dati di Experience Platform verranno aggiunti automaticamente a questa connessione e resi disponibili per l’analisi."

>[!CONTEXTUALHELP]
>id="connection_datasetbackfill"
>title="Retrocompilazione set di dati"
>abstract="Questa opzione esegue la retrocompilazione dei dati esistenti (storici) da Experience Platform per questo set di dati nella connessione."

>[!CONTEXTUALHELP]
>id="connection_transformdataset"
>title="Trasforma set di dati"
>abstract="Questa opzione trasforma il set di dati in modo che possa essere utilizzato per ricerche basate su persone in scenari B2B. Una volta attivata questa opzione, la trasformazione del set di dati è irreversibile."

>[!CONTEXTUALHELP]
>id="connection_connectionmap"
>title="Mappa della connessione"
>abstract="La Mappa di connessione visualizza le relazioni tra evento, persona, account e set di dati di ricerca rilevanti (come opportunità, membri della campagna e altro)."

>[!CONTEXTUALHELP]
>id="connection_stitching_enable"
>title="Abilitare l’unione di identità"
>abstract="Abilita l’unione di identità per elevare questo set di dati evento per l’analisi cross-channel."
>additional-url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/stitching/overview" text="Panoramica sull’unione delle identità"

>[!CONTEXTUALHELP]
>id="connection_stitching_dialog"
>title="Unione delle identità"
>abstract="L’unione delle identità ricava le informazioni sull’identità utente da un set di dati o dal grafo di identità. Questo processo può includere l’unione di dati utente provenienti da sessioni autenticate e non autenticate.<br/><br/>L’utente è responsabile del rispetto delle leggi e delle normative applicabili. Nell’ambito di tali requisiti di conformità, prima di attivare l’unione delle identità su un set di dati dovrai ottenere le necessarie autorizzazioni degli utenti finali."
>additional-url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/stitching/overview" text="Panoramica sull’unione delle identità"

>[!CONTEXTUALHELP]
>id="connection_persistentid"
>title="ID persistente"
>abstract="Seleziona un ID persistente dalle identità disponibili. Un ID persistente è un identificatore disponibile su tutti gli eventi nel set di dati evento."
>additional-url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/stitching/overview" text="Panoramica sull’unione delle identità"

>[!CONTEXTUALHELP]
>id="connection_lookbackwindow"
>title="Intervallo di ripetizione"
>abstract="Seleziona il periodo di tempo appropriato per l’intervallo di ripetizione da utilizzare nell’unione delle identità."
>additional-url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/stitching/overview" text="Panoramica sull’unione delle identità"

>[!CONTEXTUALHELP]
>id="connection_namespace_map"
>title="Mappa di identità dello spazio dei nomi"
>abstract="Seleziona lo spazio dei nomi da utilizzare per scegliere l’identificatore dalla mappa di identità."
>additional-url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/stitching/overview" text="Panoramica sull’unione delle identità"

>[!CONTEXTUALHELP]
>id="connection_namespace_graph"
>title="Grafo delle identità dello spazio dei nomi"
>abstract="Seleziona lo spazio dei nomi da utilizzare per scegliere l’identificatore dal grafo di identità."
>additional-url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/stitching/overview" text="Panoramica sull’unione delle identità"


### Tipi di set di dati {#dataset-types}

Per ogni set di dati aggiunto alla connessione, [!UICONTROL Customer Journey Analytics] imposta automaticamente il tipo di set di dati in base ai dati in arrivo.

>[!IMPORTANT]
>
>Aggiungi almeno un set di dati di riepilogo o evento (standard oppure di tipo ad hoc o relazionale) alla connessione.

Esistono diversi tipi di set di dati: dati [!UICONTROL Evento], dati [!UICONTROL Profilo], dati [!UICONTROL Ricerca] e dati [!UICONTROL Riepilogo], ciascuno costruito sul corrispondente schema basato su XDM.

| Tipo di set di dati | Descrizione | Marca temporale | Schema | ID persona <br/> ID account [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} |
|---|---|---|---|---|
| **[!UICONTROL Evento]** | Dati che rappresentano eventi nel tempo. Ad esempio visite web, interazioni, transazioni, dati POS, dati dei sondaggi, dati ad impression, ecc. Questi dati possono essere ad esempio tipici dati di click-stream, con un ID cliente o un ID cookie e una marca temporale. Con i dati evento, hai la flessibilità di scegliere quale ID usare come ID persona. | L&#39;impostazione avviene automaticamente sulla marca temporale predefinita dagli schemi basati su evento in [!UICONTROL Experience Platform]. | Qualsiasi schema incorporato o personalizzato basato su una classe XDM con il comportamento *Serie temporali*. Alcuni esempi includono *XDM Experience Event* o *XDM Decision Event*. | Puoi scegliere quale ID persona o ID account [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} desideri includere. Ogni schema di set di dati definito in Experience Platform può avere un proprio set di una o più identità definite e associate a uno spazio dei nomi delle identità. Ognuna di queste identità può essere utilizzata come ID persona o ID account [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. Alcuni esempi includono ID cookie, ID di unione, ID utente, Codice di tracciamento, ID account [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}, e così via. |
| **[!UICONTROL Ricerca]** | Ora puoi aggiungere set di dati come ricerche di campi all’interno di tutti i tipi di set di dati: Profilo, Ricerca ed Evento (l’ultimo è sempre stato supportato). Questa funzionalità aggiuntiva estende la capacità di Customer Journey Analytics di supportare modelli di dati complessi, tra cui B2B. Questi dati vengono utilizzati per cercare i valori o le chiavi presenti nei dati Evento, Profilo o Ricerca. Puoi aggiungere fino a tre livelli di ricerca. Ad esempio, puoi caricare dati ricerca per mappare gli ID numerici presenti nei dati evento sui nomi dei prodotti. Per un esempio, consulta l’[esempio B2B](/help/use-cases/b2b/example.md). <br/><br/>**Nota**: <ul><li>[I campi derivati](/help/data-views/derived-fields/derived-fields.md) non possono essere utilizzati come chiavi corrispondenti per le ricerche nelle connessioni.</li><li>Le ricerche di grandi dimensioni non sono supportate per [Chiavi gestite dal cliente](/help/privacy/cmk.md) e [Set di dati ad hoc](#ad-hoc-dataset).</li></ul> | N/D | Qualsiasi schema incorporato o personalizzato basato su una classe XDM con comportamento *Record*, ad eccezione della classe *Profilo individuale XDM*. | N/D |
| **[!UICONTROL Profilo]** | Dati applicati all’account, a persone, utenti, o clienti nei dati  [!UICONTROL Evento]. Ad esempio, consente di caricare dati di gestione delle relazioni con i clienti riguardanti i tuoi clienti. | N/D | Qualsiasi schema incorporato o personalizzato basato sulla classe *Profilo individuale XDM*. | Puoi scegliere quale ID persona o ID account [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} desideri includere. Per ogni set di dati (esclusi i set di dati di riepilogo) definito in [!DNL Experience Platform], viene definito anche un proprio set di uno o più ID persona o ID account [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. Per esempio ID cookie, ID di unione, ID utente, Codice di tracciamento, ID account, e così via.<br>![ID persona &#x200B;](assets/person-id.png)**Nota**: se crei una connessione che include set di dati con ID diversi, comparirà anche nei rapporti. Per unire i set di dati, devi utilizzare lo stesso ID persona o ID account [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. |
| **Riepilogo** | Dati di serie temporali che non sono associati a un singolo ID persona. I dati di riepilogo rappresentano i dati aggregati a un diverso livello di aggregazione, ad esempio le campagne. Puoi utilizzare questi dati in Customer Journey Analytics per supportare vari casi d’uso. Per ulteriori informazioni, consulta [Dati di riepilogo](/help/data-views/summary-data.md). | Viene impostato automaticamente sul campo marca temporale predefinito dagli schemi delle metriche di riepilogo basati sull’evento in Experience Platform. È supportata solo la granularità oraria o giornaliera. | Qualsiasi schema incorporato o personalizzato basato sulla classe *Metriche di riepilogo XDM*. | N/D |

In alternativa, i tipi di set di dati elencati sopra possono essere basati su uno schema ad hoc o relazionale, anziché su uno schema generico basato su XDM.

| Tipo di set di dati | Descrizione | Marca temporale | Schema | ID persona |
|---|---|---|---|---|
| **[!UICONTROL Ad hoc]** | Dati ad hoc basati su uno [schema ad hoc](https://experienceleague.adobe.com/it/docs/experience-platform/xdm/api/ad-hoc) con campi a cui viene assegnato uno spazio dei nomi per l&#39;utilizzo unicamente da un singolo set di dati. | Dipende dal tipo di set di dati selezionato per il set di dati ad hoc. | Qualsiasi schema ad hoc costruito su una classe basata sul comportamento *ad hoc* | Dipende dal tipo di set di dati selezionato per il set di dati ad hoc. |
| **[!UICONTROL Relazionale]** | Dati relazionali basati su uno schema relazionale. | Dipende dal tipo di set di dati selezionato per il set di dati relazionale. | Qualsiasi schema relazionale. | Dipende dal tipo di set di dati selezionato per il set di dati relazionale. |

{{relational-dataset-important}}

### Aggiungere set di dati

Puoi aggiungere uno o più set di dati di Experience Platform quando crei o modifichi una connessione.

#### Per connessioni basate su persone

1. In **[!UICONTROL Connessione]** > interfaccia **[!UICONTROL _Nome della connessione_]**, seleziona ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL Aggiungi set di dati]**.

1. Durante il passaggio ➊ **[!UICONTROL Seleziona set di dati]**, viene visualizzato un elenco dei set di dati di Experience Platform.

   ![Selezionare un set di dati](assets/select-datasets.png)

   Per ogni set di dati, l’elenco mostra:

   | Colonna | Descrizione |
   |---|---|
   | **[!UICONTROL Set di dati]** | Nome del se di dati. Seleziona il nome per indirizzarti al set di dati in Experience Platform. Select ![InfoOutline](/help/assets/icons/InfoOutline.svg) per visualizzare un popup con ulteriori dettagli per il set di dati. Puoi selezionare **[!UICONTROL Modifica in Platform]** per modificare il set di dati direttamente in Experience Platform. |
   | **[!UICONTROL Tipo di set di dati]** | Il tipo di set di dati: [Evento](#event-dataset), [Profilo](#profile-dataset), [Ricerca](#lookup-dataset), [Riepilogo](#summary-dataset), [Ad hoc](#ad-hoc-dataset) o [Relazionale](#relational-dataset). |
   | **[!UICONTROL Numero di record]** | Totale dei record del mese precedente per il set di dati in Experience Platform. |
   | **[!UICONTROL Schema]** | Lo schema per il set di dati. Seleziona il nome per passare allo schema in Experience Platform. |
   | **[!UICONTROL Ultimo batch]** | Stato dell’ultimo batch acquisito in Experience Platform. Per ulteriori informazioni, consulta [Stati batch](https://experienceleague.adobe.com/it/docs/experience-platform/ingestion/batch/troubleshooting#batch-states). |
   | **[!UICONTROL ID set di dati]** | L’ID del set di dati. |
   | **[!UICONTROL Ultimo aggiornamento]** | La marca temporale dell’ultimo aggiornamento del set di dati. |

   * Per modificare le colonne visualizzate per l&#39;elenco dei set di dati, selezionare ![ColumnSetting](/help/assets/icons/ColumnSetting.svg) e selezionare le colonne da visualizzare nella finestra di dialogo [!UICONTROL Personalizza tabella].
   * Per cercare un set di dati specifico, utilizza il campo di ricerca ![Cerca](/help/assets/icons/Search.svg).
   * Per visualizzare o nascondere i set di dati selezionati, seleziona ![SelezionaBoxAll](/help/assets/icons/SelectBoxAll.svg) **[!UICONTROL Nascondi selezionati]** o **[!UICONTROL Mostra selezionati]**.
   * Per rimuovere un set di dati dall’elenco dei set di dati selezionati, utilizza ![Chiudi](/help/assets/icons2/Close.svg). Per rimuovere tutti i set di dati selezionati, utilizza **[!UICONTROL Cancella tutto]**.
   * Per visualizzare i dettagli di un set di dati, seleziona ![InfoOutline](/help/assets/icons/InfoOutline.svg).


1. Seleziona uno o più set di dati e seleziona **[!UICONTROL Avanti]**. Deve far parte della connessione almeno un set di dati di riepilogo o evento.

1. Configura le [impostazioni per ciascuno dei set di dati selezionati](#dataset-settings), uno alla volta, nel passaggio ➋ **[!UICONTROL Impostazioni set di dati]** della finestra di dialogo **[!UICONTROL Aggiungi set di dati]**.

   ![Aggiungere set di dati](assets/add-dataset.png)

   * Per rimuovere un set di dati dalla connessione, selezionare ![RimuoviCerchio](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Rimuovi]**.
   * Per fare un passo indietro, selezionare **[!UICONTROL Indietro]**.
   * Per annullare l&#39;aggiunta di set di dati a una connessione, selezionare **[!UICONTROL Annulla]**.

1. Prima di continuare, è necessario specificare tutte le impostazioni richieste per i set di dati selezionati. Se manca l’input richiesto, viene visualizzato un numero rosso che indica quanti set di dati di un tipo specifico mancano dell’input richiesto. Un ![AlertRed](/help/assets/icons/AlertRed.svg) e una spiegazione in rosso identificano i campi obbligatori che non hanno un input o un valore selezionato. Dopo aver configurato tutte le impostazioni richieste per tutti i set di dati, seleziona **[!UICONTROL Avanti]**.
1. In ❸ **[!UICONTROL Anteprima set di dati]** viene visualizzata un&#39;anteprima per ogni set di dati basata su un semplice set di dati da dati acquisiti di recente.

   ![Anteprima di un set di dati durante l&#39;aggiunta di set di dati come parte di una connessione](/help/connections/assets/add-dataset-preview.png)

   * Per visualizzare gli spazi dei nomi per ciascuna colonna della tabella, abilitare **[!UICONTROL Mostra spazio dei nomi colonna]**.
   * Per eseguire ricerche nei dati di esempio, utilizzare ![Cerca](/help/assets/icons/Search.svg).
   * Per configurare le colonne da visualizzare, selezionare ![ColumnSetting](/help/assets/icons/ColumnSetting.svg). <br/>Nella finestra di dialogo **[!UICONTROL Personalizza tabella]**:
     1. Select le colonne da mostrare nella tabella.
     1. Select **[!UICONTROL Applica]** per applicare la selezione o **[!UICONTROL Annulla]** per annullare la selezione.
   * Per visualizzare i dati per le colonne che contengono dati di matrice o oggetto, selezionare **[!UICONTROL Valori]**.

   Nel riquadro **[!UICONTROL Informazioni sul set di dati]** sono visualizzati i dettagli relativi al set di dati. Select il valore per **[!UICONTROL Schema]** o **[!UICONTROL Set di dati]** per aprire l&#39;interfaccia pertinente in Experience Platform in una nuova scheda del browser.

   * Per rimuovere un set di dati dalla connessione, selezionare ![RimuoviCerchio](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Rimuovi]**.
   * Per fare un passo indietro, selezionare **[!UICONTROL Indietro]**.
   * Per annullare l&#39;aggiunta di set di dati a una connessione, selezionare **[!UICONTROL Annulla]**.


1. Seleziona **[!UICONTROL Aggiungi set di dati]** per aggiungere i set di dati configurati alla connessione.



#### Per connessioni basate su account

Puoi aggiungere uno o più set di dati di Experience Platform quando crei o modifichi una connessione.


1. In **[!UICONTROL Connessione]** > interfaccia **[!UICONTROL _Nome della connessione_]**, seleziona ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL Aggiungi set di dati]**.

1. Durante il passaggio ➊ **[!UICONTROL Seleziona set di dati]**, viene visualizzato un elenco dei set di dati di Experience Platform.

   ![Selezionare un set di dati](assets/select-datasets.png)

   Per ogni set di dati, l’elenco mostra:

   | Colonna | Descrizione |
   |---|---|
   | **[!UICONTROL Set di dati]** | Nome del se di dati. Seleziona il nome per indirizzarti al set di dati in Experience Platform. Seleziona ![Informazioni](/help/assets/icons/InfoOutline.svg) per visualizzare un pop-up con ulteriori dettagli per il set di dati. Puoi selezionare **[!UICONTROL Modifica in Platform]** per modificare il set di dati direttamente in Experience Platform. |
   | **[!UICONTROL Tipo di set di dati]** | Il tipo di set di dati: [Evento](#event-dataset), [Profilo](#profile-dataset), [Ricerca](#lookup-dataset), [Riepilogo](#summary-dataset), [Ad hoc](#ad-hoc-dataset) o [Relazionale](#relational-dataset). |
   | **[!UICONTROL Numero di record]** | Totale dei record del mese precedente per il set di dati in Experience Platform. |
   | **[!UICONTROL Schema]** | Lo schema per il set di dati. Seleziona il nome per passare allo schema in Experience Platform. |
   | **[!UICONTROL Ultimo batch]** | Stato dell’ultimo batch acquisito in Experience Platform. Per ulteriori informazioni, consulta [Stati batch](https://experienceleague.adobe.com/it/docs/experience-platform/ingestion/batch/troubleshooting#batch-states). |
   | **[!UICONTROL ID set di dati]** | L’ID del set di dati. |
   | **[!UICONTROL Ultimo aggiornamento]** | La marca temporale dell’ultimo aggiornamento del set di dati. |

   * Per modificare le colonne visualizzate per l’elenco dei set di dati, seleziona ![Impostazioni colonna](/help/assets/icons/ColumnSetting.svg) e seleziona le colonne da visualizzare nella finestra di dialogo [!UICONTROL Personalizza tabella].
   * Per cercare un set di dati specifico, utilizza il campo di ricerca ![Cerca](/help/assets/icons/Search.svg).
   * Per attivare o disattivare le visualizzazione dei set di dati selezionati, utilizza ![Seleziona](/help/assets/icons/SelectBoxAll.svg) **[!UICONTROL Nascondi selezione]** o **[!UICONTROL Mostra selezione]**.
   * Per rimuovere un set di dati dall’elenco dei set di dati selezionati, utilizza ![Chiudi](/help/assets/icons/Close.svg). Per rimuovere tutti i set di dati selezionati, utilizza **[!UICONTROL Cancella tutto]**.
   * Per visualizzare i dettagli di un set di dati, seleziona ![InfoOutline](/help/assets/icons/InfoOutline.svg).


1. Seleziona uno o più set di dati e seleziona **[!UICONTROL Avanti]**. Deve far parte della connessione almeno un set di dati di riepilogo o evento.

1. Configura le [impostazioni per ciascuno dei set di dati selezionati](#dataset-settings), uno alla volta, nel passaggio ➋ **[!UICONTROL Impostazioni set di dati]** della finestra di dialogo **[!UICONTROL Aggiungi set di dati]**.

   ![Aggiungere set di dati](assets/add-dataset-b2b.png)

1. Seleziona **[!UICONTROL Aggiungi set di dati]** per aggiungere i set di dati configurati alla connessione. Ricevi una notifica se mancano delle impostazioni obbligatorie nei set di dati che desideri aggiungere.

   In alternativa, puoi selezionare **[!UICONTROL Annulla]** per annullare l&#39;aggiunta di set di dati alla connessione. Oppure seleziona **[!UICONTROL Indietro]** per tornare al passaggio ➊ **[!UICONTROL Seleziona set di dati]**.


### Modificare un set di dati

Per modificare un set di dati già configurato per una connessione, in **[!UICONTROL Connessioni]** > interfaccia **[!UICONTROL _Nome della connessione_]**:


#### Per connessioni basate su persone

1. Select ![Modifica](/help/assets/icons/Edit.svg) **[!UICONTROL Modifica connessione]**.
1. Select ![Altro](/help/assets/icons/More.svg) per il set di dati elencato nella tabella del set di dati da modificare.
1. Seleziona ![Modifica](/help/assets/icons/Edit.svg) **[!UICONTROL Modifica set di dati]**.

1. In ❶ **[!UICONTROL Impostazioni set di dati]**, configurare le [impostazioni set di dati](#dataset-settings) nella finestra di dialogo **[!UICONTROL Modifica set di dati: _Nome set di dati_]**.

   ![Modifica set di dati](assets/edit-dataset-b2c.png)

   Se apporti modifiche, assicurati di specificare tutte le impostazioni richieste per il set di dati prima di continuare. Se manca l’input richiesto, non puoi continuare. Un ![AlertRed](/help/assets/icons/AlertRed.svg) e una spiegazione in rosso identificano i campi obbligatori che non hanno un input o un valore selezionato.

   >[!NOTE]
   >
   >Non puoi modificare il **[!UICONTROL Tipo di set di dati]**, **[!UICONTROL ID persona]**, **[!UICONTROL Spazio dei nomi identità]** e **[!UICONTROL Marca temporale]** per un set di dati [ad hoc](#ad-hoc-dataset) o [relazionale](#relational-dataset) che fa parte di una connessione salvata. Per modificare una di queste impostazioni:
   >
   >1. Elimina il set di dati ad hoc o relazionale esistente dalla connessione.
   >1. Aggiungi alla connessione lo stesso set di dati con impostazioni aggiornate.
   >

   Per rimuovere il set di dati dalla connessione, selezionare ![RimuoviCerchio](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Rimuovi]**.

   Dopo aver configurato tutte le impostazioni richieste per il set di dati, seleziona **[!UICONTROL Avanti]**.

1. In ❷ **[!UICONTROL Anteprima set di dati]** viene visualizzata un&#39;anteprima per ogni set di dati basata su un semplice set di dati da dati acquisiti di recente.

   ![Anteprima di un set di dati durante l&#39;aggiunta di set di dati come parte di una connessione](/help/connections/assets/add-dataset-preview.png)

   * Per visualizzare gli spazi dei nomi per ciascuna colonna della tabella, abilitare **[!UICONTROL Mostra spazio dei nomi colonna]**.
   * Per eseguire ricerche nei dati di esempio, utilizzare ![Cerca](/help/assets/icons/Search.svg).
   * Per configurare le colonne da visualizzare, selezionare ![ColumnSetting](/help/assets/icons/ColumnSetting.svg). <br/>Nella finestra di dialogo **[!UICONTROL Personalizza tabella]**:
     1. Select le colonne da mostrare nella tabella.
     1. Select **[!UICONTROL Applica]** per applicare la selezione o **[!UICONTROL Annulla]** per annullare la selezione.
   * Per visualizzare i dati per le colonne che contengono dati di matrice o oggetto, selezionare **[!UICONTROL Valori]**.

   Nel riquadro **[!UICONTROL Informazioni sul set di dati]** sono visualizzati i dettagli relativi al set di dati. Select il valore **[!UICONTROL Schema]** o **[!UICONTROL Set di dati]** per aprire l&#39;interfaccia in Experience Platform in una nuova scheda.

   * Per rimuovere un set di dati dalla connessione, selezionare ![RimuoviCerchio](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Rimuovi]**.
   * Per fare un passo indietro, selezionare **[!UICONTROL Indietro]**.
   * Per annullare l&#39;aggiunta di set di dati a una connessione, selezionare **[!UICONTROL Annulla]**.

1. Seleziona **[!UICONTROL Applica]** per applicare le impostazioni del set di dati. Seleziona **[!UICONTROL Annulla]** per annullare.


#### Per connessioni basate su account

1. Select ![Modifica](/help/assets/icons/Edit.svg) **[!UICONTROL Modifica connessione]**.
1. Select ![Altro](/help/assets/icons/More.svg) per il set di dati elencato nella tabella del set di dati da modificare.
1. Seleziona ![Modifica](/help/assets/icons/Edit.svg) **[!UICONTROL Modifica set di dati]**.

1. Configura le [impostazioni del set di dati](#dataset-settings) nella finestra di dialogo **[!UICONTROL Modifica set di dati: _Nome del set di dati_]**.

   ![Modifica set di dati](assets/edit-dataset-b2b.png)

   >[!NOTE]
   >
   >Non puoi modificare il **[!UICONTROL Tipo di set di dati]**, **[!UICONTROL ID persona]**, **[!UICONTROL Spazio dei nomi identità]** e **[!UICONTROL Marca temporale]** per un set di dati [ad hoc](#ad-hoc-dataset) o [relazionale](#relational-dataset) che fa parte di una connessione salvata. Per modificare una di queste impostazioni:
   >
   >1. Elimina il set di dati ad hoc o relazionale esistente dalla connessione.
   >1. Aggiungi alla connessione lo stesso set di dati con impostazioni aggiornate.
   >

1. Seleziona **[!UICONTROL Applica]** per applicare le impostazioni del set di dati. Seleziona **[!UICONTROL Annulla]** per annullare.

### Impostazioni del set di dati

Quando aggiungi set di dati o ne modifichi uno esistente, configura le impostazioni per ogni set di dati. Le impostazioni disponibili dipendono dal [tipo di set di dati](#dataset-types) e dal tipo di connessione (basata su persona o su account [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}).

Tutti i set di dati e i tipi di set di dati hanno [dettagli e impostazioni generali](#general-dataset-settings-and-details), ad esempio se importare nuovi dati e richiedere retrocompilazioni.



#### Set di dati evento {#event-dataset-settings}


Le impostazioni specifiche per un set di dati evento dipendono dal tipo di connessione.

##### Connessione basata su persona

![Impostazioni set di dati evento B2C](assets/event-dataset-settings-b2c.png)

Per un set di dati evento in una connessione basata su persona, puoi specificare:

| Impostazione | Descrizione |
| --- | --- |
| **[!UICONTROL ID persona]** | Seleziona un ID persona dall’elenco a discesa delle identità disponibili. Queste identità sono state definite nello schema del set di dati in Experience Platform. Consulta [Utilizzare Identity Map come ID persona](#use-identity-map-as-a-person-id) per informazioni su come utilizzare Identity Map come ID persona.<p>Se non è presente alcun ID persona tra cui scegliere, significa che nello schema non sono definiti ID persona. Consulta [Definire i campi di identità nell’interfaccia utente](https://experienceleague.adobe.com/it/docs/experience-platform/xdm/ui/fields/identity) per ulteriori informazioni. <p>Il valore per l’ID persona selezionato è considerato soggetto a distinzione maiuscole/minuscole. Ad esempio: `abc123` e `ABC123` sono due valori diversi.<p>Se un record non contiene un valore per l’identità selezionata come ID persona per il set di dati evento, il record viene ignorato. |
| **[!UICONTROL Abilita unione identità]** | Select per [abilitare l&#39;unione delle identità](/help/stitching/overview.md) per questo set di dati evento. |
| **[!UICONTROL Marca temporale]** | Questa impostazione viene impostata automaticamente sul campo marca temporale predefinito dagli schemi basati su eventi in Experience Platform. |
| **[!UICONTROL Abilita filtro righe]** | Select per [abilitare il filtro righe](#enable-row-filtering). |
| **[!UICONTROL Tipo di origine dati]** | Seleziona un tipo di origine dati. I tipi di origini dati includono: <ul><li>[!UICONTROL Dati web]</li><li>[!UICONTROL Dati da app mobili]</li><li>[!UICONTROL Dati POS]</li><li>[!UICONTROL Dati CRM]</li><li>[!UICONTROL Dati sondaggio]</li><li>[!UICONTROL Dati del call center]</li><li>[!UICONTROL Dati prodotto]</li><li> [!UICONTROL Dati degli account]</li><li> [!UICONTROL Dati transazione]</li><li>[!UICONTROL Dati di feedback cliente]</li><li> [!UICONTROL Altre]</li></ul>Questo campo viene utilizzato per esaminare i tipi di origini dati in uso. |
| **[!UICONTROL Descrizione dell’origine dati]** | Descrizione dell’origine dati dopo aver selezionato Altre come tipo di origine dati. |


##### Connessione basata su account

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

Per un set di dati evento in una connessione basata su account, puoi specificare:

![Impostazioni set di dati evento B2C](assets/event-dataset-settings-b2b.png)

| Impostazione | Descrizione |
| --- | --- |
| **[!UICONTROL ID account globale]** | Applicabile quando hai aggiunto l’account globale come contenitore alla connessione.<br/>Select un ID account globale (l&#39;identificatore univoco di un account) dai campi di identità non di identità o non di persona disponibili definiti nello schema del set di dati in Experience Platform. I valori contenuti vengono utilizzati come identificatori di account univoci a livello di riga, ogni volta che le informazioni sull’ID account correlate non sono disponibili nel set di dati Da persona ad account.  <p>Se un record non contiene un valore per l’identità selezionata come ID account per il set di dati evento, il record viene ignorato. |
| **[!UICONTROL ID account]** | Seleziona un ID account (identificatore univoco per un account) dalle identità disponibili definite nello schema del set di dati in Experience Platform. Applicabile quando non hai aggiunto l’account globale come contenitore alla connessione. |
| **[!UICONTROL ID opportunità]** | Seleziona un ID opportunità (identificatore univoco per un’opportunità) dalle identità disponibili definite nello schema del set di dati in Experience Platform. |
| **[!UICONTROL ID gruppo acquisti]** | Seleziona un ID gruppo acquisti (identificatore univoco per un gruppo acquisti) dalle identità disponibili definite nello schema del set di dati in Experience Platform. |
| **[!UICONTROL ID persona]** | Seleziona un ID persona dall’elenco a discesa delle identità disponibili. Queste identità sono state definite nello schema del set di dati in Experience Platform. Consulta [Utilizzare Identity Map come ID persona](#id-map) per informazioni su come utilizzare Identity Map come ID persona.<p>Se non è presente alcun ID persona tra cui scegliere, significa che uno o più ID persona non sono stati definiti nello schema. Consulta [Definire i campi di identità nell’interfaccia utente](https://experienceleague.adobe.com/it/docs/experience-platform/xdm/ui/fields/identity) per ulteriori informazioni. <p>Il valore per l’ID persona selezionato è considerato soggetto a distinzione maiuscole/minuscole. Ad esempio: `abc123` e `ABC123` sono due valori diversi. |
| **[!UICONTROL Marca temporale]** | Questa impostazione viene impostata automaticamente sul campo marca temporale predefinito dagli schemi basati su eventi in Experience Platform. |
| **[!UICONTROL Tipo di origine dati]** | Seleziona un tipo di origine dati. I tipi di origini dati includono: <ul><li>[!UICONTROL Dati web]</li><li>[!UICONTROL Dati da app mobili]</li><li>[!UICONTROL Dati POS]</li><li>[!UICONTROL Dati CRM]</li><li>[!UICONTROL Dati sondaggio]</li><li>[!UICONTROL Dati del call center]</li><li>[!UICONTROL Dati prodotto]</li><li> [!UICONTROL Dati degli account]</li><li> [!UICONTROL Dati transazione]</li><li>[!UICONTROL Dati di feedback cliente]</li><li> [!UICONTROL Altre]</li></ul>Questo campo viene utilizzato per esaminare i tipi di origini dati in uso. |
| **[!UICONTROL Descrizione dell’origine dati]** | Descrizione dell’origine dati dopo aver selezionato Altre come tipo di origine dati. |
| **[!UICONTROL Abilita filtro righe]** | Select per [abilitare il filtro righe](#enable-row-filtering). |


##### Abilita filtro di riga

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter"
>title="Abilita filtro di riga"
>abstract="I filtri di riga determinano quali eventi vengono acquisiti in Customer Journey Analytics. Vengono acquisiti solo gli eventi corrispondenti; tutti gli altri sono esclusi in modo permanente e non sono disponibili per il reporting, la segmentazione o l’analisi.<ul><li>Puoi creare fino a 10 filtri.</li><li> Le modifiche alle condizioni si applicano solo ai nuovi dati e non influiscono retroattivamente sui dati precedentemente acquisiti o attivano una retrocompilazione cronologica.</li></ul>"

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_field"
>title="Campo"
>abstract="Select un campo del set di dati da utilizzare per la condizione. Puoi utilizzare qualsiasi campo di qualsiasi tipo."

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_operator"
>title="Condizione"
>abstract="Seleziona un operatore. L’operatore viene utilizzato per convalidare il campo selezionato rispetto ai valori."

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_values"
>title="Valori"
>abstract="Inserisci uno o più valori. Viene utilizzato il valore esatto della stringa. Utilizza una virgola per separare i valori. Ciascun valore separato da virgola viene considerato distinto ed è incluso nella condizione."

Il filtro righe limita la quantità di dati acquisiti da un set di dati evento, il che limita i dati disponibili nel contenitore di eventi di Customer Journey Analytics per il reporting e l’analisi. Considera il filtro delle righe quando non desideri che dati specifici provenienti da un set di dati evento siano disponibili in Customer Journey Analytics.

{{release-limited-testing-section}}

Per determinare quali eventi vengono acquisiti in Customer Journey Analytics, abilita il filtro delle righe. Vengono acquisiti solo gli eventi che corrispondono alle tue condizioni. Tutti gli altri eventi sono esclusi definitivamente e non sono disponibili per il reporting, la segmentazione o l’analisi in Customer Journey Analytics.

* Puoi creare fino a 10 condizioni.
* Le modifiche alle condizioni nel filtro delle righe si applicano solo ai nuovi dati acquisiti dopo la modifica e non influiscono sui dati precedenti né attivano una retrocompilazione cronologica.

>[!CAUTION]
>
>Utilizza con attenzione il filtro delle righe. Le righe escluse durante l’acquisizione non possono essere recuperate rimuovendo il filtro. Il recupero dei dati storici esclusi richiede una retrocompilazione completa.
>

Per abilitare il filtro righe, selezionare **[!UICONTROL Abilita filtro righe]**. È quindi possibile aggiungere, modificare, combinare ed eliminare le condizioni.

![Abilita filtro righe](./assets/enable-row-filtering.png)

* Per aggiungere una condizione:

  1. Seleziona ![AddCircle](/help/assets/icons/AddCircle.svg) **[!UICONTROL Aggiungi condizione]**.
  1. Fornisci i dettagli della condizione.
     1. Per selezionare un campo dai dati dell&#39;evento, utilizzare il menu a discesa **[!UICONTROL Campo]**. Tutti i campi definiti nello schema associato al set di dati dell’evento sono disponibili per la selezione.
     1. Per selezionare un operatore, utilizzare il menu a discesa **[!UICONTROL Operatore]**. Puoi scegliere tra:
        * **[!UICONTROL È uguale a]**. Includi righe in cui il campo selezionato è uguale al valore specificato.
        * **[!UICONTROL È uguale a qualsiasi di]**. Includi righe in cui il campo selezionato è uguale a uno qualsiasi dei valori specificati.
        * **[!UICONTROL Non è uguale a]**. Includi righe in cui il campo selezionato non è uguale al valore specificato.
        * **[!UICONTROL Non è uguale a nessuno di]**. Includi righe in cui il campo selezionato non è uguale a nessuno dei valori specificati.
     1. Inserisci uno o più valori. Vengono utilizzati i valori stringa esatti. Utilizzare una virgola (`,`) per separare i valori. Ciascun valore separato da virgola viene considerato distinto ed è incluso nella condizione. Un ![segno di spunta](/help/assets/icons/Checkmark.svg) verde indica un input valido.

* Per eliminare una condizione:

  * Select ![CrossSize300](/help/assets/icons/CrossSize300.svg) nella condizione.

* Per combinare le condizioni:

  * Ogni condizione aggiuntiva è unita alla condizione precedente con un operatore: **[!UICONTROL AND]** o **[!UICONTROL OR]**. Select l’operatore per attivare o disattivare i valori.

Dopo aver salvato la connessione, il filtro righe abilitato per qualsiasi set di dati evento viene applicato alle nuove righe acquisite da quel momento in poi. Le righe attualmente acquisite già in Customer Journey Analytics non vengono aggiornate.

I dati storici acquisiti esistenti non vengono rielaborati automaticamente. Se è necessario applicare le condizioni di filtro delle righe ai dati storici, è necessaria una retrocompilazione del set di dati. Per il momento, i backfill storici richiedono l’assistenza del team Engineering e i clienti non possono avviare direttamente i backfill storici.

#### Set di dati di profilo

Le impostazioni specifiche di un set di dati profilo dipendono dal tipo di connessione.


##### Connessione basata su persona

![Impostazioni set di dati profilo B2C](assets/profile-dataset-settings-b2c.png)

Per un set di dati profilo in una connessione basata su persona, puoi specificare:

| Impostazione | Descrizione |
| --- | --- |
| **[!UICONTROL ID persona]** | Seleziona un ID persona dall’elenco a discesa delle identità disponibili. Queste identità sono state definite nello schema del set di dati in Experience Platform. Consulta [Utilizzare Identity Map come ID persona](#id-map) per informazioni su come utilizzare Identity Map come ID persona.<p>Se non è presente alcun ID persona tra cui scegliere, nello schema non viene definito alcun ID persona. Consulta [Definire i campi di identità nell’interfaccia utente](https://experienceleague.adobe.com/it/docs/experience-platform/xdm/ui/fields/identity) per ulteriori informazioni. <p>Il valore per l’ID persona selezionato è considerato soggetto a distinzione maiuscole/minuscole. Ad esempio: `abc123` e `ABC123` sono due valori diversi. <p>Se un record non contiene un valore per l’identità selezionata come ID persona per il set di dati profilo, il record viene ignorato. |
| **[!UICONTROL Tipo di origine dati]** | Seleziona un tipo di origine dati. I tipi di origini dati includono: <ul><li>[!UICONTROL Dati web]</li><li>[!UICONTROL Dati da app mobili]</li><li>[!UICONTROL Dati POS]</li><li>[!UICONTROL Dati CRM]</li><li>[!UICONTROL Dati sondaggio]</li><li>[!UICONTROL Dati del call center]</li><li>[!UICONTROL Dati prodotto]</li><li> [!UICONTROL Dati degli account]</li><li> [!UICONTROL Dati transazione]</li><li>[!UICONTROL Dati di feedback cliente]</li><li> [!UICONTROL Altre]</li></ul>Questo campo viene utilizzato per esaminare i tipi di origini dati in uso. |
| **[!UICONTROL Descrizione dell’origine dati]** | Descrizione dell’origine dati dopo aver selezionato Altre come tipo di origine dati. |

#### Connessione basata su account

![Impostazioni set di dati profilo B2B](assets/profile-dataset-settings-b2b.png)

Per un set di dati profilo in una connessione basata su account, puoi specificare:

| Impostazione | Descrizione |
| --- | --- |
| **[!UICONTROL ID persona]** | Seleziona un ID persona dall’elenco a discesa delle identità disponibili. Queste identità sono state definite nello schema del set di dati in Experience Platform. Consulta [Utilizzare Identity Map come ID persona](#id-map) per informazioni su come utilizzare Identity Map come ID persona.<p>Se non è presente alcun ID persona tra cui scegliere, nello schema non viene definito alcun ID persona. Consulta [Definire i campi di identità nell’interfaccia utente](https://experienceleague.adobe.com/it/docs/experience-platform/xdm/ui/fields/identity) per ulteriori informazioni. <p>Il valore per l’ID persona selezionato è considerato soggetto a distinzione maiuscole/minuscole. Ad esempio: `abc123` e `ABC123` sono due valori diversi. <p>Se un record non contiene un valore per l’identità selezionata come ID persona per il set di dati profilo, il record viene ignorato. |
| **[!UICONTROL Campo account globale]** | Seleziona un campo account globale per supportare la generazione di rapporti basati su account per il set di dati dal menu a discesa delle identità disponibili. Applicabile quando hai aggiunto l’account globale come contenitore alla connessione. |
| **[!UICONTROL Campo account]** | Seleziona un campo account per supportare la generazione di rapporti basati su account per il set di dati dal menu a discesa delle identità disponibili. Applicabile quando non hai aggiunto l’account globale come contenitore alla connessione. |
| **[!UICONTROL Tipo di origine dati]** | Seleziona un tipo di origine dati. I tipi di origini dati includono: <ul><li>[!UICONTROL Dati web]</li><li>[!UICONTROL Dati da app mobili]</li><li>[!UICONTROL Dati POS]</li><li>[!UICONTROL Dati CRM]</li><li>[!UICONTROL Dati sondaggio]</li><li>[!UICONTROL Dati del call center]</li><li>[!UICONTROL Dati prodotto]</li><li> [!UICONTROL Dati degli account]</li><li> [!UICONTROL Dati transazione]</li><li>[!UICONTROL Dati di feedback cliente]</li><li> [!UICONTROL Altre]</li></ul>Questo campo viene utilizzato per esaminare i tipi di origini dati in uso. |
| **[!UICONTROL Descrizione dell’origine dati]** | Descrizione dell’origine dati dopo aver selezionato Altre come tipo di origine dati. |

#### Set di dati di ricerca

Le impostazioni specifiche per un set di dati ricerca dipendono dal tipo di connessione.

##### Connessione basata su persona

![Impostazioni del set di dati ricerca in una connessione basata su persona](assets/lookup-dataset-settings-b2c.png)

Per un set di dati di ricerca in una connessione basata su persona, puoi specificare:

| Impostazioni | Descrizione |
|---|---|
| **[!UICONTROL Chiave]** | Chiave da utilizzare per un set di dati di ricerca. <p>Se un record non contiene un valore per la chiave selezionata per il set di dati di ricerca, il record viene ignorato. |
| **[!UICONTROL Chiave corrispondente]** | Chiave corrispondente da unire a uno dei set di dati evento. Se questo elenco è vuoto, probabilmente non hai aggiunto o configurato un set di dati evento. |
| **[!UICONTROL Tipo di origine dati]** | Seleziona un tipo di origine dati. I tipi di origini dati includono: <ul><li>[!UICONTROL Dati web]</li><li>[!UICONTROL Dati da app mobili]</li><li>[!UICONTROL Dati POS]</li><li>[!UICONTROL Dati CRM]</li><li>[!UICONTROL Dati sondaggio]</li><li>[!UICONTROL Dati del call center]</li><li>[!UICONTROL Dati prodotto]</li><li> [!UICONTROL Dati degli account]</li><li> [!UICONTROL Dati transazione]</li><li>[!UICONTROL Dati di feedback cliente]</li><li> [!UICONTROL Altre]</li></ul>Questo campo viene utilizzato per esaminare i tipi di origini dati in uso. |
| **[!UICONTROL Descrizione dell’origine dati]** | Descrizione dell’origine dati dopo aver selezionato Altre come tipo di origine dati. |
| **[!UICONTROL Trasforma set di dati]** | Per set di dati di ricerca B2B specifici puoi abilitare la trasformazione di un set di dati per scenari di reporting B2B appropriati basati su persone. Per ulteriori informazioni, consulta [Trasformare i set di dati per le ricerche B2B](transform-datasets-b2b-lookups.md). |



##### Connessione basata su account

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

![Impostazioni set di dati di ricerca basate su account](assets/lookup-dataset-settings-b2b.png)

Per un set di dati di ricerca in una connessione basata su account, puoi specificare:

| Impostazioni | Descrizione |
|---|---|
| **[!UICONTROL Chiave]** | Chiave da utilizzare per un set di dati di ricerca. <p>Se un record non contiene un valore per la chiave selezionata per il set di dati di ricerca, il record viene ignorato. |
| **[!UICONTROL Tipo di chiave corrispondente]** | Seleziona la modalità di unione dei set di dati: in base a **[!UICONTROL Corrispondenza per campo]** o **[!UICONTROL Corrispondenza per contenitore]**. Per ulteriori informazioni, consulta [Corrispondenza per contenitore o per campo](/help/getting-started/cja-b2b-concepts-features.md#match-by-container-or-field). |
| **[!UICONTROL Chiave corrispondente]** | Chiave corrispondente da unire a uno dei set di dati evento. Se questo elenco è vuoto, probabilmente non hai aggiunto o configurato un set di dati evento. <br/><br/>In base al tipo di **[!UICONTROL chiave corrispondente]** selezionato, utilizza il valore appropriato:<ul><li>**[!UICONTROL Corrispondenza per campo]**: ![Corrispondenza per campo](assets/match-by-field.png)<br/>Seleziona un campo dal menu a discesa **[!UICONTROL Chiave corrispondente]** per eseguire un&#39;unione con uno dei set di dati evento. Se questo elenco è vuoto, probabilmente non hai aggiunto o configurato un set di dati evento.</li><li>**[!UICONTROL Corrispondenza per contenitore]**: ![Corrispondenza per contenitore](assets/match-by-container.png)<br/>Seleziona un contenitore dal menu a discesa **[!UICONTROL Chiave corrispondente]** per eseguire un&#39;unione con uno dei set di dati evento. I contenitori inclusi nella configurazione della connessione determinano quelli disponibili per la selezione.</li></ul> |
| **[!UICONTROL Campo account globale]** | ID account globale da utilizzare per la generazione di rapporti basati su account. |



#### Set di dati di riepilogo

Le impostazioni specifiche per un set di dati di riepilogo sono:

| Impostazione | Descrizione |
|---|---|
| **[!UICONTROL Marca temporale]** | Questa impostazione viene impostata automaticamente sul campo marca temporale predefinito dagli schemi basati su eventi in Experience Platform. |
| **[!UICONTROL Fuso orario]** | Seleziona il fuso orario appropriato per i dati di riepilogo delle serie temporali. |
| **[!UICONTROL Granularità]** | Rappresenta l’arco temporale utilizzato per aggregare i dati di riepilogo, attualmente in base all’ora o al giorno. Derivato dai dati presenti nel set di dati. |


#### Set di dati ad hoc

>[!NOTE]
>
>Anche se possibile da configurare e selezionare, per motivi di prestazioni evita di utilizzare un set di dati ad hoc per i dati della serie temporale (evento, riepilogo). I set di dati relazionali o generici basati su XDM sono molto più adatti per i dati di serie temporali rispetto ai set di dati ad hoc.

Le impostazioni specifiche per un set di dati ad hoc sono:

| Impostazione | Tipo di set di dati selezionato | Descrizione |
|---|---|---|
| **[!UICONTROL Tipo di set di dati]** | N/D | Il tipo di dati presenti nel set di dati ad hoc. I valori possibili sono: **[!UICONTROL Event]**, **[!UICONTROL Profile]** (non disponibile per [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}), **[!UICONTROL Lookup]** e **[!UICONTROL Summary]**. Se desideri utilizzare dati di profilo ad hoc per una connessione basata su account, seleziona **[!UICONTROL Ricerca]** come **[!UICONTROL Tipo set di dati]** e utilizza **[!UICONTROL Chiave]** e **[!UICONTROL Chiave corrispondente]** per inserire i dati dell&#39;account. |
| **[!UICONTROL ID persona]** | Evento, Profilo | Seleziona un campo dallo schema ad hoc o relazionale che rappresenta l’ID persona. Questo campo può corrispondere a qualsiasi valore presente nel set di dati. Effettua la selezione da **[!UICONTROL Campi dello spazio dei nomi identità]** o da **[!UICONTROL Campi non identitari]**. <br/>Puoi selezionare un identificatore da **[!UICONTROL Spazio dei nomi identità]** solo se uno o più campi nello schema ad hoc sono etichettati come identità e dispongono di uno spazio dei nomi identità. |
| **[!UICONTROL Spazio dei nomi identità]** | Evento | Seleziona uno spazio dei nomi identità se hai selezionato un ID persona dai campi **[!UICONTROL non identitari]**. |
| **[!UICONTROL Marca temporale]** | Evento, Riepilogo | Seleziona un campo dallo schema ad hoc che rappresenta il campo Marca temporale. Questo campo può essere qualsiasi campo disponibile di tipo `DateTime`. |
| **[!UICONTROL Chiave]** | Ricerca | Chiave da utilizzare per un set di dati di ricerca.<br/>Se un record non contiene un valore per la chiave selezionata per il set di dati di ricerca, il record viene ignorato. |
| **[!UICONTROL Chiave corrispondente]** | Ricerca | Chiave corrispondente da unire a uno dei set di dati evento o ricerca. Se questo elenco è vuoto, probabilmente non hai aggiunto o configurato un set di dati evento o ricerca. |


#### Set di dati relazionale

>[!NOTE]
>
>I set di dati relazionali vengono utilizzati principalmente per supportare le prossime funzionalità di Experience Platform Data Mirror for Customer Journey Analytics.
>

{{relational-dataset-important}}

Le impostazioni specifiche per un set di dati relazionale sono:

| Impostazione | Tipo di set di dati selezionato | Descrizione |
|---|---|---|
| **[!UICONTROL Tipo di set di dati]** | N/D | Il tipo di dati presenti nel set di dati relazionale.<br/>Se il set di dati contiene dati di serie temporali, i valori possibili sono: **[!UICONTROL Evento]** e **[!UICONTROL Riepilogo]**. <br/>Se il set di dati contiene dati record, i valori possibili sono: **[!UICONTROL Profilo]** (non disponibile per [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}) e **[!UICONTROL Ricerca]**. Se desideri utilizzare i dati del profilo relazionale per una connessione basata su account, seleziona **[!UICONTROL Ricerca]** come **[!UICONTROL Tipo set di dati]** e utilizza **[!UICONTROL Chiave]** e **[!UICONTROL Chiave corrispondente]** per inserire i dati dell&#39;account. |
| **[!UICONTROL ID persona]** | Evento, Profilo | Seleziona un campo dallo schema relazionale che rappresenta l’ID persona. La selezione è limitata all’elenco dei campi presenti nello schema relazionale contrassegnati come Identità e che hanno uno spazio dei nomi identità. |
| **[!UICONTROL Marca temporale]** | Evento, Riepilogo | Campo definito come descrittore della marca temporale nello schema. Questo campo viene compilato automaticamente. |
| **[!UICONTROL Chiave]** | Ricerca | Chiave da utilizzare per un set di dati di ricerca.<br/>Se un record non contiene un valore per la chiave selezionata per il set di dati di ricerca, il record viene ignorato. |
| **[!UICONTROL Chiave corrispondente]** | Ricerca | Chiave corrispondente da unire a uno dei set di dati evento. Se questo elenco è vuoto, probabilmente non hai aggiunto o configurato un set di dati evento o ricerca. |


#### Impostazioni e dettagli del set di dati generali

Ogni set di dati (tipo di) presenta le seguenti impostazioni comuni:

{{common-dataset-settings}}


### Riacquisizione dati

A volte è necessario riacquisire i dati da uno o più set di dati in una connessione. Per un set di dati ad hoc o relazionale devi [eliminare e quindi aggiungere nuovamente il set di dati](#edit-a-dataset). Per altri set di dati, puoi aggiornare le impostazioni. A tale scopo, effettua le seguenti operazioni:

1. Per il set di dati per il quale vuoi riacquisire i dati:

   1. Apporta una delle modifiche seguenti:

      * Identificatore (ID persona, ID account o altro ID) di un set di dati evento già acquisito.
      * Chiave, chiave corrispondente o tipo di chiave corrispondente (campo o contenitore) per un profilo o un set di dati di ricerca già acquisito.

      In alternativa, puoi attivare/disattivare **[!UICONTROL Retrocompila tutti i dati esistenti]** nel set di dati.

   1. **[!UICONTROL Applica]** le modifiche per il set di dati.



1. **[!UICONTROL Salva]** la connessione. I dati vengono riacquisiti per i set di dati specifici.


### Eliminare un set di dati

Quando procedi all&#39;eliminazione di un set di dati, riceverai un avviso che ne descrive le implicazioni. L’eliminazione di un set di dati può influenzare tutte le connessioni, le visualizzazioni dati e i progetti associati. Inoltre, se rimuovi un singolo set di dati evento o riepilogo da una connessione, ti verrà richiesto di aggiungerne uno nuovo. Puoi salvare solo una connessione che contiene almeno un evento o un set di dati di riepilogo.


### Retrocompilazioni precedenti

Quando selezioni ![Cronologia](/help/assets/icons/History.svg) **[!UICONTROL Retrocompilazioni precedenti]** nell&#39;interfaccia, in una finestra di dialogo **[!UICONTROL Retrocompilazioni precedenti: _Nome del set di dati_]**&#x200B;vengono visualizzate le retrocompilazioni più recenti del set di dati.


## Anteprima della connessione {#preview}

Per un’anteprima della connessione creata, seleziona ![PageSearch](/help/assets/icons/PageSearch.svg) **[!UICONTROL Anteprima della connessione]** nella finestra di dialogo delle impostazioni della connessione.

![Anteprima della connessione](assets/create-conn4.png)

Questa anteprima contiene alcune colonne contenenti la configurazione della connessione. I tipi di colonna visualizzati dipendono dai singoli set di dati.


## Mappa della connessione

Per visualizzare una mappa delle relazioni tra i set di dati inclusi nella connessione, seleziona ![GraphPathing](/help/assets/icons/GraphPathing.svg) **[!UICONTROL Mappa della connessione]** nella finestra di dialogo delle impostazioni della connessione.

![Mappa connessione](assets/connectionmap.png)

Questa mappa ti aiuta a capire come hai definito la connessione. E come hai impostato la relazione tra i set di dati evento, profilo, ricerca e riepilogo, utilizzando contenitori e identificatori.


## Utilizzo di campi numerici come chiavi e valori di ricerca {#numeric}

Questa funzionalità è utile se desideri aggiungere un campo numerico come un costo o un margine a un campo chiave basato su stringhe. Consente ai valori numerici di far parte delle ricerche, sia come chiavi che come valori. Nello schema di ricerca, è possibile che i valori numerici siano associati ai nomi dei prodotti, ai costi delle vendite, ai costi di marketing o ai margini. Ecco un esempio di schema di ricerca in Adobe Experience Platform:

![Schema di ricerca](assets/schema.png)

L’inserimento di questi valori come metriche o dimensioni nel reporting di Customer Journey Analytics è ora supportato. Quando configuri la connessione e richiami i set di dati di ricerca, puoi modificare i set di dati e selezionare [!UICONTROL Chiave] e [!UICONTROL Chiave corrispondente]:

![Modifica-set di dati](assets/lookup-dataset.png)

Quando configuri una visualizzazione dati basata su questa connessione, i valori numerici vengono aggiunti come componenti alla visualizzazione dati. Qualsiasi progetto basato su questa visualizzazione dati può quindi generare rapporti su questi valori numerici.

## Utilizzare Identity Map come ID persona {#id-map}

Customer Journey Analytics supporta la possibilità di utilizzare Identity Map per il proprio ID persona. Identity Map è una struttura di dati a mappa che ti consente di caricare coppie di valore chiave. Le chiavi sono spazi dei nomi delle identità e il valore è una struttura che contiene il valore dell’identità. Identity Map esiste su ogni riga/evento caricato e viene compilato di conseguenza per ogni riga.

Identity Map è disponibile per qualsiasi set di dati che utilizza uno schema basato sulla classe [ExperienceEvent XDM](https://experienceleague.adobe.com/it/docs/experience-platform/xdm/home). Quando selezioni un set di dati da includere in una connessione Customer Journey Analytics, puoi scegliere se avere un campo come ID principale o Identity Map:

![](assets/idmap1.png)

Se selezioni Identity Map, ottieni due opzioni di configurazione aggiuntive:

| Opzione | Descrizione |
|---|---|
| **[!UICONTROL Usa spazio dei nomi identità primaria]** | Questa opzione indica a Customer Journey Analytics come trovare l’identità nella Identity Map contrassegnata con un attributo `primary=true` e utilizzarla come ID persona per quella riga. L’identità è la chiave primaria utilizzata in Experience Platform per il partizionamento. E questa identità è anche il candidato principale per l’utilizzo come ID persona di Customer Journey Analytics (a seconda di come il set di dati è configurato in una connessione Customer Journey Analytics). |
| **[!UICONTROL Spazio dei nomi]** | Questa opzione è disponibile solo se non utilizzi lo spazio dei nomi dell’ID primario. Gli spazi dei nomi delle identità sono un componente del [servizio Identity di Experience Platform](https://experienceleague.adobe.com/it/docs/experience-platform/identity/features/namespaces). Gli spazi dei nomi fungono da indicatori del contesto a cui si riferisce un’identità. Se specifichi uno spazio dei nomi, Customer Journey Analytics cercherà l’Identity Map di ogni riga per questa chiave dello spazio dei nomi e utilizzerà l’identità in tale spazio dei nomi come ID persona per tale riga. Poiché Customer Journey Analytics non è in grado di eseguire una scansione completa del set di dati di tutte le righe per determinare quali spazi dei nomi sono effettivamente presenti, nel menu a discesa vengono elencati tutti gli spazi dei nomi possibili. È necessario sapere quali spazi dei nomi sono specificati nei dati; questi spazi dei nomi non vengono rilevati automaticamente. |

{style="table-layout:auto"}

### Casi edge di Identity Map {#id-map-edge}

Questa tabella mostra le due opzioni di configurazione quando i casi edge sono presenti e come vengono gestiti:

| Opzione | Non ci sono ID presenti in Identity Map | Più ID, nessuno contrassegnato come primario | Più ID contrassegnati come primari | Singolo ID, contrassegnato come primario o meno | Spazio dei nomi non valido con un ID contrassegnato come primario |
|---|---|---|---|---|---|
| **[!UICONTROL Usa spazio dei nomi dell&#39;identità primaria] selezionato**<br/>![&#x200B; Usa spazio dei nomi dell&#39;identità primaria](assets/use-primary-identity-namespace.png) | Customer Journey Analytics rilascia la riga. | Customer Journey Analytics rilascia la riga, poiché non è specificato alcun ID primario. | Tutti gli ID contrassegnati come primari, sotto tutti gli spazi dei nomi, vengono estratti in un elenco. Sono quindi ordinati alfabeticamente. Con il nuovo ordinamento, il primo spazio dei nomi con il primo ID viene utilizzato come ID persona. | Il singolo ID viene utilizzato come ID persona. | Anche se lo spazio dei nomi può non essere valido (non presente in Adobe Experience Platform), Customer Journey Analytics utilizza l’ID primario nello spazio dei nomi come ID persona. |
| **[!UICONTROL Spazio dei nomi specifico di Identity Map] selezionato**<br/>![&#x200B; Non utilizzare lo spazio dei nomi dell&#39;identità primaria](assets/not-use-primary-identity-namespace.png) | Customer Journey Analytics rilascia la riga. | Tutti gli ID nello spazio dei nomi selezionato vengono estratti in un elenco e il primo viene utilizzato come ID persona. | Tutti gli ID nello spazio dei nomi selezionato vengono estratti in un elenco e il primo viene utilizzato come ID persona. | Tutti gli ID nello spazio dei nomi selezionato vengono estratti in un elenco e il primo viene utilizzato come ID persona. | Tutti gli ID nello spazio dei nomi selezionato vengono estratti in un elenco e il primo viene utilizzato come ID persona. (Al momento della creazione della connessione è possibile selezionare solo uno spazio dei nomi valido, pertanto non è possibile utilizzare uno spazio dei nomi/un ID non valido come ID persona). |

{style="table-layout:auto"}

## Calcolare il numero medio di eventi giornalieri {#average-number}

Questo calcolo viene eseguito per ogni set di dati della connessione.

1. Passa a [Query Service di Adobe Experience Platform](https://experienceleague.adobe.com/it/docs/experience-platform/query/home) e crea una query.

   La query si presenta così:

   ```
   Select AVG(A.total_events) from (Select DISTINCT COUNT (*) as total_events, date(TIMESTAMP) from analytics_demo_data GROUP BY 2 Having total_events>0) A;
   ```

   In questo esempio, “analytics_demo_data” è il nome del set di dati.

2. Per mostrare tutti i set di dati esistenti in Adobe Experience Platform, esegui la query `Show Tables`.


>[!MORELIKETHIS]
>
>* [Panoramica sull’acquisizione di dati](/help/data-ingestion/data-ingestion.md)
>* Blog: [Come sfruttare i set di dati di evento, ricerca e profilo in Adobe Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/how-to-leverage-event-lookup-and-profile-datasets-in-adobe-customer-journey-analytics-12699?lang=it)

