---
unique-page-id: 15695874
description: Connetti il tuo canale [!DNL BrightTALK] a Marketo tramite LaunchPoint utilizzando le credenziali utente di sola API.
title: Connetti [!DNL BrightTALK] a Marketo
exl-id: 5c6a12ec-301b-4dec-975c-24ec759ebb37
feature: Administration, Integrations
TQID: https://experienceleague.adobe.com/aTG1YcMaRTQSijLFHYKAjEQGo6ZrQTQ9-QVe7-ZZy6w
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
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 6%
---
# Connetti [!DNL BrightTALK] a Marketo {#connect-brighttalk-to-marketo}

Scopri come collegare il canale [!DNL BrightTALK] all&#39;istanza Marketo. A questo scopo, devi essere un amministratore per entrambi.

>[!NOTE]
>
>**Autorizzazioni amministratore richieste**

## Passaggi in [!DNL BrightTALK] {#steps-in-brighttalk}

1. Accedi a [business.brighttalk.com/demandcentral](https://business.brighttalk.com/demandcentral/login){target="_blank"} e fai clic su **[!UICONTROL Connect Now]**.

1. In [!UICONTROL Advanced Marketo Connector], fare clic su **[!UICONTROL Connect]**.

1. Viene visualizzata la schermata delle credenziali che richiede: ID client, Segreto client, URL del servizio identità e URL del servizio rest. Per ottenere queste informazioni, accedi a Marketo.

## Passaggi in Marketo {#steps-in-marketo}

>[!NOTE]
>
>A questo punto è necessario configurare [!DNL API Only User Role] e [!DNL API User] per limitare le autorizzazioni di [!DNL BrightTALK] nell&#39;istanza di Marketo. Sono disponibili articoli per questi passaggi.

1. Crea un ruolo utente [solo API](/help/marketo/product-docs/administration/users-and-roles/create-an-api-only-user-role.md){target="_blank"}.

1. [Crea un utente API](/help/marketo/product-docs/administration/users-and-roles/create-api-only-user.md){target="_blank"}, utilizzando il ruolo API [!DNL BrightTALK] creato durante il passaggio 4.

1. Torna all&#39;area **[!UICONTROL Admin]**.

1. In **[!UICONTROL Integration]**, fare clic su **[!UICONTROL LaunchPoint]**.

   ![](assets/connect-brighttalk-to-marketo-1.png)

1. Fai clic sul menu a discesa **[!UICONTROL New]** e seleziona **[!UICONTROL New Service]**.

   ![](assets/connect-brighttalk-to-marketo-2.png)

1. Immetti un **[!UICONTROL Display Name]** a tua scelta. Fai clic sul menu a discesa **[!UICONTROL Service]** e seleziona **[!UICONTROL Custom]**.

   ![](assets/connect-brighttalk-to-marketo-3.png)

1. Immetti un [!UICONTROL Description] a tua scelta. Fare clic sul menu a discesa **[!UICONTROL API Only User]** e selezionare [!DNL BrightTALK API User] creato durante il passaggio 5. Fai clic su **[!UICONTROL Create]**.

   ![](assets/connect-brighttalk-to-marketo-4.png)

1. Fare clic su **[!UICONTROL View Details]** per il servizio personalizzato appena creato.

   ![](assets/connect-brighttalk-to-marketo-5.png)

1. Copia e salva **[!UICONTROL Client ID]** e **[!UICONTROL Client Secret]**. Fai clic su **[!UICONTROL Close]**.

   ![](assets/connect-brighttalk-to-marketo-6.png)

1. In **[!UICONTROL Integration]**, selezionare **[!UICONTROL Web Services]**.

   ![](assets/connect-brighttalk-to-marketo-7.png)

1. In **[!UICONTROL Rest API]**, copiare e salvare **[!UICONTROL Endpoint]** e **[!UICONTROL Identity]**.

   ![](assets/connect-brighttalk-to-marketo-8.png)

## Passaggi aggiuntivi in [!DNL BrightTALK] {#additional-steps-in-brighttalk}

1. Tornare alla schermata di configurazione del connettore [!DNL BrightTALK] dal passaggio 3 e immettere tutte le credenziali copiate e salvate.

Dopo l&#39;autenticazione delle credenziali, [!DNL BrightTALK] è stato ufficialmente connesso a Marketo. Il passaggio successivo consiste nel determinare quali campi dati si desidera sincronizzare. Se hai bisogno di assistenza, contatta il [Supporto BrightTALK](https://www.brighttalk.com/){target="_blank"}.
