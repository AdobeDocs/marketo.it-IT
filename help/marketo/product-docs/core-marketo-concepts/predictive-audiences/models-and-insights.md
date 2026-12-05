---
description: Scopri i modelli Predictive Audiences e i fattori che li influenzano. Utilizza le informazioni sull’intelligenza artificiale per ottimizzare il targeting e migliorare le prestazioni della campagna.
title: Modelli e approfondimenti
exl-id: 7a01d6f0-000a-4b9a-8abb-9e7f9c4b1679
feature: Predictive Audiences
TQID: 'https://experienceleague.adobe.com/ikS8VQJfQ9ndHrtDY5K8GYbNYwJjk1nYkuqxnwfcWPY'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 60e4be0b-b3ea-5f4e-8b8c-da0f5a08dacd
    internal-label: Predictive Audiences
topic_v2:
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '224'
ht-degree: 2%
---
# Modelli e approfondimenti {#models-and-insights}

Le prestazioni dei modelli dipendono dalla qualità e dalla completezza dei dati di input. Visualizza il fattore di influenza principale per ciascuno dei modelli di IA per la probabilità. Inoltre, scopri i principali fattori che determinano una registrazione più o meno elevata di un evento, la partecipazione a un evento o l’annullamento degli abbonamenti.

>[!NOTE]
>
>I comportamenti contrassegnati con (+) influenzano positivamente le previsioni (e viceversa).

Utilizza quanto segue per valutare lo stato del modello.

Passare alla sezione **[!UICONTROL Models and Data Health]** in **[!UICONTROL Predictive Audiences]** nell&#39;area **[!UICONTROL Admin]** di Marketo Engage. Tutti i modelli e i relativi stati sono visualizzati qui.

![Immagine Uno](assets/models-and-insights-1.png)

* **Stato apprendimento**: indica se il modello sta eseguendo un addestramento attivo (migliorando le previsioni). L’addestramento viene eseguito automaticamente ogni due settimane. Il completamento di qualsiasi modello _in elaborazione_ potrebbe richiedere fino a 24 ore. Per qualsiasi modello _Non riuscito_, contatta il [Supporto Marketo](https://experienceleague.adobe.com/support/v2/?lang=it){target="_blank"}.
* **Stato punteggio**: indica se il modello sta calcolando attivamente le previsioni (percentuali di probabilità) per i membri del programma.
* **Prestazioni**: categorizzazione dell&#39;integrità del modello in base alla completezza dei dati e alla qualità dei dati (vedere di seguito).
* **Completezza dati**: percentuale di attributi di dati presenti/completi.
* **Qualità dei dati**: percentuale di attributi che contengono dati validi e utilizzabili.
* **Ultimo addestramento**: la data del modello che è il migliore tra la valutazione del modello corrente e quella del nuovo modello che viene addestrato ogni due settimane.
