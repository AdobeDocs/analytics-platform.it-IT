---
title: Note sulla versione corrente di Customer Journey Analytics
description: Consulta le ultime note sulla versione di Customer Journey Analytics, incluse nuove funzioni, problemi risolti e versioni rimandate per il periodo corrente.
exl-id: e8eab856-34e0-4875-b441-b1e680b9e111
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/EQKhna8E33DddZQGWe3ASBKMY9r-UsfuUcJg7DMwH0w'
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
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: d3c978ee-1ff0-4475-968a-721e2dd99ef1
    internal-label: Freeform tables
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ee41180fa5d78c0f18c0e8b5025c2cb5e9c83c6c
workflow-type: tm+mt
source-wordcount: '1535'
ht-degree: 14%
---
# Note sulla versione corrente di Customer Journey Analytics (ottobre - dicembre 2026)

**Ultimo aggiornamento**: 11 dicembre 2026

Queste note sulla versione coprono il periodo di rilascio da ottobre a dicembre 2026. I rilasci di Adobe Customer Journey Analytics funzionano su un [modello di consegna continua](releases.md) che consente un approccio più scalabile e graduale alla distribuzione delle funzioni. Di conseguenza, queste note sulla versione vengono aggiornate diverse volte al mese. Consultale regolarmente.

## Funzioni nuove o aggiornate

| Funzione e descrizione | [Avvio del rollout](releases.md) | [Disponibilità generale](releases.md) |
| -----------|-----------|-----------|
| **Autorizzazione di sola lettura per il server Customer Journey Analytics MCP**<br/> Gli amministratori ora possono concedere agli utenti l&#39;accesso in sola lettura al server Customer Journey Analytics MCP. Il nuovo elemento di autorizzazione [!UICONTROL Accesso in sola lettura MCP] consente agli utenti di accedere a tutti gli strumenti di sola lettura, senza consentire loro di creare progetti, segmenti o metriche calcolate.<p>L&#39;elemento di autorizzazione esistente [!UICONTROL Accesso MCP] è stato rinominato [!UICONTROL Accesso completo MCP]. Gli utenti con questa autorizzazione possono accedere a tutti gli strumenti, compresi quelli che creano, modificano o eliminano componenti.</p><p>Per ulteriori informazioni, vedere [Impostare le autorizzazioni](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) nella documentazione del server Customer Journey Analytics MCP.</p> | | 6 ottobre 2026 |
| **Analizzare le esperienze dei clienti LLM in Analysis Workspace con Informazioni sulla conversazione**<br/> Customer Journey Analytics ora inserisce dati di chat non strutturati in Analysis Workspace, consentendo di creare rapporti sulle esperienze di navigazione e acquisto basate su LLM che si verificano nelle proprietà.<p>Con questa funzionalità è possibile:</p><ul><li>Raccogli i prompt, le risposte e i metadati degli agenti dagli agenti di conversazione (agenti personalizzati della tua organizzazione o Adobe Brand Concierge) tramite Web SDK.</li><li>Analizza l’intento, il tono e il sentiment in modo da comprendere cosa chiedono i clienti, come risponde il tuo agente e come i clienti percepiscono le loro interazioni.</li><li>Analizza in scala utilizzando lo schema, i set di dati e le visualizzazioni dati esistenti, quindi acquisisci informazioni in Analysis Workspace.</li><li>Connetti le conversazioni ai risultati legando le interazioni degli agenti ai percorsi di clienti più ampi, in modo da poter misurare l’impatto reale sulla conversione, sul coinvolgimento e altro ancora.</li></ul><p>In precedenza, le esperienze basate su LLM erano difficili da misurare e quasi impossibili da collegare ai percorsi di clienti esistenti.</p><p>Per ulteriori informazioni, vedere [Informazioni sulla conversazione](/help/conversation-insights/overview.md).</p> | 29 ottobre 2026<p>(Originariamente pianificato per il 22 settembre 2026)</p> | Da definire |
| **Integrazione di Adobe Brand Visibility**<br/> Connetti Adobe Brand Visibility con i dati Customer Journey Analytics della tua organizzazione in modo da poter misurare in che modo l&#39;individuazione basata sull&#39;intelligenza artificiale si traduce in un coinvolgimento reale del sito Web e in risultati di business.<p>Per ulteriori informazioni, vedere [Integrazione Adobe Brand Visibility](/help/integrations/bv/bv.md).</p> | | 8 ottobre 2026 |
| **Area di lavoro Percorsi: Confronta percentuali**<br/> Quando si confronta un percorso con un periodo precedente, è ora possibile abilitare la nuova opzione [!UICONTROL Confronta percentuali] per visualizzare la modifica in punti percentuali per ogni nodo, freccia e abbandono. Questo è utile quando si confrontano le percentuali, ad esempio la fidelizzazione tra nodi o l’abbandono, perché il confronto rimane accurato anche quando il numero di persone nel percorso differisce tra intervalli di date.<p>Per ulteriori informazioni, vedere &quot;Confrontare le percentuali&quot; in [Configurare una visualizzazione dell&#39;area di lavoro del Percorso](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | 19 ottobre 2026 |
| **Etichette di legenda concise nelle visualizzazioni**<br/>&#x200B;È ora possibile abbreviare le etichette di legenda delle visualizzazioni, distinguendole immediatamente. L&#39;impostazione [!UICONTROL Etichette concise] si concentra in modo intelligente sulle informazioni che differenziano un&#39;etichetta dall&#39;altra rimuovendo i nomi di metrica, segmento, elemento dimensionale o intervallo di date condivisi da ogni etichetta.<p>Senza etichette concise, ogni etichetta di legenda ripete i nomi condivisi, il che può comportare etichette lunghe le cui differenze sono visibili solo al passaggio del mouse.</p><p>Le etichette concise sono disattivate per impostazione predefinita e sono disponibili per le visualizzazioni ad area, a barre, combinate, ad anello, istogramma, a barre orizzontali, a linee e a Venn, incluse le versioni sovrapposte.</p><p>Per ulteriori informazioni, vedere [Etichette concise](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | 29 ottobre 2026 |
| **Genera automaticamente descrizioni per componenti e progetti** <br/>Ora puoi generare automaticamente descrizioni per dimensioni, metriche, metriche calcolate, segmenti e intervalli di date. Questo consente agli utenti di Workspace di capire quali componenti utilizzare, soprattutto nelle organizzazioni con librerie di componenti di grandi dimensioni. <p>È possibile generare una descrizione per un singolo componente o per più componenti contemporaneamente. Per ulteriori informazioni, vedere [Generare automaticamente le descrizioni](/help/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>Puoi anche generare descrizioni per i progetti Workspace quando [salvi un progetto](/help/analysis-workspace/build-workspace-project/save-projects.md) o da [Informazioni e impostazioni progetto](/help/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | 29 ottobre 2026 | 18 novembre 2026 |
| **CX Enterprise Coworker: fai domande sul tuo contenuto** <br/>Ora puoi utilizzare Chat con coworking per ottenere risposte accurate sul contenuto da Content Analytics. Ponete una domanda specifica, ad esempio &quot;Quali immagini hanno generato maggiori ricavi lo scorso trimestre?&quot;, o una domanda generale, ad esempio &quot;Quale tipo di contenuto devo dare la priorità?&quot;. Coworker è consapevole di come i dati di Content Analytics siano strutturati e applica le regole di reporting che farebbe un analista esperto, in modo che gli esperti di marketing e altri utenti aziendali ottengano risultati affidabili senza una profonda esperienza Content Analytics.<p>Per ulteriori informazioni, consulta [Poni domande sul tuo contenuto con Chat di Coworker](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/content-performance/ask-content-questions).</p> | 14 ottobre 2026 | 3 novembre 2026 |
| **Esperienza interna al prodotto per Coworker**<br/> Coworker è ora disponibile in un pannello di chat in Analysis Workspace. Il progetto aperto viene utilizzato come contesto, pertanto puoi porre domande sull’analisi senza spiegare cosa contiene il progetto.<p>Utilizzando l’esperienza interna al prodotto per Collaboratore, puoi:</p><ul><li>Riepilogare il progetto aperto, trovare informazioni approfondite ed eseguire l&#39;analisi della causa principale.</li><li>Crea e modifica il progetto con prompt in linguaggio naturale. Ad esempio, puoi aggiungere pannelli e tabelle, suddividere i dati, modificare i tipi di visualizzazione e gli intervalli di date e creare segmenti.</li></ul><p>Per ulteriori informazioni, vedere [Utilizzare l&#39;esperienza interna al prodotto per Collaborator](/help/analysis-workspace/coworker.md).</p> | 29 ottobre 2026 | 7 dicembre 2026 |
| **API Customer Journey Analytics: report con tendenze avanzate per le date**<br/> Una nuova guida descrive le funzioni avanzate dei report con tendenze per le date, inclusi i confronti tra intervalli di date e l&#39;aggiunta di segmenti.<p>Per ulteriori informazioni, consulta [Rapporti con tendenze avanzate sulle date](https://developer.adobe.com/cja-apis/docs/endpoints/reporting/advanced) nella documentazione dell&#39;API di Customer Journey Analytics.</p> | | 1 novembre 2026 |



### Correzioni in Customer Journey Analytics

<!--The following list is up to Dec 11 @3:25pm-->

**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343 454991 468242 467910 510057, AN-, AN-, AN-, AN-, AN-, AN-
**Componenti**:
**Connessioni**: AN-511812, AN-510612
**Content Analytics**: 497715
**Analisi guidata**: AN-504083, AN-504730
**Esportazioni**: AN-508165, AN-505906, AN-501209, AN-509041, AN-502746, AN-495079, AN-493500, AN-498685, AN-513644, AN-497063
**Visualizzazioni dati**: AN-511664, AN-506759, AN-505157, AN-501126, AN-503546, AN-504076, AN-504527, AN-497685, AN-497088, AN-496558, AN-460972, AN-442279, AN-517985
**Acquisizione dei dati**: AN-506709, AN-504179, AN-503622, AN-504626, AN-504563, AN-502231, AN-500536, AN-498557, AN-496372, AN-499561, AN-499778, AN-490474, AN-494240, AN-492237, AN-494263, AN-498784, AN-512235, AN-512119, AN-499061, AN-491239 513388 509825, AN-, AN-, AN-
**Implementazione**:
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Generazione rapporti**: AN-507802, AN-506816, AN-508473, AN-508011, AN-502941, AN-501642, AN-501548, AN-505577, AN-501963, AN-501894, AN-501767, AN-497724, AN-499212, AN-495639, AN-499369, AN-496254, AN-501809, AN-494375, AN-512476, AN-498854 496975 462471 463210 511755, AN-, AN-, AN-, AN-, AN-, AN-
**Segmentazione**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078, AN-465305
**Rapporti pianificati**: AN-512029, AN-509009, AN-498635, AN-494373, AN-493900
**Metriche e dimensioni condivise**: AN-503177, AN-496649, AN-512578
**Analisi del pubblico**: AN-503070, AN-502214, AN-498642, AN-430065
**Altro**: AN-458463

## Funzioni posticipate

| Funzione e descrizione | [Avvio del rollout](releases.md) | [Disponibilità generale](releases.md) |
| -----------|-----------|-----------|
| **Generazione rapporti sulla popolazione totale**<br/>&#x200B;È ora possibile analizzare e creare rapporti sulle entità definite nei set di dati di profilo e di ricerca esistenti in una connessione Customer Journey Analytics. Tale analisi e reporting vanno oltre la serie temporale di eventi dai set di dati evento. <p>Questa funzionalità consente di abilitare nuove classi di query, metriche e definizioni di pubblico che riflettono l’intero ambito della base clienti di un’azienda.</p><p>Il collegamento alla documentazione seguirà a breve.</p> | | Da definire<p>(Originariamente pianificato per il 22 settembre 2026)</p> |
| **Servizi di contenuti multimediali in streaming: supporto dei dati di pianificazione** <br/>Puoi caricare dati di pianificazione di precedenti contenuti live multimediali in streaming per monitorare l’audience con maggiore facilità e precisione.<p>Di seguito sono riportati alcuni esempi di contenuti live supportati con la pianificazione del caricamento dei dati:</p><ul><li>Piattaforme FAST (Free Ad-Supported TV)</li><li>Flussi locali</li><li>Sport live</li></ul><p>Il caricamento dei dati di pianificazione ti consente di tenere traccia dei dati sul pubblico per i singoli programmi eseguiti durante il periodo di tempo indicato nel file di caricamento. Puoi anche raccogliere i dati sul pubblico per argomenti o segmenti di programma specifici.</p><p>Queste funzionalità sono disponibili indipendentemente da come hai implementato Streaming Media Collection.</p><p>In precedenza, era difficile collegare con precisione una determinata sessione a programmi specifici durante l’analisi di contenuti live, a singoli argomenti o a segmenti di programma.</p><p>Per ulteriori informazioni, consulta [Caricare dati di pianificazione per tenere traccia del contenuto live](https://experienceleague.adobe.com/it/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | 29 ottobre 2025 | Da definire<p>(Originariamente previsto per il 29 ottobre 2025)</p> |

>[!MORELIKETHIS]
>
>* [Note sulla versione precedente di Customer Journey Analytics per il 2026](/help/release-notes/2026.md)
>* [Note sulla versione di Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/release-notes/latest.html?lang=it)
>* [Note sulla versione di Streaming Media Collection](https://experienceleague.adobe.com/docs/media-analytics/using/additional-resources/release-notes.html?lang=it)
>* [Note sulla versione di CX Enterprise](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=it)
>* [Aggiornamenti alla documentazione di Customer Journey Analytics](/help/release-notes/doc-changes.md)
