---
title: Aggiornamenti della documentazione di Customer Journey Analytics
description: Elenco degli aggiornamenti dei contenuti della documentazione di Customer Journey Analytics impostati a partire da dicembre 2019.
exl-id: 1cfb9810-e083-4a68-9c58-295e674da8d7
solution: Customer Journey Analytics
feature: Release Notes
autotag-review: '2026-05-19T11:00:09.733Z'
TQID: 'https://experienceleague.adobe.com/hHcvSYqGtYuKbPLvtu2qALBNLA0cogWxEUYxu-ktUvM'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b743a5d9-dc51-41ed-8b2f-86a1f8de430f
    internal-label: Analytics dashboards
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
  - id: eb00932f-4d46-46bc-b1d8-10de7588db8d
    internal-label: Data governance
subfeature_v2:
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: e182afd27c3541b9cf06170e75d63b6b3082c724
workflow-type: tm+mt
source-wordcount: '7581'
ht-degree: 90%
---

# Customer Journey Analytics - Aggiornamenti della documentazione

I seguenti aggiornamenti sono stati apportati alla documentazione di Customer Journey Analytics, fin dalla sua introduzione.

## 2026

| Funzione | Descrizione |
|---|---|
| **Dicembre 2026** | |
| Guardrail per unione persona-account B2B | Sono stati aggiunti [guardrail](/help/technotes/guardrails.md) per le righe da segnalare per ogni account e per la persona B2B per l’unione dell’intervallo di lookback e la frequenza di ripetizione dell’account. Sono state rimosse anche le righe duplicate e sono stati chiariti i nomi delle protezioni della visualizzazione dati. |
| Guardrail per righe per connessione all&#39;anno | È stato aggiornato il guardrail [&#x200B; per righe per connessione all&#39;anno](/help/technotes/guardrails.md#data-transfer-limits) con limiti più elevati per alcuni centri dati. |
| **Novembre 2026** | |
| Utilizzare Coworker per l’aggiornamento a Customer Journey Analytics | Aggiornamento di [Aggiornamento da Adobe Analytics a Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md) con collegamenti alle nuove funzionalità di Adobe CX Enterprise Coworker, ad esempio la generazione di passaggi di aggiornamento e la convalida dei dati. |
| Ambito di deduplicazione delle metriche | È stata rimossa l&#39;avvertenza applicata quando l&#39;ambito di deduplicazione di una metrica [&#x200B; è stato impostato su Persona](/help/data-views/component-settings/metric-deduplication.md), in base alla quale la metrica è stata valutata per mesi di calendario completi. Per una metrica con un ambito di deduplicazione impostato su Persona, la deduplicazione ora si applica solo all’interno dell’intervallo di reporting selezionato. |
| **Ottobre 2026** | |
| Guardrail per le visualizzazioni dati | È stato aggiornato il [guadrail](/help/technotes/guardrails.md) per il numero massimo di visualizzazioni dati per un&#39;organizzazione (da 2.000 a 5.000). |
| Aggiungere dati multimediali a pagamento con dati web | [Guida di utilizzo](/help/use-cases/cross-channel/paid-media-web.md) su come unire i dati multimediali a pagamento con i dati web. |
| Blocca selezione per visualizzazioni | [Gestione delle origini dati](/help/analysis-workspace/visualizations/t-sync-visualization.md) ristrutturata per separare la configurazione delle impostazioni dell&#39;origine dati dal blocco della selezione. È stato inoltre chiarito il funzionamento di [blocca selezione](/help/analysis-workspace/visualizations/t-sync-visualization.md#lock-selection) quando una visualizzazione è bloccata sulle righe di una tabella a forma libera, incluso ciò che accade quando le righe di raggruppamento bloccate non sono più nella tabella. |
| Distinzione tra maiuscole e minuscole per gli operatori di segmenti | È stato chiarito che quando si utilizzano [operatori standard](/help/components/segments/seg-operators.md#standard-operators), i risultati non distinguono tra maiuscole e minuscole, ad eccezione di **[!UICONTROL corrispondenze]** e **[!UICONTROL non corrispondono]**. |
| Navigazione tramite tastiera per le colonne della tabella | È stato documentato come [ridimensionare](/help/analysis-workspace/workspace-faq/aw-accessibility.md#resize-columns) e [ridisporre](/help/analysis-workspace/workspace-faq/aw-accessibility.md#rearrange-columns) le colonne della tabella in Analysis Workspace utilizzando la tastiera, incluso il feedback dell&#39;assistente vocale. Ai tasti di scelta rapida è stata aggiunta anche una sezione [Azioni colonna tabella](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#table-column-actions). |
| Assistente AI e Data Insights Agent sostituiti da Collaboratore | Sono stati rimossi gli articoli di AI Assistant e Data Insights Agent. Adobe CX Enterprise Coworker sostituisce entrambe le funzionalità. Per ulteriori informazioni, consulta [Analizzare i dati con Chat con coworking](https://experienceleague.adobe.com/it/docs/coworker/content/chat/use-cases/data-insights/analytics-overview). È stato aggiornato anche il [supporto delle funzionalità di Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md#cja-not-aa) per riflettere la modifica. |
| Canale multimediale a pagamento Content Analytics | [documentazione](/help/content-analytics/config/paid-media.md) completa sulla configurazione automatica dei set di dati e dei componenti della visualizzazione dati risultante dall&#39;utilizzo di un connettore di origine di file multimediali a pagamento (come Google Ads o Meta Ads) e dalla configurazione e attivazione del canale Content Analytics Paid Media. |
| Insight conversazionali | [Documentazione](/help/conversation-insights/overview.md) per Informazioni sulla conversazione. |
| Visibilità del brand | È stata aggiornata la documentazione per l&#39;integrazione in entrata [Brand Visibility](/help/integrations/bv/bv.md#inbound-integration) con ulteriori dettagli. |
| **Settembre 2026** | |
| Confronto tra aree di lavoro percorsi su frecce e abbandono | È stata aggiornata l&#39;impostazione &#39;[!UICONTROL Confronta con]&#39; in [Configurare una visualizzazione dell&#39;area di lavoro del Percorso](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings) per mostrare che la variazione percentuale tra gli intervalli di date ora viene visualizzata su ogni nodo, freccia e abbandono nel percorso. |
| Post di blog incorporati | Ha incorporato i seguenti post sul blog:<ul><li>[Playbook completo per gestire &#39;Nessun valore&#39; in Adobe CJA](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/the-complete-playbook-for-handling-no-value-in-adobe-cja-12769?lang=it#M598)</li><li>[Indagine approfondita sui casi di utilizzo dell&#39;uscita dei dati di Adobe Experience Platform e Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/adobe-experience-platform-customer-journey-analytics-data-egress-use-cases-deep-dive-12725?lang=it)</li></ul>nei nostri [Casi d&#39;uso sull&#39;esportazione dei dati](/help/use-cases/data-export/overview.md) e un nuovo articolo del caso d&#39;uso [Nessun valore](/help/use-cases/data-views/no-value.md). |
| Nuove azioni di collegamento di ridimensionamento | Le nuove scelte rapide da tastiera disponibili in Analysis Workspace ora consentono di [ridimensionare un pannello o una visualizzazione](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#resize-panel-or-visualization) in modo più ampio, ridotto, più alto o più breve. |
| **Agosto 2026** | |
| Informazioni più chiare sull’aggiornamento dei tipi di pubblico | Quando [pubblichi tipi di pubblico](/help/components/audiences/publish.md#audience-builder), chiarisci che il numero di tipi di pubblico che possono essere pianificati per l&#39;aggiornamento dipende dall&#39;adesione a Customer Journey Analytics ed è compreso tra 75 e 150. |
| **Luglio 2026** | |
| Visibilità del brand | Documentazione per l&#39;integrazione in entrata [Brand Visibility](/help/integrations/bv/bv.md#inbound-integration). |
| Interfaccia di utilizzo | È stata aggiornata la documentazione dell&#39;[interfaccia di utilizzo](/help/connections/manage-connections.md#usage) per le connessioni. |
| Analisi dei sottoeventi | Documentazione per [analisi sub-evento](/help/components/segments/sub-event.md) e [contenitori personalizzati](/help/data-views/create-dataview.md#custom-containers). |
| Classificazioni in linea | Documentazione per [classificazioni in linea](/help/analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md#inline-classifications). |
| **Giugno 2026** | |
| Nuova guida GA4 | Aggiunta di [Transizione da Google Analytics 4 a Customer Journey Analytics](https://experienceleague.adobe.com/it/docs/analytics-platform/using/compare-aa-cja/ga-to-cja/home) completata. |
| **Maggio 2026** | |
| Libreria JavaScript per Content Analytics | Documentazione relativa alla modalità di implementazione di Content Analytics per il canale web utilizzando la [libreria JavaScript di Content Analytics](/help/content-analytics/config/tags-agnostic.md) senza richiedere i tag della raccolta dati di Experience Platform. |
| Considerazioni su Data Mirror | [Documentazione](/help/data-mirror/considerations.md) che descrive i fattori da considerare durante la configurazione dei [set di dati Data Mirror](/help/data-mirror/data-mirror.md). |
| Canale per dispositivi mobili di Content Analytics | La [documentazione di Content Analytics](/help/content-analytics/content-analytics.md) è stata aggiornata per illustrare le funzionalità e la configurazione del canale per dispositivi mobili di Content Analytics. |
| **Aprile 2026** | |
| Linee guida per i campi derivati | È stato aggiunto un articolo con [linee guida](/help/use-cases/data-views/derived-fields/guidelines.md) (best practice, guardrail e problematiche comuni) per l’utilizzo dei campi derivati. |
| È stata aggiunta la documentazione mancante per due set di dati che possono essere inclusi durante l’integrazione di Journey Optimizer | Quando il componente aggiuntivo per la messaggistica transazionale a velocità effettiva elevata è abilitato per la propria organizzazione IMS, nella connessione vengono inclusi [due ulteriori set di dati generati dal sistema e non di profilo](/help/integrations/ajo.md#high-throughput-add-on-datasets). |
| Casi d’uso aggiornati per l’analisi per coorte | In base al feedback, sono stati aggiunti alcuni esempi di Analysis Workspace ai casi di utilizzo dell’analisi per coorte. |
| **Marzo 2026** | |
| Raggruppamento dei dati di un pannello | È stata riorganizzata la documentazione relativa alla [zona di rilascio di un pannello](/help/analysis-workspace/c-panels/panels.md#drop-zone) per supportare la nuova funzionalità di [raggruppamento](/help/analysis-workspace/c-panels/panels.md#break-down-a-panel). |
| Nota tecnica sugli ID non validi (BAVID) | Nuova [nota tecnica sugli ID non validi](/help/technotes/badids.md). La nota tecnica spiega la definizione di ID non valido, la posizione in cui vengono utilizzati gli ID non validi nell’interfaccia di Customer Journey Analytics e come individuare la presenza di ID non validi nei dati della connessione. |
| Riprogettazione dell’anteprima dei set di dati nelle connessioni | È stata aggiornata la documentazione per migliorare l’esperienza di anteprima dei dati quando si [aggiungono](/help/connections/create-connection.md#add-datasets) o [modificano](/help/connections/create-connection.md#edit-a-dataset) set di dati in connessioni basate su persone, inclusa la documentazione contenente [informazioni aggiuntive sull’anteprima dell’unione](/help/stitching/use-stitching-ui.md#datasets-preview) per i set di dati abilitati per l’unione. |
| Miniature e anteprime di Content Analytics | Documentazione su [miniature](/help/content-analytics/report/report.md#thumbnails) e [anteprime](/help/content-analytics/report/report.md#previews) per visualizzazioni aggiuntive in Content Analytics. |
| **Febbraio 2026** | |
| Sostituzioni intestazione | Documentazione sulla [configurazione aggiuntiva delle sovrascritture delle intestazioni](/help/content-analytics/config/guided.md#header-overrides) per Content Analytics. |
| Guardarail per le metriche calcolate | È stato aggiornato il [guardrail per il numero massimo di metriche calcolate per un’organizzazione](/help/technotes/guardrails.md#segments-and-calculated-metrics). Il valore massimo ora è 50.000. |
| Content Analytics autonomo | È stata aggiunta la documentazione per una [configurazione autonoma di Content Analytics](/help/content-analytics/config/standalone.md). |
| **Gennaio 2026** | |
| Progettare uno schema | Sono stati aggiunti il contesto e informazioni significative a [Progettare lo schema da utilizzare con Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md). |


## 2025

| Funzione | Descrizione |
| --- | --- |
| **Dicembre 2025** | |
| Implicazioni delle modifiche alla sandbox | Sono state aggiunte le implicazioni di un’eliminazione o reimpostazione della sandbox all’articolo [Implicazioni relative all’eliminazione e alla reimpostazione](/help/technotes/deletion.md). |
| **Novembre 2025** | |
| Guardrail per righe al giorno in una connessione | Sono state aggiunte [informazioni sui guardrail per i limiti di trasferimento dei dati](/help/technotes/guardrails.md) relative al numero massimo medio di righe al giorno in una connessione. |
| **Ottobre 2025** | |
| Gestire l’accesso all’agente Data Insights | Il [processo e i requisiti di autorizzazione per abilitare le visualizzazioni dati](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai) sono stati aggiornati. |
| Configurazione dell’attribuzione | Aggiornamenti aggiuntivi per riflettere le nuove opzioni di configurazione dell’attribuzione per modello, contenitore e intervallo di lookback. |
| Acquisire e utilizzare i tipi di pubblico di Experience Platform | È stato aggiornato l’articolo sul caso d’uso su come [acquisire e utilizzare i tipi di pubblico di Experience Platform](/help/use-cases/data-ingestion/ingest-aep-segments.md). |
| Preparare l’organizzazione all’aggiornamento a Customer Journey Analytics | Sono state aggiunte informazioni su come [preparare un’organizzazione all’aggiornamento a Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md). |
| Rapporto su LLM e traffico generato da IA | È stato aggiunto l’[articolo del caso d’uso](/help/use-cases/data-views/derived-fields/ai-traffic.md) su come creare rapporti sul traffico generato da IA e LLM utilizzando come base i campi derivati. Questo documento si basa sull’articolo del blog [Tracciamento e analisi del traffico generato da IA e LLM in Adobe Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/tracking-and-analyzing-llm-and-ai-generated-traffic-in-adobe/ba-p/771967?profile.language=it). |
| **Settembre 2025** | |
| Date precedenti al 1900 | È stata aggiunta una [nota](/help/connections/create-connection.md#datasets) sulla gestione delle date precedenti al 1900 da parte di Customer Journey Analytics. |
| Reporting in tempo reale | La documentazione sul [reporting in tempo reale](/help/components/real-time/real-time.md) in Customer Journey Analytics è stata aggiunta. |
| Interfaccia di utilizzo | È stata aggiunta la documentazione per l’[interfaccia di utilizzo](/help/connections/manage-connections.md#usage) aggiornata in Connessioni. |
| Unione dei set di dati di Journey Optimizer | È stato documentato l&#39;[elenco di set di dati di Journey Optimizer generati automaticamente](/help/stitching/overview.md#journey-optimizer-datasets) che possono essere utilizzati nell&#39;unione. |
| Etichette di contesto | Sono state aggiunte ulteriori informazioni di base sull’utilizzo e lo scopo di [etichette di contesto](/help/data-views/component-settings/overview.md#context-labels) nei componenti della visualizzazione dati. |
| **Agosto 2025** | |
| Nuova integrazione con Adobe Advertising | Sono state aggiunte informazioni sull’[integrazione con Adobe Advertising](/help/integrations/advertising.md). |
| Nuove funzioni del campo derivato | Documentazione per le nuove funzioni del campo derivato: [Calcolo della data](/help/data-views/derived-fields/derived-fields.md#date-math), [Profondità](/help/data-views/derived-fields/derived-fields.md#depth) e [Conversione di tipo](/help/data-views/derived-fields/derived-fields.md#typecast). |
| **Luglio 2025** | |
| Debugger | Nuovo articolo su come abilitare, utilizzare e disabilitare il debugger del progetto in Analysis Workspace. |
| Consigli sulle prestazioni della visualizzazione del flusso | Sono state aggiunte informazioni che indicano che lasciare più di 10 nodi espansi in una singola visualizzazione del flusso può influire sul tempo di reporting. |
| Metodo alternativo per concedere all’app Azure di Adobe l’accesso alla chiave | Sono state aggiunte informazioni sulla concessione di autorizzazioni tramite il consenso di autorizzazione durante la [configurazione delle chiavi gestite dal cliente](/help/privacy/cmk.md#set-up-customer-managed-keys-for-customer-journey-analytics-on-azure) per Customer Journey Analytics in Azure. |
| **Giugno 2025** | |
| Nuove azioni di scelta rapida da tastiera | Le nuove scelte rapide da tastiera disponibili in Analysis Workspace ora consentono di [spostare i pannelli di Workspace](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#move-panel-actions) in alto e in basso in un progetto. |
| **Maggio 2025** | |
| Customer Journey Analytics [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} | Bozza della documentazione sulla prossima versione di Customer Journey Analytics B2B edition, tra cui: <ul><li>nuovi articoli di [panoramica](/help/getting-started/cja-b2b-edition.md), [concetti e funzioni](/help/getting-started/cja-b2b-concepts-features.md), [guida rapida](/help/getting-started/cja-b2b-quick-start-guide.md), [guida alla transizione](/help/getting-started/cja-b2b-transition.md) e [casi d’uso](/help/use-cases/b2b/b2b-edition/use-cases-overview.md) e</li><li>numerosi aggiornamenti alla documentazione esistente.</li></ul>La documentazione, gli articoli e le funzioni di Customer Journey B2B Edition sono etichettati con un badge [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. |
| Convalidare l’unione delle identità | È stata aggiunta la documentazione sulla [convalida](/help/stitching/validate.md) del modo in cui l’unione delle identità influisce sui tassi di successo dell’autenticazione e sulle prestazioni complessive di identificazione delle persone. |
| Dimensione Profondità evento | Documentazione per la nuova dimensione Profondità evento, come parte delle [dimensioni standard](/help/components/dimensions/overview.md#standard-dimensions) per una visualizzazione dati. |
| **Aprile 2025** | |
| Aumento dei limiti di esportazione di tabelle complete | Il [numero di colonne](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/export/export-cloud#comparison-of-full-table-export-in-customer-journey-analytics-to-data-warehouse-in-adobe-analytics) che è possibile utilizzare per l’esportazione di tabelle complete è stato aumentato da 5 dimensioni e 5 metriche a 10 dimensioni e 10 metriche. |
| Connessioni | La documentazione sulle connessioni di Customer Journey per la prossima Customer Journey B2B Edition è stata rivista e aggiornata. |
| Caso di utilizzo: analisi del prodotto | È stata aggiunta una sezione sull’[analisi del prodotto in Customer Journey Analytics](/help/use-cases/product-analysis.md). |
| Metriche e dimensioni condivise | È stata aggiunta la documentazione per la funzione [Metriche e dimensioni condivise](/help/data-views/shared-metrics-dimensions/smd-overview.md). |
| Report Builder | La documentazione di [Report Builder](/help/report-builder/rb-overview.md) è stata rivista e aggiornata. |
| Visualizzare e gestire l’utilizzo | È stata rielaborata la documentazione su come [visualizzare](/help/connections/manage-connections.md#usage) e [gestire](/help/technotes/estimate-usage.md) l’utilizzo di Customer Journey Analytics |
| Adobe Content Analytics | [Content Analytics](/help/content-analytics/content-analytics.md) consente di analizzare in modo rapido e semplice grandi volumi di dati sui contenuti per scoprire tendenze, individuare anomalie, identificare il sovraccarico di contenuti e ottenere insight dall’esposizione dei contenuti. |
| Sono stati aggiornati i campi XDM per la raccolta di dati per contenuti in streaming in Adobe Experience Platform | Durante la raccolta dei dati dei contenuti in streaming in Adobe Experience Platform, i percorsi dei campi XDM mostrati sotto l’intestazione “Percorso dei campi XDM” nella documentazione sui parametri per contenuti in streaming non devono più essere utilizzati. Questi percorsi dei campi si trovano nelle pagine seguenti e sono contrassegnati come “Obsoleti”: [Parametri audio e video](https://experienceleague.adobe.com/it/docs/media-analytics/using/implementation/variables/audio-video-parameters), [Parametri annuncio](https://experienceleague.adobe.com/it/docs/media-analytics/using/implementation/variables/ad-parameters), [Parametri capitolo](https://experienceleague.adobe.com/it/docs/media-analytics/using/implementation/variables/chapter-parameters), [Parametri stato del lettore](https://experienceleague.adobe.com/it/docs/media-analytics/using/implementation/variables/player-state-parameters) e [Parametri qualità](https://experienceleague.adobe.com/it/docs/media-analytics/using/implementation/variables/quality-parameters). |
| Media Collection: aggiornamenti del connettore di origine di Adobe per il nuovo XDM per Media Reporting | Il connettore di origine di Analytics mappa automaticamente i dati di contenuti multimediali in streaming in Adobe Analytics agli stessi campi utilizzati da Web SDK. Precedentemente, i dati erano mappati sia sulle vecchie che sulle nuove posizioni, ma solo la nuova posizione verrà utilizzata in futuro. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| Modifica terminologica di “Filtri” in “Segmenti” | In precedenza, Adobe Customer Journey Analytics definiva i segmenti “filtri”. Questa terminologia è ora in linea con Adobe Analytics. I “filtri” vengono ora denominati “segmenti”. (Ovviamente, i filtri di ricerca sono ancora chiamati “filtri”.) L’interfaccia utente e la documentazione sono state aggiornate. |
| **Marzo 2025** | |
| Casi d’uso della metrica quantistica | Sono stati aggiunti casi d’uso per la raccolta di dati da [Metrica quantistica](/help/use-cases/third-party/quantum-metric/qm-overview.md). |
| Modello di utilizzo prodotto | Un nuovo modello di Workspace consente di visualizzare il modo in cui il prodotto Customer Journey Analytics viene utilizzato all’interno dell’organizzazione. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/templates/use-templates). |
| Guida per l’aggiornamento di Customer Journey Analytics | Consente di generare una guida dettagliata per l’aggiornamento da Adobe Analytics a Customer Journey Analytics. Per iniziare a generare la guida personalizzata, accedi a [!DNL Customer Journey Analytics], quindi seleziona **[!UICONTROL Aggiornamento a Customer Journey Analytics]** nella scheda **[!UICONTROL Workspace]**. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/compare-aa-cja/upgrade-to-cja/cja-upgrade-recommendations#upgrade-process) |
| Aggiornamento della riga “Nessun valore” nelle dimensioni numeriche | Per le dimensioni numeriche, questo aggiornamento consente di utilizzare l’elemento dimensionale “Nessun valore” in un segmento ed eseguire un raggruppamento in un rapporto per la riga “Nessun valore”. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-dataviews/component-settings/no-value-options#numeric) |
| Media Collection: aggiornamenti del connettore di origine di Adobe per il nuovo XDM per Media Reporting | Il connettore di origine di Analytics mappa automaticamente i dati di contenuti multimediali in streaming in Adobe Analytics agli stessi campi utilizzati da Web SDK. Precedentemente, i dati erano mappati sia sulle vecchie che sulle nuove posizioni, ma solo la nuova posizione verrà utilizzata in futuro. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| **Febbraio 2025** |  |
| Media Collection: aggiornamenti del connettore di origine di Adobe per il nuovo XDM per Media Reporting | Il connettore di origine di Analytics automaticamente [mappa i dati multimediali in streaming in Adobe Analytics](https://experienceleague.adobe.com/it/docs/analytics/implementation/aep-edge/xdm-var-mapping?lang=en) agli stessi campi utilizzati da Web SDK. Precedentemente, i dati erano mappati sia sulle vecchie che sulle nuove posizioni, ma solo la nuova posizione verrà utilizzata in futuro. |
| Estensione BI - supporto esteso | L’estensione BI di Customer Journey Analytics ora supporta [Looker, Jupyter Notebook e R Studio](/help/use-cases/data-views/bi-extension-usecases.md). |
| **Gennaio 2025** |  |
| Esperienza di utilizzo connessioni aggiornata | La scheda [Uso](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-connections/manage-connections?lang=en#connections-usage) in Connessione fornisce ora visualizzazioni migliorate per questi tipi di righe segnalabili: dati di base, acquisiti e storici. Puoi anche visualizzare e suddividere i dati di utilizzo per connessione, set di dati, sandbox o tag. |
| Metriche di utilizzo | È stata aggiornata la documentazione sull’interfaccia migliorata delle [metriche di utilizzo](/help/connections/manage-connections.md#usage). |
| Utilizzo del prodotto | [Utilizzo del prodotto](https://experienceleague.adobe.com/it/docs/analytics-platform/using/tools/product-usage/usage-overview) mostra come la tua organizzazione utilizza Customer Journey Analytics. |
| Analisi guidata | È stata aggiornata la documentazione con la disponibilità di [Analisi guidata](/help/guided-analysis/overview.md) dall’interno di Analisi guidata. |
| Documentazione sull’utilizzo dei modelli personalizzati di Customer Journey Analytics nella pagina Rapporti di Journey Optimizer | Ora puoi personalizzare la nuova interfaccia di reporting in Adobe Journey Optimizer [creando o modificando un modello in Customer Journey Analytics](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=it), quindi salvando il modello da utilizzare nella pagina Rapporti in Journey Optimizer. In precedenza, non era possibile personalizzare la nuova interfaccia di reporting in Adobe Journey Optimizer. |
| Modelli in Analysis Workspace | In Customer Journey Analytics sono ora disponibili [modelli predefiniti](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/templates/use-templates) e [modelli aziendali](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/templates/create-templates). |
| Didascalie intelligenti v2 | Le [didascalie intelligenti](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions?lang=en) sono ora supportate nelle seguenti visualizzazioni: Multilinea, Barra, Barra orizzontale, Anello, Area, Flusso e Fallout. Puoi scegliere di mostrare tutte le didascalie intelligenti contemporaneamente in una visualizzazione espansa oppure mostrare le didascalie intelligenti una alla volta. |

## 2024

| Funzione | Descrizione |
| --- | --- |
| **Novembre 2024** | |
| Casi d’uso dell’estensione BI | Documentazione di diversi [casi d’uso dell’estensione BI](/help/use-cases/data-views/bi-extension-usecases.md) per strumenti BI come Power BI Desktop e Tableau Desktop. |
| Richieste di unione e privacy | È stato aggiunto un avviso sulle [modifiche imminenti nel processo di annullamento dell’unione](/help/stitching/faq.md#frequently-asked-questions) che sono il risultato di richieste di privacy. |
| **Ottobre 2024** | |
| Visualizzazione dell’area di lavoro del percorso | [Area di lavoro del percorso](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas?lang=it) è una visualizzazione in Analysis Workspace che consente di analizzare il modo in cui le persone proseguono o abbandonano un percorso definito. |
| Trasferimento risorse | Consente di [trasferire la proprietà](https://experienceleague.adobe.com/it/docs/analytics-platform/using/tools/asset-transfer/transfer-assets) di componenti quali progetti, segmenti e metriche calcolate ad altri utenti in modo da garantire la continuità e l’accesso appropriato. |
| Interfaccia di utilizzo migliorata | È stato aggiornato l’articolo sull’interfaccia migliorata per mostrare [l’utilizzo di righe acquisite e segnalabili su tutte le connessioni](/help/connections/manage-connections.md#usage) |
| Dispositivi condivisi | È stato aggiunto un [articolo su un caso d’uso](/help/use-cases/stitching/shared-devices.md) che fornisce il contesto sui dispositivi condivisi, su come gestire e mitigare i dati provenienti dai dispositivi condivisi utilizzando l’unione e su come comprendere l’esposizione dei dispositivi condivisi nei dati utilizzando Query Service. |
| Nuove informazioni sui fattori di richiesta nelle prestazioni di Analysis Workspace | Una nuova sezione [Fattori di richiesta](/help/technotes/optimizing-performance.md#request-factors) nell’articolo [Ottimizzare le prestazioni di Analysis Workspace](/help/technotes/optimizing-performance.md) spiega come vengono elaborate le richieste e i vari fattori che influenzano i tempi di elaborazione. |
| Workspace e componenti | È stata aggiornata la documentazione sui progetti Analysis Workspace (progetti, visualizzazioni e pannelli) e i componenti (annotazioni, dimensioni, metriche (calcolate), segmenti, intervalli di date, avvisi, progetti pianificati e tipi di pubblico). |
| Analisi guidata | È stata aggiornata la documentazione con la disponibilità di [Analisi guidata](/help/guided-analysis/overview.md) dall’interno di Analysis Workspace. |
| Documentazione del pubblico aggiornata | Durante la [creazione di un pubblico](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-components/audiences/publish?lang=it) da una visualizzazione in Analysis Workspace, i segmenti del pannello e della colonna sono ora inclusi come criteri aggiuntivi. |
| **Settembre 2024** | |
| Aggiornamento dati di riepilogo | Sono stati aggiornati gli articoli di dati di riepilogo con informazioni su come utilizzare correttamente [dati di ricerca](/help/data-views/summary-data.md#lookup-data) durante la generazione di rapporti sui dati di riepilogo. |
| Aggiornamento dell’estensione BI | È stata aggiunta la sezione [valori predefiniti e limiti](/help/data-views/bi-extension.md#defaults-and-limitations) alla documentazione dell’estensione BI. |
| Avvisi | È stata aggiunta la documentazione per la funzionalità [Avvisi](/help/components/c-intelligent-alerts/intelligent-alerts.md), ora disponibile in Customer Journey Analytics. |
| Informazioni aggiuntive nella colonna “Utilizzato in” in Gestione metriche calcolate e Gestione segmenti | La colonna “Utilizzato in” in [Gestione metriche calcolate](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager?lang=it) e [Gestione segmenti](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-components/cja-filters/manage-filters?lang=it) contiene le seguenti nuove aree di reporting: Report Builder e componenti ad hoc |
| **Agosto 2024** | |
| Un esempio di progetto B2B | È stato aggiunto un [caso d’uso](/help/use-cases/b2b/example.md) che documenta come impostare, configurare e creare rapporti sui dati B2B a livello di profilo (persona) in Customer Journey Analytics, utilizzando la nuova funzionalità per [trasformare i set di dati per ricerche B2B](/help/connections/transform-datasets-b2b-lookups.md). |
| Sono stati aggiornati i casi d’uso per l’esportazione dei dati | Sono stati aggiunti esempi di query più dettagliati a [Query Service (Data Distiller) ed esporta set di dati](/help/use-cases/data-export/queryservice-export-datasets.md) per illustrare come applicare correttamente l&#39;attribuzione tra le sessioni utilizzando un intervallo di lookback. |
| Dati di riepilogo | È stata aggiunta la documentazione su [dati di riepilogo](/help/data-views/summary-data.md), [impostazioni dei componenti del gruppo di dati di riepilogo](/help/data-views/component-settings/summary-data-group.md) e un [caso di utilizzo dei dati di riepilogo](/help/use-cases/data-views/summary-data.md). |
| **Luglio 2024** | |
| Sono state aggiunte informazioni sulle metriche calcolate rapide | Sono state aggiornate le informazioni in [Metriche](/help/components/apply-create-metrics.md) per chiarire la differenza tra [metriche calcolate create nel generatore di metriche calcolate](/help/components/apply-create-metrics.md#create-calculated-metrics-for-all-projects) e [quelle create come metriche calcolate rapide all’interno di un singolo progetto](/help/components/apply-create-metrics.md#create-calculated-metrics-for-a-single-project). Sono stati aggiunti anche ulteriori dettagli su come creare metriche calcolate rapide.<p>Le metriche calcolate create nel generatore di metriche calcolate sono disponibili nell’elenco dei componenti e possono essere applicate ai progetti in tutta l’organizzazione, mentre le metriche calcolate create come metriche calcolate rapide sono disponibili solo all’interno del progetto in cui sono state create.</p><p>Sono state aggiornate anche le informazioni in [Crea metriche](/help/components/calc-metrics/cm-workflow/cm-build-metrics.md) per fornire chiarimenti simili.</p> |
| Funzione di deduplica dei campi derivati | È stata aggiunta la documentazione sulla funzione [deduplica](/help/data-views/derived-fields/derived-fields.md#deduplicate) dei campi derivati. |
| Messaggi di errore comuni aggiornati | Effettuati aggiornamenti minori ai [messaggi di errore comuni](/help/analysis-workspace/workspace-faq/error-messages.md). |
| **Giugno 2024** | |
| Nome del prodotto aggiornato che fa riferimento alle funzioni streaming media | Le istanze di “Media Analytics” e “Streaming Media” sono state sostituite con il nome “Componente aggiuntivo Streaming Media Collection” quando si fa riferimento all’insieme di funzioni streaming media che raccolgono dati per contenuti multimediali in streaming e li presentano in Analysis Workspace. <p>Questi aggiornamenti sono disponibili all’interno della documentazione di Customer Journey Analytics e anche nella [Documentazione di Streaming Media Collection](https://experienceleague.adobe.com/it/docs/media-analytics/using/media-overview).</p> |
| Unione delle identità basata su grafo | È stata aggiornata e ristrutturata la [documentazione relativa all’unione](/help/stitching/overview.md) con l’introduzione dell’unione basata su grafico. |
| Assistente IA | È stata aggiunta la [documentazione](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-overview/cja-b2c-overview/ai-assistant) sull&#39;Assistente IA per Customer Journey Analytics. |
| Trasformare i set di dati per le ricerche B2B | È stata aggiunta la documentazione su come supportare [ricerche basate su persone sui dati B2B](/help/connections//transform-datasets-b2b-lookups.md) (inclusi account, opportunità, elenchi di marketing e campagne) utilizzando la trasformazione dei set di dati di ricerca B2B. |
| Funzioni di campo derivate e modelli di funzione | È stata aggiunta la documentazione sulle funzioni aggiuntive dei campi derivati ([Matematica](/help/data-views/derived-fields/derived-fields.md#math), [Successiva o Precedente](/help/data-views/derived-fields/derived-fields.md#next-or-previous) e [Riepiloga](/help/data-views/derived-fields/derived-fields.md#summarize)) e sui [modelli di funzione](/help/data-views/derived-fields/derived-fields.md#function-templates). |
| **Maggio 2024** | |
| Integrazione di Target | È stato aggiunto [un articolo alla sezione sull’integrazione di Adobe](/help/integrations/at.md) su come integrare Target in Customer Journey Analytics. |
| Informazioni richieste durante l’esportazione dei rapporti di Customer Journey Analytics in Google Cloud Platform quando si utilizzano vincoli del criterio dell’organizzazione | È stato aggiunto l’ID organizzazione di Google Cloud Platform di proprietà di Adobe alla documentazione [Configurare le posizioni di esportazione cloud](/help/components/exports/cloud-export-locations.md) per esportare i rapporti di Customer Journey Analytics in Google Cloud Platform. <p>Queste informazioni sono necessarie solo per le organizzazioni che utilizzano i [vincoli del criterio diell’organizzazione](https://cloud.google.com/storage/docs/org-policy-constraints?hl=it) in Google Cloud Platform.</p> |
| Documentazione su come aggiungere componenti ai progetti | Sono state aggiunte informazioni generali su come [aggiungere i vari tipi di componenti ai progetti in Analysis Workspace](/help/components/use-components-in-workspace.md). |
| Casi d’uso per l’esportazione di dati | Set di nuovi articoli che descrivono i [casi d’uso per l’esportazione dei dati](/help/use-cases/data-export/overview.md) e come utilizzare le funzionalità di Experience Platform e Customer Journey Analytics per implementarli |
| Nuova documentazione per l’aggiornamento da Adobe Analytics a Customer Journey Analytics | Per le organizzazioni che eseguono l’aggiornamento da Adobe Analytics a Customer Journey Analytics, esistono diverse opzioni e molte considerazioni da tenere a mente, a seconda dell’implementazione Adobe Analytics corrente e degli obiettivi a lungo termine dell’organizzazione.<p>Sono ora disponibili nuove risorse di documentazione per aiutarti a comprendere meglio:</p><ul><li>I vari percorsi di aggiornamento esistenti</li><li>Quali percorsi di aggiornamento sono disponibili in base all’implementazione Adobe Analytics corrente dell’organizzazione</li><li>Vantaggi e svantaggi di ciascun percorso di aggiornamento</li><li>Linee guida dettagliate per ogni percorso di aggiornamento</li><li>Considerazioni per la gestione dei dati storici</li><li>E altro ancora!</li></ul><p>[Introduzione all’aggiornamento a Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md).</p> |
| È stata aggiornata la documentazione sugli intervalli di date personalizzati | Sono state aggiornate le schermate e le procedure relative agli [intervalli di date di esempio](/help/components/date-ranges/custom-date-ranges.md) per adattarle alle caratteristiche e alla progettazione attuali del prodotto. |
| Informazioni generali sulle dimensioni | Sono state aggiunte informazioni sulle [dimensioni](/help/components/dimensions/overview.md). |
| Esempi di connettori di origine | Sono stati aggiunti esempi di connettori di origine disponibili quando si descrive come [utilizzare un connettore di origine](/help/data-ingestion/sources.md#use-a-source-connector) per l&#39;acquisizione dei dati. |
| **Aprile 2024** | |
| Previsione delle tecniche statistiche | Aggiunto articolo che descrive le [tecniche statistiche utilizzate nel servizio di previsione](../analysis-workspace/c-forecast/statistics-forecasting.md). |
| Sono state aggiunte informazioni sulla raccomandazione dell’esportazione di tabelle complete per dimensioni ad alta cardinalità | È stato aggiunto un punto elenco nelle [Best practice per le dimensioni ad alta cardinalità](/help/components/dimensions/high-cardinality.md) per consigliare l&#39;utilizzo di esportazione di tabelle complete per le dimensioni ad alta cardinalità. |
| È stata aggiunta la documentazione sulle didascalie intelligenti nelle scorecard per dispositivi mobili | Le [didascalie intelligenti](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-dashboards/manage-scorecard#captions) possono aiutare a comprendere meglio i propri dati senza l’aiuto degli analisti. |
| Nuova documentazione relativa alle funzioni di Adobe Product Analytics | <ul><li>[Matrice di funzioni](/help/guided-analysis/types/funnel.md)</li><li>[Conservazione](/help/guided-analysis/types/retention.md) avanzata</li><li>[Informazioni avanzate nel funnel](/help/guided-analysis/types/funnel.md)</li><li>Confrontare gli eventi all’interno di un singolo passaggio funnel</li></ul> |
| **Marzo 2024** | |
| Le informazioni di utilizzo relative alla colonna “Utilizzato in” sono disponibili solo a partire da settembre 2023. | È stato chiarito che le informazioni sull’utilizzo relative alla colonna **Utilizzato in** sulla [pagina di destinazione progetti](/help/getting-started/landing.md) risale solo a settembre 2023. |
| È stata aggiunta la documentazione sul miglioramento delle autorizzazioni per i componenti di Workspace di solo progetto | Se condividi un progetto con altri utenti, questi ultimi possono modificare i [segmenti rapidi](/help/components/segments/seg-quick.md) e altri componenti per soli progetti incorporati nel progetto condiviso. |
| **Febbraio 2024** | |
| Aggiornamenti alla documentazione sulla condivisione del progetto | Sono state aggiunte informazioni su come [visualizzare i progetti condivisi con te](/help/analysis-workspace/curate-share/share-projects.md#view-projects-shared-with-you).<p>Sono state inoltre semplificate le informazioni sulla [condivisione di singoli o più progetti](/help/analysis-workspace/curate-share/share-projects.md#share-a-specific-project-role).</p> |
| Sono stati aggiunti i requisiti di autorizzazione per il caricamento di file in Azure SAS e Azure RBAC durante la configurazione delle posizioni di esportazione cloud | Sono stati aggiunti requisiti di autorizzazione esatti per il caricamento di file in Azure SAS e Azure RBAC durante la [configurazione degli account di esportazione cloud](/help/components/exports/cloud-export-accounts.md) e [durante la configurazione delle posizioni di esportazione cloud](/help/components/exports/cloud-export-locations.md). |
| Sono stati aggiunti i requisiti di autorizzazione per il caricamento di file nei bucket ARN per ruolo Amazon S3 e GCP durante la configurazione delle posizioni di esportazione cloud | Sono stati aggiunti requisiti di autorizzazione esatti per il caricamento di file nei bucket ARN per ruolo Amazon S3 e piattaforma Google Cloud durante [la configurazione delle posizioni di esportazione cloud](/help/components/exports/cloud-export-locations.md). |
| È stato chiarito che gli amministratori di prodotto hanno sempre accesso all’esportazione di tabelle complete | Sono state apportate le seguenti modifiche per chiarire che gli utenti a cui è assegnato il ruolo di amministratore prodotto hanno accesso all’esportazione di tabelle complete da Analysis Workspace per impostazione predefinita: <ul><li>È stato aggiunto un nuovo punto elenco alle [autorizzazioni predefinite dell’amministratore di prodotto](/help/technotes/access-control.md#product-admin-default-permissions).</li><li>È stata aggiunta una nota in [requisiti minimi per l’esportazione di tabelle complete nel cloud](/help/analysis-workspace/export/export-cloud.md#minimum-requirements).</li></ul> |
| È stato chiarito che i segmenti vengono ricreati durante la migrazione dei componenti da Adobe Analytics | Nella [Guida utente per gli utilizzatori di Adobe Analytics](/help/getting-started/aa-to-cja-user.md), è stato chiarito che i segmenti vengono ricreati automaticamente in Adobe Analytics come parte del processo di migrazione dei componenti e non è necessario ricrearli manualmente. |
| Dettagli record ignorati | È stata aggiunta la documentazione sulla funzionalità dei dettagli dei record ignorati in Connessioni. Per ulteriori informazioni, consulta [Dettagli connessione](../connections/manage-connections.md#connection-details). |
| **Gennaio 2024** | |
| Previsione | È stata aggiunta la documentazione sulla [previsione](../analysis-workspace/c-forecast/forecasting.md), la nuova funzione di Analysis Workspace che consente di prevedere una metrica standard o calcolata con qualsiasi granularità temporale supportata (oraria, giornaliera, settimanale, mensile e annuale) per tabella a forma libera e grafici a linee. |
| È stata aggiornata la documentazione per l’aggiunta di account e posizioni durante l’esportazione di tabelle complete | È stata aggiornata la documentazione per riflettere aggiornamenti minori dell’interfaccia durante la configurazione di un nuovo account o posizione durante l’[esportazione di tabelle complete da Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables-from-analysis-workspace).<p>Una nuova opzione [!UICONTROL **Aggiungi account**] è ora disponibile nel menu a discesa [!UICONTROL **Account**]. L’opzione [!UICONTROL **Aggiungi posizione**] precedentemente disponibile come pulsante accanto al menu a discesa [!UICONTROL **Nome posizione**] è ora disponibile nel menu stesso. |
| Nuove informazioni sulla migrazione di componenti durante la migrazione da Adobe Analytics | Sono state aggiunte informazioni all’[Evoluzione da Adobe Analytics](/help/getting-started/aa-to-cja.md) che fa riferimento alle nuove funzionalità di [migrazione dei componenti](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/component-migration/prepare-component-migration.html?lang=it) documentate nella Guida per l’amministratore di Adobe Analytics. |
| È stato chiarito che alcune informazioni sono disponibili solo per gli amministratori | Sono state aggiunte informazioni che indicano che le colonne “Ultimo utilizzo” e “Utilizzato in” descritte in [Gestione metriche calcolate](/help/components/calc-metrics/cm-workflow/cm-manager.md) e [Gestione segmenti](/help/components/segments/seg-manage.md) sono disponibili solo per gli amministratori di sistema. |
| Autorizzazioni necessarie per l’esportazione di set di dati | Sono state aggiunte informazioni che spiegano le [autorizzazioni richieste](/help/technotes/access-control.md) per esportare i set di dati nelle destinazioni cloud. |
| Gestire le connessioni | È stato aggiornato l&#39;articolo [Gestire le connessioni](../connections/manage-connections.md), in base al feedback ricevuto dai clienti. |
| Campi derivati | È stato aggiunto un riepilogo delle [limitazioni](/help/data-views/derived-fields/derived-fields.md#limitations) della funzione e una spiegazione su come determinare il numero di [operatori](/help/data-views/derived-fields/derived-fields.md#operators) utilizzati in una funzione. |

{style="table-layout:auto"}


## 2023

| Funzione | Descrizione |
| --- | --- |
| **Dicembre 2023** | |
| Data center | È stato aggiunto un articolo sulle [posizioni di hosting](../technotes/data-centers.md) in Customer Journey Analytics. |
| Guardrail | È stato aggiunto un articolo in cui sono elencati i [guardrail](../technotes/guardrails.md) di Customer Journey Analytics. |
| Aggiornamenti su conversione valuta | È stata chiarita la documentazione su come [configurare la conversione della valuta](/help/data-views/component-settings/format.md). |
| Aggiornamenti alla documentazione di Rilevamento delle anomalie | La documentazione su Rilevamento delle anomalie si trovava precedentemente in una sezione relativa a Virtual Analyst. Sono state apportate le seguenti modifiche: <ul><li>Il termine Virtual Analyst è stato rimosso dalla documentazione.</li><li>La sezione relativa alla funzione [Rilevamento delle anomalie](/help/analysis-workspace/c-anomaly-detection/anomaly-detection.md) è stata spostata direttamente nella sezione Analysis Workspace.</li></ul> |
| **Ottobre 2023** | |
| Utilizzo di un campo derivato per l’impostazione di obiettivi/target | È stato aggiunto un articolo su un [caso d’uso](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md) che illustra come utilizzare i campi derivati per impostare obiettivi o target e generare rapporti su di essi. |
| Esportare tabelle complete nel cloud | È stata aggiunta la documentazione sull’esportazione di tabelle complete con milioni di righe Workspace nelle destinazioni cloud. <p>L’esportazione di tabelle complete offre la consegna singola o pianificata di tabelle di dati progettate in Workspace con supporto fino a cinque raggruppamenti, cinque metriche, segmenti e metriche calcolate, il tutto in una tabella concatenata. È l’evoluzione dei rapporti Data Warehouse in Adobe Analytics, con molte nuove funzioni, spesso richieste, che oggi non sono disponibili in Data Warehouse.</p><p>Per ulteriori informazioni, consulta [Esportare rapporti di Customer Journey Analytics nel cloud](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/export-cloud.html?lang=it). |
| Reporting Activity Manager | È stata aggiunta la documentazione per Reporting Activity Manager. <p>Reporting Activity Manager ti consente di visualizzare la capacità di reporting per ogni connessione della tua organizzazione. Offre agli amministratori una visibilità dettagliata sul consumo di reporting al fine di diagnosticare e risolvere facilmente i problemi di capacità durante i periodi in cui si verificano picchi di reporting.</p> <p>Sono stati aggiunti i seguenti nuovi articoli:<ul><li>[Panoramica di Reporting Activity Manager](/help/reporting-activity-manager/reporting-activity-overview.md)</li><li>[Visualizzare le attività di reporting in Reporting Activity Manager](/help/reporting-activity-manager/reporting-activity.md)</li><li>[Annullare le richieste in Reporting Activity Manager](/help/reporting-activity-manager/reporting-activity-cancel-requests.md)</ul> |
| Nuove colonne nelle pagine di gestione | Sono state documentate nuove colonne ora disponibili in [Gestione metriche calcolate](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager.html?lang=it) e [Gestione segmenti](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-filters/manage-filters.html?lang=it). |
| Confronto con Adobe Analytics | È stata aggiunta una [pagina di panoramica](../getting-started/aa-vs-cja/overview.md) come introduzione al confronto e alla comprensione delle differenze tra Customer Journey Analytics e Adobe Analytics. |
| Funzionalità aggiuntive dei campi derivati | È stata aggiornata la documentazione per la nuova funzione [`Lookup`](/help/data-views/derived-fields/derived-fields.md#lookup). |
| **Settembre 2023** | |
| Struttura di articoli aggiornata per il pannello Tempo trascorso su contenuti multimediali | È stata rimossa la cartella Tempo trascorso su contenuti multimediali, che è stata combinata in un unico articolo: [Pannello Tempo trascorso su contenuti multimediali](/help/analysis-workspace/c-panels/media-playback-time-spent.md). <p>Questa modifica è più in linea con la documentazione relativa ad altri pannelli.</p> |
| Funzionalità aggiuntive dei campi derivati | È stata aggiornata la documentazione per le nuove funzioni [`Lowercase`](/help/data-views/derived-fields/derived-fields.md#lowercase) e [`Trim`](/help/data-views/derived-fields/derived-fields.md#trim) e per le ulteriori funzionalità CSV aggiunte alla funzione [`Classify`](/help/data-views/derived-fields/derived-fields.md#classify). |
| Raccolta di dati per area geografica | Sono state aggiornate le [Domande frequenti](../getting-started/cja-faq.md#12-regional-data-collection) con informazioni sulla raccolta dati regionali quando si utilizza Customer Journey Analytics. |
| **Agosto 2023** | |
| Pannello Tempo trascorso su contenuti multimediali | Il contenuto sul  [pannello Tempo trascorso su contenuti multimediali](/help/analysis-workspace/c-panels/media-playback-time-spent.md) è stato aggiornato al fine di migliorarne la leggibilità. |
| Miglioramenti a Report Builder | È stato aggiornato il contenuto di [Pianificare le cartelle di lavoro](/help/report-builder/schedule-reportbuilder.md) che ora fornisce informazioni per il download delle attività pianificate. È stato aggiornato il contenuto di [Creare un blocco di dati](/help/report-builder/create-a-data-block.md) che ora fornisce informazioni sull’utilizzo della data di inizio come dimensione. |
| Contenuti spostati riguardanti la gestione di progetti pianificati | È stato creato un nuovo articolo nella Guida ai componenti di Analytics denominato [Progetti pianificati](/help/components/scheduled-projects-manager.md). Questo contenuto si trovava in precedenza nell’articolo [Pianificare i progetti](/help/analysis-workspace/export/t-schedule-report.md) nella Guida agli strumenti di Analytics. |
| Supporto delle funzioni di Adobe Customer Journey Analytics | Sono state aggiunte ulteriori informazioni nella tabella *Supportato in un nuovo modo* sulle funzionalità di sessionizzazione in Customer Journey Analytics rispetto ad Adobe Analytics. [Ulteriori informazioni](../getting-started/aa-vs-cja/cja-aa.md#supported-in-a-new-way) |
| Evoluzione da Adobe Analytics | Aggiornamento della sezione *(Ri-)Classificazione dei canali di marketing* con un riferimento al modello di funzione Campi derivati nei canali di marketing. [Ulteriori informazioni](../getting-started/aa-to-cja.md#3-reconfigure-your-marketing-channels) |
| Guide rapide all’acquisizione dei dati per applicazioni mobili e altre piattaforme | Sono state aggiunte ulteriori guide introduttive sull’acquisizione dei dati che descrivono come acquisire e utilizzare in Customer Journey Analytics i dati provenienti da applicazioni mobili o altre piattaforme (come applicazioni desktop, giochi su console, applicazioni su set top box e dispositivi IoT). [Ulteriori informazioni](../data-ingestion/data-ingestion.md) |
| **Luglio 2023** | |
| Impostazioni di sessione | È stato aggiunto un argomento per questa impostazione di visualizzazione dati. [Ulteriori informazioni](/help/data-views/session-settings.md) |
| Adobe Product Analytics | Adobe Product Analytics è un nuovo modo di interagire con dati e approfondimenti cross-channel in Customer Journey Analytics. Queste nuove funzionalità consentono ai team di prodotto di gestire in autonomia dati e approfondimenti sulla loro esperienza di prodotto attraverso flussi di lavoro di [analisi guidati](/help/guided-analysis/overview.md). |
| Campi derivati | Un [campo derivato](/help/data-views/derived-fields/derived-fields.md) consente di definire al volo manipolazioni (spesso complesse) dei dati tramite un generatore di regole personalizzabile. |
| Supporto esteso della ricerca ai dati di profilo e di ricerca | Consente di aggiungere set di dati come ricerche di campi all’interno di set di dati di profilo o di ricerca. In precedenza erano supportati solo i set di dati evento. [Ulteriori informazioni](/help/connections/create-connection.md) |
| Miglioramenti a Report Builder | <ul><li>[Filtro per più blocchi di dati da cella](/help/report-builder/select-data-view.md)</li><li>[Mostra e nascondi le intestazioni di riga e colonna](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/create-a-data-block.html?lang=it#build-the-data-block)</li></ul> |
| Ricerche geografiche tramite Edge Network | [Impostazioni dello stream di dati](https://experienceleague.adobe.com/docs/experience-platform/edge/datastreams/configure.html?lang=it) come servizio di ricerca geografica che fornisce dati geografici unificati. |
| **Giugno 2023** | |
| Analisi e unione cross-channel | In previsione delle modifiche imminenti per abilitare l’unione e per chiarire ulteriormente come l’analisi cross-channel può essere migliorata utilizzando l’unione, la documentazione relativa alla funzionalità di analisi cross-channel viene modificata per fare riferimento all’[analisi cross-channel](../use-cases/cross-channel/cross-channel.md) come funzionalità e caso d’uso di Customer Journey Analytics e all’[Unione](../stitching/overview.md) come funzionalità importante per eseguire questa operazione. |
| Accesso di Power BI e Tableau alle visualizzazioni dati di Customer Journey Analytics | L’estensione BI di Customer Journey Analytics consente l’accesso SQL alle visualizzazioni dati definite in Customer Journey Analytics. [Ulteriori informazioni](/help/data-views/bi-extension.md) |
| Visualizzazioni dati di Adobe Journey Optimizer | Gli amministratori di Customer Journey Analytics hanno accesso ad alcune visualizzazioni di dati aggiuntive in Customer Journey Analytics, denominate “Visualizzazione dati AJO (nome-sandbox)”. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/journey-optimizer/using/reporting/channel-report/reporting-configuration). |
| Conversione valuta | È stata aggiornata la documentazione di supporto alla [conversione valuta](../data-views/component-settings/format.md#currency). |
| Aggiornamenti delle metriche calcolate | Sono stati apportati i seguenti aggiornamenti alla documentazione sulle metriche calcolate per allinearla alle attuali funzionalità di Customer Journey Analytics: <ul><li>È stato aggiornato l’elenco di [metriche calcolate predefinite](/help/components/calc-metrics/default-calcmetrics.md) disponibile in Customer Journey Analytics</li><li>Schermate e procedure sono state aggiornate in vari articoli sulle metriche calcolate </li></ul> |
| **Maggio 2023** | |
| Documentazione di Deep Linking (app mobile) | Consente agli utenti di inviare collegamenti alle scorecard che li porteranno direttamente al progetto della scorecard nell’app. [Ulteriori informazioni](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=it#share-scorecards-using-a-shareable-link) |
| Documento su “Seleziona visualizzazione dati dalla cella” in Report Builder | Questa funzione consente agli utenti di selezionare la visualizzazione dati per un blocco di dati da una cella. [Ulteriori informazioni](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/select-data-view.html?lang=it) |
| Documentazione della schermata Home aggiornata per l’app delle dashboard di Analytics (app mobile) | La nuova schermata Home aggiornata consente di visualizzare tutte le scorecard in un unico elenco consolidato. [Ulteriori informazioni](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/executive.html?lang=it#use-dashboards) |
| Aggiornamento dell’ottimizzazione | È stato aggiornato l’articolo su [Ottimizzazione delle prestazioni di Customer Journey Analytics](/help/technotes/optimizing-performance.md) |
| Panoramica di Analysis Workspace | È stata aggiornata la [panoramica di Analysis Workspace](/help/analysis-workspace/home.md), che ora include informazioni generali di panoramica e collegamenti ai contenuti pertinenti. |
| Creare progetti | È stato pubblicato un nuovo articolo che spiega in dettaglio come [Creare progetti](/help/analysis-workspace/build-workspace-project/create-projects.md) in Analysis Workspace. |
| Ordinare i componenti nella barra a sinistra | Sono state aggiunte informazioni sull’ordinamento dell’elenco dei componenti nella barra a sinistra.Consulta la sezione “Ricerca, filtro e ordinamento dell’elenco dei componenti” in [Panoramica sui componenti](/help/components/overview.md). |
| Eliminare righe contenenti dimensioni dinamiche da una tabella a forma libera | Sono state aggiunte informazioni su come eliminare rapidamente righe specifiche contenenti dimensioni dinamiche utilizzando l’icona x. Consulta la sezione “Escludere rapidamente righe specifiche da una tabella” in [Filtrare e ordinare le tabelle](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md). |
| Pulsante per aggiungere una visualizzazione all’interno di un pannello | Sono state aggiunte informazioni su un nuovo pulsante nella parte inferiore di ciascun pannello in Analysis Workspace che consente di aggiungere rapidamente una visualizzazione. Consulta la sezione “Aggiungere visualizzazioni a un pannello” in [Panoramica delle visualizzazioni](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md). |
| Documentazione delle didascalie intelligenti | Arricchisci la presentazione dei dati fornendo agli utenti [riepiloghi in linguaggio naturale](/help/analysis-workspace/visualizations/intelligent-captions.md) nella visualizzazione Linee. |
| Campi derivati | È stata aggiunta la documentazione per la funzionalità di [campi derivati](../data-views/derived-fields/derived-fields.md). |
| **Aprile 2023** |  |
| Video sull’utilizzo dei segmenti come dimensioni | È stato aggiornato il video sull’utilizzo dei segmenti come dimensioni. <p>Il collegamento al video è disponibile dalla pagina [Creare i segmenti](/help/components/segments/seg-create.md).</p> <p>Di seguito è riportato un collegamento diretto al video: [Utilizzare i segmenti come dimensioni in Analysis Workspace](https://experienceleague.adobe.com/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions.html?lang=it).</p> |
| Documentazione sui segmenti | È stato aggiunto un articolo sull’utilizzo del [Generatore di segmenti](/help/components/segments/seg-builder.md). <p>Documentazione semplificata in [Creare i segmenti](/help/components/segments/seg-create.md) e [Panoramica sulla segmentazione](/help/components/segments/seg-overview.md).</p> |
| Aggiornamento della documentazione del pannello Sperimentazione | È stata aggiunta una sezione sull’[interpretazione di dimensioni non randomizzate](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/experimentation.html?lang=it#non-randomized). |
| Segmenti di progetto (segmenti ad hoc e rapidi) | Documentazione semplificata sui segmenti di progetto e rimozione di informazioni duplicate. I passaggi per la creazione di segmenti ad hoc sono ora combinati con quelli per la [creazione di segmenti rapidi](/help/components/segments/seg-quick.md). |
| **Marzo 2023** | |
| Integrare i dati di gestione delle decisioni | È stato aggiunto del contenuto che spiega come [integrare i dati di gestione delle decisioni di Adobe Journey Optimizer in Customer Journey Analytics](/help/integrations/ajo-od.md). |
| Presentare i dati nelle scorecard per dispositivi mobili | Una [presentazione di dati](/help/mobile-app/create-scorecard.md#create-data-stories) è una raccolta di punti dati di supporto, contesto aziendale e metriche correlate basata su un tema o una metrica centrale. |
| Supporto delle funzioni aggiornato | Sono state aggiornate le [funzionalità supportate da Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md) in una tabella delle funzionalità disponibile in Customer Journey Analytics ma non disponibili o supportata in AA. |
| Metriche calcolate predefinite | Sono stati aggiunti contenuti che spiegano le [metriche calcolate predefinite fornite da Adobe](/help/components/calc-metrics/default-calcmetrics.md). |
| Dizionario dati | <p>È stata aggiunta nuova documentazione per il dizionario dati, tra cui [Panoramica](/help/components/data-dictionary/data-dictionary-overview.md), [Visualizzazione](/help/components/data-dictionary/view-data-dictionary.md), [Modifica](/help/components/data-dictionary/edit-entries-data-dictionary.md) e [Monitoraggio](/help/components/data-dictionary/monitor-data-dictionary-health.md) relativi al dizionario dati.</p><p>Le informazioni della sezione [Aggiunta di descrizioni dei componenti](/help/components/add-component-descriptions.md) sono state aggiornate per tenere conto della funzionalità Dizionario dati.</p> |
| Condivisione dei collegamenti per i progetti (accesso non richiesto) | <p>È stata aggiornata la documentazione esistente per spiegare come condividere un collegamento di sola lettura di un progetto con persone che non hanno accesso ad Analysis Workspace.</p> <p>La documentazione utente aggiornata include [Condividere progetti](/help/analysis-workspace/curate-share/share-projects.md) e [Creare collegamenti condivisibili](/help/analysis-workspace/curate-share/shareable-links.md).</p> <p>Nella sezione [Preferenze](/help/analysis-workspace/user-preferences.md) sono state aggiunte le opzioni per gli amministratori.</p> |
| **Febbraio 2023** | |
| Confronto tra Customer Journey Analytics e soluzioni BI | Nuovo documento su un [confronto](../getting-started/cja-vs-bi.md) di Customer Journey Analytics rispetto alle soluzioni BI tipiche. |
| Aggiornamento della documentazione sul pubblico | Nuova sezione sulle [considerazioni sulla latenza](https://experienceleague.adobe.com/it/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=it#latency). |
| Aggiornamento della documentazione sul pubblico | Dopo aver creato un pubblico, Adobe crea un [segmento Experience Platform in streaming per ogni nuovo pubblico Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=it#after-audience-created). |
| Calendario e intervalli di date in Workspace | Contenuto aggiornato per descrivere intervalli di date relativi, aggiornamenti del calcolo delle formule e modifiche all’interfaccia utente degli elementi calendario. Vedi [Informazioni sugli intervalli di date relativi al pannello](/help/components/date-ranges/overview.md#custom-date-ranges). |
| Scorecard per dispositivi mobili | Nuova sezione della documentazione per descrivere come mostrare e nascondere gli intervalli di date di confronto. Consulta [Mostrare intervalli date di confronto](/help/mobile-app/create-scorecard.md#show-comparison-dates) in Customer Journey Analytics. |
| **Gennaio 2023** | |
| Filtrare e ordinare tabelle | Contenuto aggiornato (incluse l’aggiunta di procedure e la spiegazione delle opzioni disponibili) nell’articolo [Filtrare e ordinare le tabelle](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md). Questo articolo è stato rinominato da “Paginazione, filtri e ordinamento di tabelle in Workspace”. |
| Guide rapide per l’acquisizione dei dati | Nuova sezione della documentazione su come [acquisire e utilizzare i dati](/help/data-ingestion/data-ingestion.md) in Customer Journey Analytics. |
| Cartelle Workspace | Pagine dedicate per [Gestione delle cartelle](/help/analysis-workspace/build-workspace-project/workspace-folders/about-folders.md). |
| Preferenze utente di Workspace | Sono ora disponibili molte preferenze utente aggiuntive in [Preferenze](/help/analysis-workspace/user-preferences.md). |
| Salvataggio automatico per progetti Workspace | Contenuto aggiornato per includere funzionalità di salvataggio automatico in [Salvare i progetti](/help/analysis-workspace/build-workspace-project/save-projects.md). |
| Pagina di destinazione | Nuovi aggiornamenti sulla [pagina di destinazione](/help/getting-started/landing.md). |
| Pianificare le cartelle di lavoro | Pagina dedicata per descrivere come [Pianificare le cartelle di lavoro](/help/report-builder/schedule-reportbuilder.md) in Report Builder. |
| Supporto di array di oggetti per i set di dati di profilo e ricerca | Aggiornamento di [Utilizzare gli array di oggetti](/help/use-cases/object-arrays.md) e [Acquisire tipi di pubblico Adobe Experience Platform](/help/use-cases/data-ingestion/ingest-aep-segments.md) per il supporto di array di oggetti per set di dati di profilo e ricerca. |

{style="table-layout:auto"}

## 2022

| Data | Descrizione aggiornamento |
| --- | --- |
| **Dicembre 2022** |  |
| 16 dicembre 2022 | Nuovo argomento sulla [gestione dell’utilizzo dei dati di Customer Journey Analytics](/help/technotes/estimate-usage.md). |
| **Ottobre 2022** | |
| Ottobre 2022 | Nuovo argomento su [protezione tramite password dei progetti programmati](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/t-schedule-report.html?lang=it#password). Questa funzione rientra nell’[ambito dell’HIPAA](https://www.adobe.com/trust/compliance/hipaa-ready.html). |
| Ottobre 2022 | Nuovo argomento su [Chiavi gestite dal cliente](/help/privacy/cmk.md). Questa funzione rientra nell’[ambito dell’HIPAA](https://www.adobe.com/trust/compliance/hipaa-ready.html). |
| Ottobre 2022 | Nuovo argomento su [Registro di controllo di Customer Journey Analytics](/help/privacy/audit-log.md). |
| Ottobre 2022 | Nuovo argomento sulla visualizzazione del [Riepilogo delle metriche chiave](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/visualizations/key-metric.html?lang=it). |
| Ottobre 2022 | Nuova sezione sulla [funzionalità data e ora nelle visualizzazioni dati](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=it#date) |
| Ottobre 2022 | App mobile: nuovo argomento sulle [visualizzazioni dettagli personalizzate](https://experienceleague.adobe.com/docs/analytics/analyze/mobapp/create-scorecard.html?lang=it#view-detail-slides). |
| Ottobre 2022 | Aggiornamenti dell’argomento [Supporto delle funzioni di Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| **Settembre 2022** | |
| Settembre 2022 | Nuovo caso d’uso sulla [migrazione dei dati da Google Analytics a Customer Journey Analytics](/help/use-cases/third-party/ga/overview.md). |
| Settembre 2022 | Nuovo argomento sui [grafici combinati](/help/analysis-workspace/visualizations/combo-charts.md) in Workspace. |
| Settembre 2022 | Nuovo argomento sul [pannello Sperimentazione](/help/analysis-workspace/c-panels/experimentation.md) in Workspace. |
| **Agosto 2022** | |
| Agosto 2022 | Articolo Adobe Experience Platform sul [supporto per aree geografiche diverse del connettore di origine di Analytics](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=it). |
| Agosto 2022 | Articolo con aggiornamenti importanti su [controllo degli accessi a Customer Journey Analytics](/help/technotes/access-control.md). |
| Agosto 2022 | Nuovo articolo sul [Supporto di Customer Journey Analytics per etichette e criteri per la governance dei dati](/help/data-views/data-governance.md). |
| Agosto 2022 | Nuovo articolo sul [Confronto della terminologia per i dati di Analytics trasmessi tramite il connettore di origine di Analytics](/help/getting-started/aa-vs-cja/terminology.md). |
| Agosto 2022 | Nuova documentazione sulla [Pubblicazione di tipi di pubblico su Real-time Customer Profile](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/audiences-overview.html?lang=it). |
| **Luglio 2022** | |
| Luglio 2022 | Documentazione del [pannello Tempo trascorso su contenuti multimediali](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-playback-timespent/media-playback-time-spent.html?lang=it). |
| Luglio 2022 | Documentazione del [pannello Visualizzatori simultanei di contenuti multimediali](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-concurrent-viewers.html?lang=it). |
| Luglio 2022 | Documentazione del reporting per [Prima sessione](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=it#new-repeat). |
| **Giugno 2022** | |
| Giugno 2022 | Nuovo articolo su [AAID, ECID, AACUSTOMID e il connettore di origine di Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/aaid-ecid-adc.html?lang=it) |
| Giugno 2022 | Nuovo articolo su [regole di elaborazione, VISTA e classificazioni di Adobe Analytics rispetto alla preparazione dati per il connettore di origine di Analytics](/help/getting-started/aa-vs-cja/pr-vista-dataprep.md). |
| Giugno 2022 | Nuovo articolo sugli [ambienti virtuali di reporting e ambienti di sandbox](/help/getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md). |
| Giugno 2022 | Nuovo articolo sul [confronto dell’elaborazione dei dati tra le funzioni di reporting di Adobe Analytics e Customer Journey Analytics](/help/getting-started/aa-vs-cja/data-processing-comparisons.md). |
| Giugno 2022 | Nuovo articolo sulla [combinazione di suite di rapporti con schemi diversi](/help/use-cases/aa-data/combine-report-suites.md). |
| Giugno 2022 | Nuovo articolo sulla [condivisione di annotazioni nelle scorecard per dispositivi mobili](/help/components/annotations/mobile-annotations.md). |
| Giugno 2022 | Nuovo articolo su [Labs di Analytics nel Customer Journey Analytics](/help/labs/labs.md). |
| Giugno 2022 | Nuova sezione sul [supporto di campi numerici come chiavi e valori di ricerca](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=it#numeric). |
| Giugno 2022 | È stata aggiornata la pagina relativa [flusso di lavoro della visualizzazione Flusso](/help/analysis-workspace/visualizations/c-flow/create-flow.md). |
| **Maggio 2022** | |
| Maggio 2022 | Articolo con aggiornamenti importanti sulla [creazione di connessioni](/help/connections/create-connection.md) in Customer Journey Analytics. |
| Maggio 2022 | Nuovo articolo su come [gestire i blocchi di dati nel Report Builder di Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=it). |
| Maggio 2022 | Nuovo articolo sull’[acquisizione del pubblico Adobe Experience Platform in Customer Journey Analytics](/help/use-cases/data-ingestion/ingest-aep-segments.md). |
| **Aprile 2022** | |
| Aprile 2022 | Documentazione sulle [sottostringhe di dimensioni](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/substring.html?lang=it). |
| Aprile 2022 | Nuova [Guida utente di Customer Journey Analytics per gli utenti di Adobe Analytics](/help/getting-started/aa-to-cja-user.md). |
| **Marzo 2022** | |
| Marzo 2022 | Nuova [Documentazione API per le annotazioni di Customer Journey Analytics](https://developer.adobe.com/cja-apis/docs/endpoints/annotations/). |
| Marzo 2022 | Nuova documentazione sulle [Annotazioni in Workspace](/help/components/annotations/overview.md). |
| Marzo 2022 | Contenuti con aggiornamenti importanti sulla [stima della dimensione della connessione](/help/getting-started/cja-faq.md). |
| **Febbraio 2022** | |
| Febbraio 2022 | Una nuova guida rivolta agli amministratori che passano da Adobe Analytics a Customer Journey Analytics: [Evoluzione da Adobe Analytics a Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/aa-to-cja.html?lang=it) |
| **Gennaio 2022** | |
| Gennaio 2022 | Nuovo caso d’uso sull’[utilizzo di dimensioni e metrica di binding in Customer Journey Analytics](/help/use-cases/data-views/binding-dimensions-metrics.md) |
| Gennaio 2022 | È stata aggiunta una nuova documentazione relativa alle [dimensioni e metriche di binding](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/persistence.html?lang=it#binding-dimension) e alle nuove impostazioni di allocazione [[!UICONTROL Primo noto] e [!UICONTROL Ultimo noto]](/help/data-views/component-settings/persistence.md#allocation-settings) |
| Gennaio 2022 | Nuovo articolo sul [confronto dei dati di Adobe Analytics con quelli di Analytics in Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/troubleshooting/compare.html?lang=it) |

{style="table-layout:auto"}

## 2021

| Data | Descrizione aggiornamento |
| --- | --- |
| **Novembre 2021** | |
| Novembre 2021 | È stata aggiornata la documentazione per [[!UICONTROL record ignorati]](/help/connections/manage-connections.md) nella pagina Dettagli connessioni. |
| **Ottobre 2021** | |
| Ottobre 2021 | Documentazione di [Report Builder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/rb-overview.html?lang=it#) in Customer Journey Analytics. |
| Ottobre 2021 | Documentazione API [Registro di controllo](https://adobe.io/cja-apis/docs/endpoints/auditlogs/) di Customer Journey Analytics |
| Ottobre 2021 | Sono state documentate le [Visualizzazioni per le dashboard di Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=it#apply-visualizations) |
| Ottobre 2021 | Documentazione sulla finestra continua per la [conservazione dei dati](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=it#set-rolling-window-for-connection-data-retention) della [!UICONTROL connessione]. |
| **Settembre 2021** | |
| Settembre 2021 | Documentazione su [Deduplica delle metriche](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/metric-deduplication.html?lang=it) |
| Settembre 2021 | [Supporto per l’ora legale nella generazione rapporti](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=it#calendar) |
| Settembre 2021 | Documentazione sui [Calendari dei clienti](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=it#calendar) |
| Settembre 2021 | Documentazione sui [campi booleani](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/behavior.html?lang=it) |
| Settembre 2021 | Suddivisione delle impostazioni dei componenti nelle visualizzazioni dati in singoli file:<ul><li>[[!UICONTROL Panoramica] delle impostazioni dei componenti](/help/data-views/component-settings/overview.md)</li><li>[[!UICONTROL Impostazioni] dei componenti di attribuzione](/help/data-views/component-settings/attribution.md)</li><li>[[!UICONTROL Impostazioni] dei componenti - Comportamento](/help/data-views/component-settings/behavior.md)</li><li>[[!UICONTROL Impostazioni] dei componenti - Formato](/help/data-views/component-settings/format.md)</li><li>[[!UICONTROL Impostazioni] dei componenti - Valori da includere/escludere](/help/data-views/component-settings/include-exclude-values.md)</li><li>[[!UICONTROL Impostazioni] dei componenti - Deduplica delle metriche](/help/data-views/component-settings/metric-deduplication.md)</li><li>[[!UICONTROL Impostazioni] dei componenti - Nessun valore](/help/data-views/component-settings/no-value-options.md)</li><li>[[!UICONTROL Impostazioni] dei componenti - Persistenza](/help/data-views/component-settings/persistence.md)</li><li>[[!UICONTROL Impostazioni] dei componenti - Bucketing dei valori](/help/data-views/component-settings/value-bucketing.md)</li></ul> |
| Settembre 2021 | Nuova sezione sulle [implicazioni dell’unione di suite di rapporti](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-faq.html?lang=it#6.-considerations-when-merging-report-suites-in-cja) in Customer Journey Analytics. |
| **Agosto 2021** | |
| Agosto 2021 | Nuova sezione sull’esperienza avanzata [Connessioni](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=it) in Customer Journey Analytics. |
| Agosto 2021 | Nuova sezione sulla [sensibilità alle maiuscole/minuscole nelle dimensioni Visualizzazione dati](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=it#configure-behavior-settings). |
| **Giugno 2021** | |
| Giugno 2021 | Nuova documentazione sulle [versioni precedenti del progetto](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/build-workspace-project/save-projects.html?lang=it#previous-version) in Workspace. |
| **Aprile 2021** | |
| Aprile 2021 | Nuovo argomento su [Persistenza](/help/data-views/component-settings/persistence.md). |
| Aprile 2021 | Nuova documentazione sul supporto dei progetti pianificati in Workspace. |
| Aprile 2021 | Nuovi argomenti sull’[esperienza Visualizzazione dati migliorata](/help/data-views/data-views.md). |
| Aprile 2021 | Nuovi argomenti relativi all’[acquisizione di dati Google Analytics](/help/use-cases/third-party/ga/overview.md) e all’[analisi di tali dati](/help/use-cases/third-party/ga/report.md). |
| Aprile 2021 | È stato aggiunto un argomento sui [rapporti pianificati](/help/analysis-workspace/export/t-schedule-report.md) in Workspace. |
| Aprile 2021 | Nuovo argomento sulle [dimensioni a cardinalità elevata in Customer Journey Analytics](/help/components/dimensions/high-cardinality.md). |
| **Marzo 2021** | |
| Marzo 2021 | È stato aggiunto un argomento sul supporto per i [dashboard di Analytics](/help/mobile-app/home.md) (app mobile). |
| Marzo 2021 | Nuovo argomento sulle [preferenze utente](/help/analysis-workspace/user-preferences.md) in Workspace. |
| **Febbraio 2021** | |
| Febbraio 2021 | Nuovo argomento sull’utilizzo di [dimensioni del canale di marketing in Adobe Experience Platform](/help/use-cases/aa-data/marketing-channels.md). |
| Febbraio 2021 | È stata pubblicata la nuova documentazione [API Customer Journey Analytics](https://www.adobe.io/cja-apis/docs/). |
| **Gennaio 2021** | |
| Gennaio 2021 | Nuovo argomento sull’[aggiunta di ricerche globali al set di dati](/help/connections/standard-lookups.md). |

{style="table-layout:auto"}

## 2020

| Data | Descrizione aggiornamento |
| --- | --- |
| 13 novembre 2020 | Nuovi argomenti sull’[Analisi cross-channel](/help/stitching/overview.md), che consente di reimpostare l’ID persona di un set di dati e offre la possibilità di combinare direttamente più set di dati. |
| 13 novembre 2020 | È stato aggiunto un nuovo caso d’uso sull’[importazione di dati da call center e web](/help/use-cases/cross-channel/call-center.md). |
| 10 novembre 2020 | È stata aggiunta una sezione sulle implicazioni dell’eliminazione dei componenti dati, nelle [Domande frequenti](/help/getting-started/cja-faq.md). |
| 2 novembre 2020 | È stata aggiornata la pagina [Supporto delle funzioni di Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| Novembre 2020 | Sono stati aggiunti contenuti sulla [rimozione delle limitazioni di retrocompilazione](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=it#backfill-historical-data) per le connessioni. |
| 7 ottobre 2020 | È stato aggiunto un argomento sui [set di dati evento combinati](/help/connections/combined-dataset.md). |
| 15 settembre 2020 | È stato aggiunto un argomento sull’[acquisizione di dati](/help/data-ingestion/data-ingestion.md). |
| 2 settembre 2020 | È stata aggiornata la sezione relativa alle [autorizzazioni utente](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-overview.html?lang=it). |
| Luglio 2020 | Sono state aggiunte informazioni sull’opzione [Mappa identità per ID persona](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=it). |
| Luglio 2020 | È stato aggiunto un nuovo argomento su [array di oggetti](/help/use-cases/object-arrays.md) o “gerarchie di dati”. |
| 14 aprile 2020 | L’argomento [Crea connessioni](/help/connections/create-connection.md) è stato aggiornato con informazioni sulle ultime modifiche apportate all’interfaccia. |
| 27 febbraio 2020 | È stata aggiornata la pagina [Supporto delle funzioni di Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md) |
| Dicembre 2019 | Prima bozza della documentazione di Customer Journey Analytics |

{style="table-layout:auto"}
