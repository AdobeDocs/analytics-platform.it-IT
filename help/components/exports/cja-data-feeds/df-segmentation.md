---
title: Segmentazione nei feed dati
description: Scopri come applicare segmenti ai feed di dati di Customer Journey Analytics e come gli intervalli di date e la finestra di elaborazione di 30 giorni influiscono sulla qualificazione dei segmenti.
keywords: clickstream;feed dati;feed dati;segmentazione;segmenti;intervallo date
feature: Components
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 3ac48685b2139425c9954b4edc4b911296ee7cb9
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---

# Segmentazione nei feed dati

{{release-limited-testing}}

I feed di dati in Customer Journey Analytics supportano la segmentazione, consentendo di filtrare quali righe sono incluse in ogni consegna di feed. Puoi applicare segmenti a livello di visualizzazione dati, di feed o di entrambi.

## Dove vengono applicati i segmenti

Puoi applicare segmenti a un feed di dati in due posizioni:

- **Visualizzazione dati**: segmento configurato nella visualizzazione dati che si applica a tutti i feed che utilizzano tale visualizzazione dati.
- **Feed dati**: segmento applicato direttamente a un singolo feed, oltre a qualsiasi segmento di visualizzazione dati.

Quando entrambi sono configurati, Customer Journey Analytics li combina; nell’output del feed vengono incluse solo le righe che soddisfano entrambi i segmenti.

## Segmenti che includono un intervallo di date

Puoi utilizzare segmenti che includono intervalli di date all’interno di un feed di dati. Tuttavia, ogni consegna contiene sempre gli eventi nella finestra di frequenza del feed (una singola ora o giorno). Se un segmento contiene un intervallo di date, filtra le righe all’interno della finestra di frequenza senza spostare o espandere la finestra stessa.

Questo è diverso da Analysis Workspace, dove l’applicazione di un segmento che include un intervallo di date modifica la finestra di reporting attiva in modo che corrisponda all’intervallo di date del segmento.

## Qualificazione del segmento e finestra di elaborazione

Per i segmenti che utilizzano un contenitore Persona o Sessione, la qualifica è determinata dagli eventi nella finestra di elaborazione, non solo dalla finestra di frequenza. La finestra di elaborazione è un periodo continuo di 30 giorni che precede e include la finestra di frequenza. Non può essere cambiata. Gli eventi precedenti alla finestra di elaborazione non vengono considerati.

L’impostazione del contenitore determina l’ambito:

- **Contenitore eventi**: sono inclusi solo gli eventi che corrispondono ai criteri del segmento all&#39;interno della finestra di frequenza.
- **Contenitore sessione**: sono inclusi tutti gli eventi nelle sessioni qualificate all&#39;interno della finestra di frequenza, in cui la qualifica della sessione viene valutata nella finestra di elaborazione.
- **Contenitore persona**: tutti gli eventi all&#39;interno della finestra di frequenza vengono inclusi per qualsiasi persona qualificata durante la finestra di elaborazione.

Per ulteriori informazioni sulla finestra di elaborazione e su come questa influisce sulla qualificazione dei segmenti, vedere [Comprendere la finestra di elaborazione](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window).

