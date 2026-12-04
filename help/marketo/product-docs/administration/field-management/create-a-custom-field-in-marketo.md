---
unique-page-id: 2360287
description: Passaggi per creare un nuovo campo personalizzato in Marketo Engage per archiviare e acquisire dati per utenti o aziende.
title: Creare un campo personalizzato in Marketo
exl-id: 6face1d7-6a4e-412b-9708-6aa7e43e8c11
feature: Field Management
TQID: 'https://experienceleague.adobe.com/xdG07VzIcNYcqCsR3wfXHTGE07nsLYAvbM8QZZJf0oo'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
subfeature_v2:
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '189'
ht-degree: 8%
---
# Creare un campo personalizzato in Marketo {#create-a-custom-field-in-marketo}

Scopri come creare un campo personalizzato in Marketo Engage per archiviare e acquisire dati.

1. Nel Marketo personale, fare clic su **[!UICONTROL Admin]**.

   ![](assets/create-a-custom-field-in-marketo-1.png)

1. Fai clic su **[!UICONTROL Field Management]**.

   ![](assets/create-a-custom-field-in-marketo-2.png)

   >[!TIP]
   >
   >Se desideri che i campi siano sincronizzati con il CRM, creali nel CRM e verranno creati automaticamente in Marketo.

1. Fai clic su **[!UICONTROL New Custom Field]**.

   ![](assets/create-a-custom-field-in-marketo-3.png)

1. Scegliere _[!UICONTROL Object]_.

   ![](assets/create-a-custom-field-in-marketo-4.png)

   >[!NOTE]
   >
   >Anche se non sei in grado di selezionare l&#39;oggetto _Company_ da solo, puoi richiederlo contattando il [supporto Marketo](https://experienceleague.adobe.com/support/v2/?lang=it){target="_blank"}.

1. Scegliere il campo _[!UICONTROL Type]_. Questo cambierà il modo in cui viene riprodotto negli elenchi avanzati e nei moduli in Marketo.

   >[!TIP]
   >
   >Consulta il [Glossario dei tipi di campo personalizzati](/help/marketo/product-docs/administration/field-management/custom-field-type-glossary.md){target="_blank"}.

   ![](assets/create-a-custom-field-in-marketo-5.png)

1. Immettere _[!UICONTROL Name]_&#x200B;come si desidera che venga visualizzato in Marketo (_[!UICONTROL API Name]_ viene generato automaticamente). Scegli con attenzione, poiché non può essere rinominato dopo il salvataggio. Al termine, fai clic su **[!UICONTROL Create]**.

>[!CAUTION]
>
>I nomi dei campi non possono iniziare con i seguenti caratteri: **. &amp; +[]**

![](assets/create-a-custom-field-in-marketo-6.png)

>[!NOTE]
>
>Il nome API viene utilizzato dall’API SOAP e da altri processi di back-end.

È ora possibile utilizzare questo campo personalizzato in maschere, passaggi di flusso ed elenchi avanzati.
