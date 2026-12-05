---
unique-page-id: 2360309
description: Scopri come le aree di lavoro organizzano le risorse di marketing e come le partizioni di persone agiscono come database separati.
title: Informazioni sulle aree di lavoro e sulle partizioni per persone
exl-id: 27d00a0d-ebf1-4dff-b41e-1644ec9dbd28
feature: Partitions, Workspaces
TQID: 'https://experienceleague.adobe.com/Ex-WBSNYTFvevcwryuO4CzUsg79nOmjkVx4WMUx9nqA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: b4e49ca2-9149-5443-90e6-11978bb87c2f
    internal-label: Partitions
  - id: fffc2f21-ba05-5d98-924c-16da987a5b69
    internal-label: Workspaces
subfeature_v2:
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 74%
---
# Informazioni sulle aree di lavoro e sulle partizioni per persone {#understanding-workspaces-and-person-partitions}

## Aree di lavoro {#workspaces}

>[!CAUTION]
>
>La configurazione delle aree di lavoro può essere complessa. Contatta il [Supporto Marketo](https://experienceleague.adobe.com/support/v2/?lang=it) per verificare se sono adatti a te.

Le aree di lavoro sono aree separate in Marketo che contengono risorse di marketing come programmi, pagine di destinazione, e-mail e altro ancora. Possono essere utilizzate da più persone. Ogni utente ha accesso a una o più aree di lavoro.

>[!NOTE]
>
>**Esempio**
>
>Alcuni motivi per cui potresti utilizzare un’area di lavoro:
>
>* Suddivisione geografica: per assegnare un’area di lavoro specifica a ciascuno dei reparti marketing per Europa, Asia o Nord America
>* Suddivisione per unità aziendale: per assegnare un’area di lavoro specifica a ciascuna delle divisioni che usa [!DNL Quicken], [!DNL Quickbooks] o [!DNL TurboTax]
>
>In entrambi i casi, la separazione è dovuta al fatto che questi diversi gruppi di utenti usano risorse di marketing completamente diverse. Se invece condividono le stesse risorse di marketing, allo le aree di lavoro potrebbero non essere lo strumento adatto alle tue esigenze.

>[!NOTE]
>
>Scopri come [creare un nuovo workspace](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-new-workspace.md).

## Condivisione tra più aree di lavoro {#sharing-across-workspaces}

I passaggi seguenti spiegano come condividere le risorse tra le aree di lavoro. La procedura è uguale per qualsiasi elemento che desideri condividere; per questo esempio, abbiamo utilizzato le segmentazioni.

>[!NOTE]
>
>La cartella principale contenente le risorse è l’unica che può essere condivisa; non è possibile condividerne singole cartelle secondarie.

1. Fai clic su **[!UICONTROL Database]**.

   ![](assets/understanding-workspaces-and-person-partitions-1.png)

1. Fai clic con il pulsante destro sulla cartella Segmentazione e quindi su **[!UICONTROL New Folder]**.

   ![](assets/understanding-workspaces-and-person-partitions-2.png)

1. Assegna un nome alla cartella e fai clic su **[!UICONTROL Create]**.

   ![](assets/understanding-workspaces-and-person-partitions-3.png)

1. Sposta in questa cartella le risorse da condividere.

   ![](assets/understanding-workspaces-and-person-partitions-4.png)

1. Fai clic con il pulsante destro sulla cartella e seleziona **[!UICONTROL Share Folder]**.

   ![](assets/understanding-workspaces-and-person-partitions-5.png)

1. Seleziona le aree di lavoro con cui condividere la cartella e fai clic su **[!UICONTROL Save]**. Nella finestra di dialogo Condividi cartella vengono visualizzate solo le aree di lavoro per le quali disponi delle autorizzazioni di visualizzazione.

   ![](assets/understanding-workspaces-and-person-partitions-6.png)

   >[!NOTE]
   >
   >La cartella di origine presenta ora una piccola freccia verde che indica che è stata condivisa. Nell’area di lavoro condivisa, la cartella presenta un lucchetto per indicare che è di sola lettura.

Puoi condividere tra più aree di lavoro i seguenti elementi.

* Modelli e-mail
* Modelli per pagine di destinazione
* Modelli
* Campagne avanzate
* [Elenchi avanzati](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/using-smart-lists/reference-a-list-or-smart-list-across-workspaces.md)
* [Segmentazioni](/help/marketo/product-docs/administration/workspaces-and-person-partitions/share-segmentations-across-workspaces-and-partitions.md)
* Snippet

## Clonazione tra aree di lavoro {#cloning-across-workspaces}

Per le risorse che non sono modelli, si consiglia di clonarle come risorse locali all’interno di un programma. Se disponi del livello di accesso appropriato, puoi trascinare queste risorse in un’altra area di lavoro:

* Programmi
* E-mail
* Pagine di destinazione
* Moduli

>[!IMPORTANT]
>
>Tutti gli elementi elencati sopra possono essere clonati nelle aree di lavoro; tuttavia, le e-mail, i moduli e le pagine di destinazione _devono trovarsi all’interno di un programma_ al momento della clonazione.

>[!NOTE]
>
>Quando si clonano risorse contenenti dei modelli, questi devono essere condivisi con l’area di lavoro di destinazione.

## Spostare le risorse in altre aree di lavoro {#moving-assets-to-other-workspaces}

Per spostare delle risorse in una nuova area di lavoro, inseriscile in una cartella e trascina tale cartella nella nuova area di lavoro.

>[!NOTE]
>
>Un programma che contiene membri non può essere spostato da un&#39;area di lavoro a un&#39;altra.

## Partizioni per persone {#person-partitions}

Le partizioni per persone si comportano come database separati. Ogni partizione ha le proprie persone che non vengono deduplicate o mescolate con altre partizioni. Se il tuo caso d&#39;uso aziendale richiede record duplicati con lo stesso indirizzo e-mail, contatta il [supporto Marketo](https://experienceleague.adobe.com/support/v2/?lang=it).

Puoi assegnare le partizioni per persone alle [aree di lavoro](create-a-new-workspace.md) nelle seguenti configurazioni:

* partizione da un&#39;area di lavoro a una persona (1:1)
* un’area di lavoro a più partizioni per persone (1:x)
* molte aree di lavoro in una partizione persona (x:1)

>[!NOTE]
>
>Motivi per cui utilizzare una partizione per persone:
>
>* Le aree di lavoro non dispongono solo di risorse diverse, ma non condividono nemmeno altre persone
>* Per esigenze di business, devi poter utilizzare duplicati.

>[!CAUTION]
>
>Le partizioni per persone non interagiscono tra loro, quindi fai attenzione quando le configuri.

>[!NOTE]
>
>Scopri come [creare una partizione per persone](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-person-partition.md).
