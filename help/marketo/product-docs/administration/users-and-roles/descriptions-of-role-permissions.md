---
unique-page-id: 6848747
description: Elenco di riferimento di tutte le autorizzazioni dei ruoli in Marketo, inclusi amministratore degli accessi, API di Access e altri gruppi di autorizzazioni che è possibile assegnare durante la creazione o la modifica dei ruoli.
title: Descrizioni delle autorizzazioni per il ruolo
exl-id: 00963cd9-2d53-455f-bc6f-42a573468ff9
feature: Users and Roles
TQID: https://experienceleague.adobe.com/3n-kUApPaDh4HNYgYPGgo94S04tjxqrTgA7UxdwY1h4
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: a8c137b3-8aa5-433e-bdc9-0a216c2a11c1
    internal-label: Custom activities
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
  - id: f7d2c504-7d5f-4a94-b77e-7fce7ef46c22
    internal-label: Audit trail
  - id: fc5c4f1e-5467-43ac-94e9-0acfa71c517d
    internal-label: Users and roles
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b7516e5be62107018699918237adcb7777f71777
workflow-type: tm+mt
source-wordcount: '1384'
ht-degree: 1%
---
# Descrizioni delle autorizzazioni per il ruolo {#descriptions-of-role-permissions}

Di seguito è riportato un elenco di tutte le autorizzazioni disponibili che puoi assegnare ai tuoi ruoli. Le autorizzazioni sono generalmente associate ad aree funzionali specifiche all’interno di Marketo e possono aiutarti a controllare le aree e le funzionalità a cui i diversi utenti hanno accesso.

Alcune informazioni aggiuntive sulle autorizzazioni:

* L&#39;autorizzazione di accesso consente a un ruolo di visualizzare e talvolta modificare tale parte dell&#39;applicazione.
* Affinché un ruolo possa accedere alle autorizzazioni secondarie (&quot;Crea&quot;, &quot;Elimina&quot;, ecc.), deve disporre dell&#39;autorizzazione &quot;Accesso&quot; per quella parte dell&#39;applicazione. Ad esempio, se desideri concedere a un utente l’autorizzazione Modifica campagne, deve disporre dell’autorizzazione complessiva per accedere alle attività di marketing.
* Potresti essere in grado di visualizzare azioni o risorse per le quali non disponi delle autorizzazioni necessarie. Tuttavia, se tenti di accedervi, visualizzerai un messaggio di avviso relativo all’accesso limitato.

## Autorizzazioni disponibili {#available-permissions}

Quando [crei o modifichi un ruolo](/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md), puoi selezionare quale delle seguenti autorizzazioni consentire per quel ruolo selezionando le caselle appropriate.

![](assets/descriptions-of-role-permissions-1.png)

## Accedi ad Admin  {#access-admin}

Visualizza e modifica le impostazioni nella sezione Account personale dell’amministratore.

* Accedere ad Adobe Connect: consente agli utenti di accedere alla schermata Adobe Connect
* Accedi a Adobe Experience Manager: consente agli utenti di accedere alla schermata Adobe Experience Manager
* Accedi a Mapping organizzazione Adobe: consente agli utenti di accedere alla schermata Mapping organizzazione Adobe
* Accedere ad Admin Audit Trail (Admin Audit Trail): consente agli utenti di accedere alla schermata Admin Audit Trail (Admin Audit Trail).
* Accedi a prova di verifica dell’accesso: consente agli utenti di accedere alla prova di verifica dell’accesso
* Accedi a Audit Trail: consente agli utenti di accedere sia ad Asset Audit Trail che ad Admin Audit Trail
* Accedere a CAPTCHA: accedere alla schermata CAPTCHA
* Accesso ai canali: consente agli utenti di accedere solo per modificare il tag Canale, non altri tag personalizzati
* Limite di comunicazione di accesso: consente agli utenti di abilitare un limite di comunicazione in Admin
* Accesso al CRM - Consente agli utenti di accedere al CRM, ad esempio [!DNL Salesforce] o [!DNL Microsoft Dynamics], in Admin
* Accesso a `Data.com`: consente agli utenti di accedere all&#39;azione di flusso Data.com
* Accedi a Amministrazione e-mail: consente agli utenti di accedere a Amministrazione e-mail per modificare le impostazioni predefinite, ad esempio i domini di annullamento dell’abbonamento e di branding
* Accesso ai partner eventi: consente agli utenti di accedere a LaunchPoint in Admin
* Accedere a Condivisione pubblico di Experience Cloud: consente agli utenti di sincronizzare un pubblico da Adobe Experience Cloud a Marketo Engage
* Accesso alla gestione dei campi: consente agli utenti di accedere alla gestione dei campi in Admin
* Caricamento file di accesso: consente agli utenti di caricare immagini e file in Design Studio
* Accedere alle pagine di destinazione: consente agli utenti di accedere alle pagine di destinazione in Admin
* Posizione di accesso: consente agli utenti di accedere alla posizione in Amministratore per impostare lingua, lingua, fuso orario e valuta predefiniti
* Cronologia accesso - Consente agli utenti di accedere alla Cronologia accesso utente in Audit Trail
* Impostazioni di accesso - Consente agli utenti di accedere alle impostazioni di accesso in Amministratore per sicurezza, restrizioni IP e impostazioni dei rapporti degli elenchi avanzati
* Accedi a nuova esperienza: consente agli utenti di accedere alla schermata Nuova esperienza
* Accedi all’attività personalizzata di Marketo: consente agli utenti di accedere alle attività personalizzate di Marketo in Amministratore
* Accedi a oggetto personalizzato Marketo: consente agli utenti di accedere a oggetti personalizzati Marketo in Amministrazione
* Accesso a [!DNL Munchkin]: consente agli utenti di accedere a [!DNL Munchkin] in Admin per impostare il codice di tracciamento, il tracciamento delle persone e abilitare la configurazione API
* Accedere a Predictive Audiences: consente agli utenti di accedere alla schermata Predictive Audiences (Tipi di pubblico predittivi)
* Accedere ad Analytics per il ciclo dei ricavi: consente agli utenti di accedere ad Analytics per il ciclo dei ricavi in Admin, per impostare Riepilogo sincronizzazione e Attribuzione
* Ruoli di accesso: consente agli utenti di gestire e modificare i ruoli, ma non gli utenti
* Accesso a Sales Insight: consente agli utenti di gestire Sales Insight in Admin (Amministrazione) per impostare lo stato, la configurazione API, il punteggio persona e altre impostazioni
* Accesso Single Sign-on: consente agli utenti di gestire il Single Sign-On in Admin, per abilitare SAML e lavorare con le impostazioni SAML e gli URL di pagina di reindirizzamento
* Accedi a Smart Campaign: consente agli utenti di accedere a Smart Campaign in Admin, per limitare i limiti alle persone qualificate
* Accedere all’API di SOAP: consente agli utenti di gestire le API di SOAP nei servizi web in Admin
* Accedi ai tag: consente agli utenti di accedere a tutti i tag personalizzati eccetto il tag Canale
* Accedi a Treasure Chest: consente agli utenti di accedere alle funzioni sperimentali di Treasure Chest in Admin
* Accesso agli utenti: consente agli utenti di modificare e gestire gli utenti (ma non i ruoli) in Amministratore
* Accedi ai webhook: consente agli utenti di accedere ai webhook in Admin, per impostare dettagli e mappature di risposta
* Accesso alle aree di lavoro e alle partizioni: consente agli utenti di creare, modificare ed eliminare aree di lavoro e partizioni in Admin

## API di accesso  {#access-api}

Consente agli utenti con **Solo API** **Ruolo** di accedere alle singole API elencate di seguito.

* Accedere all’API User Management
* Attiva campagna
* Approva Assets
* Disattiva campagna
* Eseguire campagna
* Attività di sola lettura
* Metadati attività di sola lettura
* Assets di sola lettura
* Campagna di sola lettura
* Società di sola lettura
* Oggetto personalizzato di sola lettura
* Tipo di oggetto personalizzato di sola lettura
* Account denominato di sola lettura
* Elenco di account denominati di sola lettura
* Opportunità di sola lettura
* Persona di sola lettura
* Metriche di Platform Insight di sola lettura
* Regole di reindirizzamento di sola lettura
* Venditore di sola lettura
* Attività di lettura/scrittura
* Metadati attività di lettura/scrittura
* Assets di lettura/scrittura
* Campagna di lettura/scrittura
* Società di lettura/scrittura
* Oggetto personalizzato di lettura/scrittura
* Account denominato di lettura-scrittura
* Elenco account denominati di lettura-scrittura
* Opportunità di lettura/scrittura
* Persona di lettura/scrittura
* Regole di reindirizzamento di lettura-scrittura
* Persona di vendita di lettura/scrittura
* Campo personalizzato schema di lettura-scrittura
* Campo standard schema di lettura-scrittura

## Accedere ad Analytics {#access-analytics}

Consente agli utenti di accedere alle schede di Analytics, a Informazioni e-mail, ai rapporti e ai tre elementi seguenti, a meno che non siano deselezionati.

* Accesso a Gestione ricavi: l&#39;annullamento della selezione comporta la rimozione dell&#39;accesso dell&#39;utente a Gestione ricavi
* Crea rapporto: consente agli utenti di creare, clonare, leggere, aggiornare e spostare le risorse dei rapporti nelle attività di analisi e marketing, nonché le risorse del ciclo dei ricavi Modeler
* Elimina rapporto: se si deseleziona, viene rimossa la possibilità dell’utente di eliminare rapporti
* Esporta dati di Analytics: se si deseleziona, viene rimossa la possibilità dell’utente di esportare dati di Analytics

## Accedere alle presentazioni del calendario {#access-calendar-presentations}

Consente agli utenti di accedere alle presentazioni del Calendario: consente la visualizzazione del pulsante Presentazioni nella parte inferiore.

* Modifica presentazioni calendario: consente agli utenti di modificare le presentazioni nel calendario

## Accedere a Design Studio {#access-design-studio}

Consente agli utenti di accedere alla scheda Design Studio e alla visualizzazione della struttura, ma non ai dettagli.

* Accedi all’e-mail
  * Modifica e-mail: consente agli utenti di modificare, creare e clonare le e-mail
    * Creare e modificare e-mail operative: consente agli utenti di creare e/o modificare e-mail operative. Vedere: [Rendere operativa un&#39;e-mail](/help/marketo/product-docs/email-marketing/general/functions-in-the-editor/make-an-email-operational.md)

    * Approva e-mail: consente agli utenti di approvare le e-mail.
    * Elimina e-mail: consente agli utenti di eliminare le e-mail.
    * Imposta dominio con marchio: consente agli utenti di lavorare con i domini di branding. Vedere: [Aggiungi un dominio di branding aggiuntivo](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/add-an-additional-branding-domain.md)

* Accedi al modello di e-mail

  * Approva modello e-mail
  * Elimina modello e-mail
  * Modifica modello e-mail: modifica, crea e clona modelli e-mail

* Modulo di accesso

  * Approva modulo
  * Elimina modulo
  * Modifica modulo: modificare, creare e clonare moduli

* Accedi a immagine

  * Elimina immagine
  * Carica immagine

* Accedi alla pagina di destinazione

  * Approva pagina di destinazione
  * Elimina pagina di destinazione
  * Modifica pagina di destinazione: modifica, crea e clona le pagine di destinazione

* Accedi al modello della pagina di destinazione

  * Approva modello pagina di destinazione
  * Elimina modello pagina di destinazione
  * Modifica modello pagina di destinazione: modifica, crea e clona modelli di pagina di destinazione

* Snippet di accesso

  * Approva snippet
  * Elimina snippet
  * Modifica snippet

* Accedi all’app social

  * Approva app social
  * Elimina app social
  * Modifica app social

## Database di Access {#access-database}

Visualizzare il database e visualizzare e modificare gli elenchi smart/static.

* Segmentazione degli accessi

  * Approva segmentazione
  * Elimina segmentazione
  * Modifica segmentazione

* Eliminare persona
* Crea elenco
  * Accesso per creare una risorsa elenco nelle attività di database e marketing
  * Accesso per creare una risorsa di elenco avanzato in attività di database e marketing
* Elimina elenco
* Modifica persona: impedisce la modifica manuale e l’esecuzione di passaggi a flusso singolo; è comunque possibile modificare le persone eseguendo campagne su di esse
* Esporta persona - Esporta i fogli di calcolo dagli elenchi del database
* Importa oggetto personalizzato
* Importa elenco
* Unisci persone
* Esegui azioni a flusso singolo: consente agli utenti di eseguire il passaggio di flusso **Modifica valore dati** sulle persone dal database

* Visualizza dati opportunità: nasconde le informazioni sull’opportunità nella pagina dei dettagli della persona.

## Accedere alle attività di marketing {#access-marketing-activities}

Visualizza la scheda Attività di marketing, le campagne e le cartelle delle campagne.

* Accedi al messaggio SMS

  * Approva messaggio SMS
  * Elimina messaggio SMS
  * Modifica messaggio SMS

* Accedi alle notifiche push

  * Approva notifica push
  * Elimina notifica push
  * Modifica notifica push

* Riconoscimenti accesso
* Attiva campagna trigger
* Approva programma e-mail
* Clona risorsa di marketing
* Elimina risorsa di marketing
* Modifica restrizioni campagna
* Modifica risorsa marketing
* Esporta attività campagna
* Importa programma
* Importazione elenco
* Pianifica campagna batch

## Targeting e Personalization {#targeting-and-personalization}

* Amministrare Web Personalization
* Editor campagna CRE
* Modulo di avvio campagna CRE
* Editor campagna web
* Modulo di avvio campagna web

Amministrazione Workspace

* Accesso amministratore per un Workspace specifico (solo se sono state abilitate le aree di lavoro)
* Spostare le risorse tra le aree di lavoro (solo se sono state abilitate le aree di lavoro)
