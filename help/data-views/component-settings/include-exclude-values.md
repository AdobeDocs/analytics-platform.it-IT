---
title: Includi impostazioni del componente Valori di esclusione
description: Includi o escludi in modo condizionale un elemento dimensione a seconda del relativo valore.
exl-id: 1a3f8ab5-bd82-415a-989a-f93e6714df4b
solution: Customer Journey Analytics
feature: Data Views
role: Admin
autotag-review: '2026-05-19T09:12:42.139Z'
TQID: 'https://experienceleague.adobe.com/0va5zHIULYiYki8qoMMDIvBj-waTB8jAu6--uqfGJ8Y'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
subfeature_v2:
  - id: e1471301-a189-438e-8d48-264a8db508a6
    internal-label: Data views
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: a05097c6a462301be1f1e45e0c1aa3cfa0676ff6
workflow-type: tm+mt
source-wordcount: '357'
ht-degree: 59%
---
# Includi impostazioni del componente Valori di esclusione {#include-exclude-values-component-settings}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="dataview_component_metric_includeexcludevalues"
>title="Includere valori di esclusione"
>abstract="Filtra una metrica per contare solo i valori che corrispondono a criteri specifici."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="dataview_component_dimension_includeexcludevalues"
>title="Includere valori di esclusione"
>abstract="Restringi una dimensione per includere solo i valori che corrispondono a criteri specifici. Le inclusioni e le esclusioni si verificano prima dell’allocazione e della segmentazione nei report. Determina se la logica del segmento specificata è soggetta a distinzione maiuscole/minuscole."

<!-- markdownlint-enable MD034 -->

Includi valori di esclusione consente di creare regole che dipendono dal valore di un elemento dimensione. I valori che non soddisfano i criteri impostati vengono trattati in Analysis Workspace come se non fossero mai esistiti, anche se i dati esistono ancora nel set di dati sottostante.

![Finestra Visualizzazioni dati che evidenzia i valori di inclusione/esclusione](../assets/include-exclude.png)

| Impostazione | Caso di utilizzo/descrizione |
| --- | --- |
| [!UICONTROL Impostare i valori di inclusione/esclusione] | Casella di controllo che consente di abilitare le condizioni in cui i dati vengono inclusi in una vista dati. |
| [!UICONTROL Distinzione maiuscole/minuscole] | Visibile sui tipi di dati di schema Stringa. L&#39;impostazione predefinita è attivata. Questa impostazione si applica solo alla logica [!UICONTROL Includi/Escludi valori], non al valore risultante. Ti consente di specificare se la regola è soggetta a distinzione maiuscole/minuscole. |
| [!UICONTROL Corrispondenza] | Consente di specificare quali valori si desidera considerare per il reporting prima dell’attribuzione e dei segmenti (ad esempio, utilizza solo valori contenenti la frase &quot;error&quot;). È possibile specificare **[!UICONTROL Se tutti i criteri sono soddisfatti]** o **[!UICONTROL Se sono soddisfatti alcuni criteri]**. Separa ogni valore con una virgola. |
| [!UICONTROL Criteri] | Consente di specificare la logica di corrispondenza da applicare a una regola di segmento specifica.<ul><li>**Stringa**: [!UICONTROL Contiene la frase], [!UICONTROL Contiene qualsiasi termine], [!UICONTROL Contiene tutti i termini], [!UICONTROL Non contiene alcun termine], [!UICONTROL Non contiene la frase], [!UICONTROL È uguale a], [!UICONTROL Non è uguale a], [!UICONTROL Inizia con], [!UICONTROL Termina con]</li><li>**Doppio/Intero**: [!UICONTROL Uguale a], [!UICONTROL Non uguale a], [!UICONTROL Maggiore di], [!UICONTROL Minore di], [!UICONTROL Maggiore o uguale a], [!UICONTROL Minore o uguale a]</li><li>**Data**: [!UICONTROL È uguale a], [!UICONTROL Non è uguale a], [!UICONTROL È successivo a], [!UICONTROL È precedente a], [!UICONTROL Si verifica entro]</li></ul> |
| [!UICONTROL Operando corrispondente] | Consente di specificare l’operando di corrispondenza a cui deve essere applicato l’operatore di corrispondenza.<ul><li>**Stringa**: Campo di testo</li><li>**Doppio/Intero**: Campo di testo con frecce verso l’alto o il basso per i valori numerici</li><li>**Data**: Selettore di granularità del giorno (calendario)</li><li>**Data e ora**: Selettore di granularità data e ora</li></ul> |
| [!UICONTROL Aggiungi regola] | Consente di specificare un operatore di corrispondenza e un operando aggiuntivi. |

{style="table-layout:auto"}
