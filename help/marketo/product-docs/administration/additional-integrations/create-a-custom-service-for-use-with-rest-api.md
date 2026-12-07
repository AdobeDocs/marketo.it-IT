---
unique-page-id: 2360350
description: Crea un servizio LaunchPoint personalizzato collegato a un utente solo API per l’integrazione con API ReST.
title: Creare un servizio personalizzato da utilizzare con API ReST
exl-id: d94f723b-2e98-4350-a9e5-bd57aff2303b
feature: Administration
TQID: https://experienceleague.adobe.com/7RYZTS-1WiaU0A8ThqHvk01S7GLIIP65xyKI3SIuPyo
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1d6f9386d159d2a4b0b363d3a783de02aa68c4b6
workflow-type: tm+mt
source-wordcount: '166'
ht-degree: 18%
---
# Creare un servizio personalizzato da utilizzare con API ReST {#create-a-custom-service-for-use-with-rest-api}

Se desideri effettuare l’integrazione con Marketo tramite l’API ReST, crea un servizio personalizzato.

>[!PREREQUISITES]
>
>* [Crea un ruolo utente solo API](/help/marketo/product-docs/administration/users-and-roles/create-an-api-only-user-role.md)
>* [Crea un utente solo API](/help/marketo/product-docs/administration/users-and-roles/create-api-only-user.md)
>

>[!NOTE]
>
>**Autorizzazioni amministratore richieste**

>[!TIP]
>
>Per informazioni dettagliate sull&#39;[API REST](https://developer.adobe.com/marketo-apis/), consulta la documentazione per gli sviluppatori.

## Crea servizio personalizzato {#create-custom-service}

1. Nel Marketo personale, fare clic su **[!UICONTROL Admin]**.
1. Fai clic su **[!UICONTROL LaunchPoint]**.

   ![](assets/create-a-custom-service-for-use-with-rest-api-1.png)

1. Select **[!UICONTROL New]** e quindi **[!UICONTROL New Service]**.

   ![](assets/create-a-custom-service-for-use-with-rest-api-2.png)

1. Immetti **[!UICONTROL Display Name]**, seleziona **[!UICONTROL Custom]** per il servizio, immetti **[!UICONTROL Description]** e seleziona **[!UICONTROL API Only User]** [creato in precedenza](/help/marketo/product-docs/administration/users-and-roles/create-api-only-user.md). Al termine, fai clic su **[!UICONTROL Create]**.

   ![](assets/create-a-custom-service-for-use-with-rest-api-3.png)

   Il servizio è stato creato. Recupera le credenziali necessarie per fornire l’accesso.

## Credenziali per l’accesso API {#credentials-for-api-access}

1. Nel Marketo personale, fare clic su **[!UICONTROL Admin]**.
1. Fai clic su **[!UICONTROL LaunchPoint]**.
1. Fare clic su **[!UICONTROL View Details]** per il servizio [!UICONTROL LaunchPoint] personalizzato creato in precedenza.

   ![](assets/create-a-custom-service-for-use-with-rest-api-4.png)

1. Fai clic su **[!UICONTROL Get Token]**.

   ![](assets/create-a-custom-service-for-use-with-rest-api-5.png)

1. Copiare e salvare **[!UICONTROL Client Id]**, **[!UICONTROL Client Secret]**, **[!UICONTROL Authorized User]** e **[!UICONTROL Token]** e fornirli alla persona incaricata di stabilire la connessione.

   ![](assets/create-a-custom-service-for-use-with-rest-api-6.png)

>[!CAUTION]
>
>Non condividere queste informazioni con altri utenti in quanto consentono l&#39;accesso ai dati.
