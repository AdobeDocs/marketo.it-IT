---
description: Informazioni sulla diagnostica di Salesforce e sui messaggi di errore per la registrazione dei dati non riuscita. Accedere alla pagina Diagnostica e utilizzare la scheda di riferimento errori per la risoluzione dei problemi.
title: Diagnostica Salesforce
exl-id: c449f938-9615-47cb-b232-613ec29068a3
feature: Sales Insight Actions
TQID: 'https://experienceleague.adobe.com/FMRaCIwUGnTuyrIEi%2D%2D%2D7I4Tir-uwrZnzYWZxrOkwWg'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: 412786a7-b8da-5b9d-8c3f-2539a3faad9f
    internal-label: Sales Insight Actions
subfeature_v2:
  - id: edcca97f-2314-445f-9a79-3ac30a2a9c27
    internal-label: Salesforce integration
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 0%
---
# Diagnostica [!DNL Salesforce] {#salesforce-diagnostics}

Parte dell&#39;integrazione di [!DNL Salesforce] include una pagina di diagnostica [!DNL Salesforce] all&#39;interno dell&#39;applicazione Web. Questa pagina acquisisce gli errori dalla registrazione dei dati non riuscita a [!DNL Salesforce]. Gli errori possono essere utili, ma non sono sempre leggibili. Per questo motivo, abbiamo creato una scheda di riferimento che aiuta a spiegare i messaggi di errore.

## Diagnostica degli accessi {#access-diagnostics}

1. Fare clic sull&#39;icona ingranaggio e scegliere **[!UICONTROL Settings]**.

   ![](assets/salesforce-diagnostics-1.png)

1. In [!UICONTROL Integrations], fare clic su **[!UICONTROL Diagnostics]**.

   ![](assets/salesforce-diagnostics-2.png)

## Scheda di riferimento per gli errori {#error-cheat-sheet}

**Errore:** API_CURRENT_DISABLED
**Categoria:** Accesso/Convalida
**Messaggio: l&#39;API** è disabilitata per questo utente
**Cosa sta succedendo:** l&#39;utente non dispone dell&#39;accesso API
**Passaggi per la risoluzione dei problemi:** [!DNL Salesforce] L&#39;amministratore deve concedere l&#39;accesso all&#39;API utente.

**Errore:** ERRORE_AUTENTICAZIONE
**Categoria:** Autenticazione
**Messaggio:** invalid_grant: errore di autenticazione
**Operazione in corso:** autenticazione non riuscita
**Procedura per la risoluzione dei problemi:** Disconnettersi da [!DNL Salesforce] e riconnettersi.

**Errore:** CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY
**Categoria:** Accesso/Convalida
**Messaggio:** {&quot;errorCode&quot;:&quot;INVALID_SESSION_ID&quot;,&quot;messaggio&quot;:&quot;Sessione scaduta o non valida&quot;}
**In corso:**

1 - Il codice del trigger non riesce a eseguire l’aggiornamento.
2 - L’utente non dispone di autorizzazioni di scrittura a livello di oggetto per l’oggetto specificato.

**Passaggi per la risoluzione dei problemi:**

1 - Errore durante la revisione del trigger.
2 - Concedere all&#39;utente l&#39;accesso in scrittura per l&#39;oggetto OPPURE disabilitare la funzione che sta tentando di scrivere sull&#39;oggetto.

**Errore:** CANNOT_UPDATE_CONVERTED_LEAD
**Categoria:** Altro
**Messaggio:** non può fare riferimento al lead convertito
**Cosa sta succedendo:** stiamo tentando di accedere a un lead convertito durante la registrazione attività più recente per contatti e lead. Ho visto anche un paio di questi per le piazzole.
**Procedura di risoluzione dei problemi:** Segnala eventuali istanze di questo al nostro [team di supporto](https://experienceleague.adobe.com/support/v2/?lang=it).

**Errore:** ENTITY_IS_LOCKED
**Categoria:** Accesso/Convalida
**Messaggio:** l&#39;entità è bloccata per la modifica
**Operazione in corso:** Il record è in un processo di approvazione in cui è bloccato da eventuali modifiche aggiuntive fino a quando non viene approvato o negato da un utente proprietario dell&#39;approvazione.
**Passaggi per la risoluzione dei problemi:** Vedi sopra.

**Errore:** EXPIRED_ACCESS
**Categoria:** Autenticazione
**Messaggio:** invalid_grant: token di accesso/aggiornamento scaduto
**Operazione in corso:** Il token di accesso o di aggiornamento è scaduto. I token scadono in base alle impostazioni di [sessione in [!DNL Salesforce]](https://salesforce.stackexchange.com/questions/10759/invalid-grant-expired-access-refresh-token-error-when-authenticating-access-via).
**Passaggi per la risoluzione dei problemi:** Sarà necessario ripetere l&#39;autenticazione. Disconnettere la connessione [!DNL Salesforce] e riconnettersi.

**Errore:** FAILED_WRITE
**Categoria:** intermittente
**Messaggio:** fine file raggiunta
**Cosa sta succedendo:** problema di prestazioni con [!DNL Salesforce], probabilmente dovuto a trigger non ottimali sul lato cliente.
**Passaggi per la risoluzione dei problemi:** La logica dei tentativi deve gestire questo problema. Se il problema persiste, rivolgiti all&#39;amministratore [!DNL Salesforce] per risolverlo.

**Errore:** FIELD_CUSTOM_VALIDATION_EXCEPTION
**Categoria:** Accesso/Convalida
**Messaggio:** Varia da cliente a cliente.
**Operazione in corso:** Impossibile eseguire una regola di convalida personalizzata per l&#39;oggetto.
**Passaggi per la risoluzione dei problemi:** Controllare la regola di convalida personalizzata che causa l&#39;errore. Trattandosi di una regola consuetudinaria, l’errore deve essere trattato una tantum.

**Errore:** FIELD_FILTER_VALIDATION_EXCEPTION
**Categoria:** Accesso/Convalida
**Messaggio:** Il valore non esiste o non corrisponde ai criteri di filtro
**Cosa sta succedendo:** dati non validi esistenti in [!DNL Salesforce] che vengono applicati al momento dell&#39;aggiornamento.
**Passaggi per la risoluzione dei problemi:** Vedi sopra.

**Errore:** FIELD_INTEGRITY_EXCEPTION
**Categoria:** Accesso/Convalida
**Messaggio:** Il paese/territorio esistente non riconosce il valore dello stato per il campo: Codice stato/provincia
**Cosa sta succedendo:** dati non validi esistenti in [!DNL Salesforce] che vengono applicati al momento dell&#39;aggiornamento.
**Passaggi per la risoluzione dei problemi:** Vedi sopra.

**Errore:** INACTIVE_ORGANIZATION
**Categoria:** Autenticazione
**Messaggio:** invalid_grant: organizzazione inattiva
**In corso:** L&#39;organizzazione [!DNL Salesforce] non è più attiva.
**Procedura per la risoluzione dei problemi:** Disconnettiti e riconnettiti da [!DNL Salesforce].

**Errore:** INACTIVE_USER
**Categoria:** Autenticazione
**Messaggio:** invalid_grant: utente inattivo
**In corso:** L&#39;utente [!DNL Salesforce] non è più attivo
**Procedura per la risoluzione dei problemi:** Disconnettiti e riconnettiti da [!DNL Salesforce].

**Errore:** INSERT_UPDATE_DELETE_NOT_ALLOWED_WHILE_MAINTENANCE
**Categoria:** intermittente
**Messaggio:** (nessun messaggio aggiuntivo)
**In corso:** l&#39;istanza [!DNL Salesforce] è in modalità di manutenzione.
**Passaggi per la risoluzione dei problemi:** Attendere il completamento della manutenzione del sistema, quindi riprovare a eseguire la registrazione.

**Errore:** INSUFFICIENTE_ACCESS_ON_CROSS_REFERENCE_ENTITY
**Categoria:** Accesso/Convalida
**Messaggio:** diritti di accesso insufficienti per l&#39;ID oggetto
**Operazione in corso:** Nessun accesso al record padre per un&#39;attività.
**Passaggi per la risoluzione dei problemi:** Vedi sopra.

**Errore:** INSUFFICIENTE_ACCESS_OR_READONLY
**Categoria:** Accesso/Convalida
**Messaggio:** diritti di accesso insufficienti per l&#39;ID oggetto
**Operazione in corso:** la registrazione attività più recente non è in grado di modificare il record specifico perché l&#39;utente non dispone dell&#39;accesso in scrittura.
**Passaggi per la risoluzione dei problemi:** Concedere all&#39;utente l&#39;accesso in [!DNL Salesforce] OPPURE disabilitare la registrazione delle attività più recenti per l&#39;oggetto per l&#39;utente.

**Errore:** INVALID_FIELD
**Categoria:** intermittente
**Messaggio:** Net::ReadTimeout
**In corso:** Timeout della richiesta. Questo è probabilmente il risultato di troppe transazioni lente.
**Passaggi per la risoluzione dei problemi:** esamina le personalizzazioni esistenti per individuare i potenziali responsabili dei problemi di latenza e/o disabilita la registrazione delle attività più recenti per uno o tutti gli oggetti per ridurre il carico.

**Errore:** INVALID_FIELD_FOR_INSERT_UPDATE
**Categoria:** Accesso/Convalida
**Messaggio:** Impossibile creare/aggiornare i campi: MSE_Relied__c. Verifica le impostazioni di protezione di questo campo.
**Operazione in corso:** gli utenti non dispongono dell&#39;accesso in scrittura ai campi personalizzati delle azioni di Sales Insight necessari per eseguire la transazione di registrazione attività più recente. È possibile che il team abbia installato il pacchetto ma non abbia attivato i campi corretti per gli utenti.
**Procedura per la risoluzione dei problemi:** [!DNL Salesforce] L&#39;amministratore deve concedere l&#39;accesso ai campi personalizzati OPPURE disattivare la registrazione delle attività più recenti.

**Errore:** INVALID_GRANT
**Categoria:** Autenticazione
**Messaggio:** invalid_grant: ip limitato
**Cosa sta succedendo:** Stiamo tentando di accedere a [!DNL Salesforce], ma sono presenti restrizioni IP che impediscono di farlo.
**Passaggi per la risoluzione dei problemi:** L&#39;amministratore [!DNL Salesforce] dovrà inserire nell&#39;elenco Consentiti i nostri IPs. Gli utenti devono contattare il supporto tecnico per ottenere gli indirizzi IP.

**Errore:** INVALID_TYPE
**Categoria:** Accesso/Convalida
**Messaggio:** CreatedDate, (SELECT Id FROM Tasks) FROM Lead WHERE E-mail=&#39;emailid&#39;^ERROR at `Row:1:Column:53sObject` type &#39;Lead&#39; non è supportato. Se tenti di utilizzare un oggetto personalizzato, assicurati di aggiungere &quot;__c&quot; dopo il nome dell’entità. Fai riferimento al tuo WSDL o alla chiamata descrittiva per i nomi appropriati
**Operazione in corso:** si sta tentando di eseguire una query su un tipo di oggetto di Salesforce a cui l&#39;utente non ha accesso. Ciò è probabilmente dovuto al fatto che l’utente non dispone del diritto di accesso all’oggetto lead.
**Passaggi per la risoluzione dei problemi:** Concedere l&#39;accesso in lettura e aggiornamento all&#39;oggetto lead in Salesforce oppure disattivare la registrazione delle e-mail e delle attività più recenti per i record lead.

**Errore:** QUERY_TIMEOUT
**Categoria:** intermittente
**Messaggio:** la richiesta di query è stata eseguita troppo a lungo
**Cosa sta succedendo:** Vedi sopra.
**Passaggi per la risoluzione dei problemi:** La logica dei tentativi deve gestire questo problema. Se il problema persiste, rivolgiti all&#39;amministratore [!DNL Salesforce] per risolverlo.

**Errore:** REQUEST_LIMIT_EXCEEDED
**Categoria:** intermittente
**Messaggio:**
1 - Limite ConcurrentPerOrgLongTxn superato
2 - Limite TotalRequests superato
3 - ConcurrentRequest
**Cosa sta succedendo:**
1 - È stato superato il limite di richieste simultanee, probabilmente a causa di un codice di attivazione inefficiente.
2 - Troppe integrazioni superano la finestra continua di 24 ore.
**Passaggi per la risoluzione dei problemi:**
1 - Verifica i trigger esistenti sugli oggetti interessati. Disattivare potenzialmente la registrazione di rollup per uno o più oggetti.
2 - Acquista altre chiamate API da [!DNL Salesforce]. Disattivare potenzialmente la registrazione di rollup per uno o più oggetti.

**Errore:** CAMPO_OBBLIGATORIO_MANCANTE
**Categoria:** Accesso/Convalida
**Messaggio:** Campi obbligatori mancanti: `[Amount_Committed_Private_Capital__c]`
**Cosa sta succedendo:** Questo generalmente accade per la registrazione delle attività più recenti. I campi personalizzati erano impostati per essere obbligatori ma contenevano valori vuoti. Ciò può verificarsi se il record è stato creato con un valore vuoto del campo personalizzato e quindi è stato reso obbligatorio. La richiesta viene applicata quando si tenta di aggiornare il record, anche se il campo personalizzato non viene toccato.
**Passaggi per la risoluzione dei problemi:** Aggiorna manualmente i valori dei campi mancanti. È quindi possibile ripetere il messaggio dalle azioni di Sales Insight.

**Errore:** SERVER_NON DISPONIBILE
**Categoria:** intermittente
**Messaggio:** server troppo occupato
**Cosa sta succedendo:** problema di prestazioni con [!DNL Salesforce], probabilmente dovuto a trigger non ottimali del cliente
**Passaggi per la risoluzione dei problemi:** La logica dei tentativi deve gestire questo problema. Se il problema persiste, rivolgiti all&#39;amministratore [!DNL Salesforce] per risolvere un problema relativo al trigger.

**Errore:** TXN_SECURITY_NO_ACCESS
**Categoria:** Accesso/Convalida
**Messaggio:** L&#39;operazione richiesta non è consentita a causa di un criterio di sicurezza nell&#39;organizzazione. Contatta l’amministratore.
**In corso:** È stato impostato un tipo di restrizione di sicurezza. Vedere l&#39;ID <https://developer.salesforce.com/forums/?id="record>&quot;
**Passaggi per la risoluzione dei problemi:** Rivolgiti al tuo amministratore [!DNL Salesforce] e scopri quale potrebbe essere la restrizione specifica.

**Errore:** IMPOSSIBILE_BLOCCARE_RIGA
**Categoria:** intermittente
**Messaggio:** impossibile ottenere l&#39;accesso esclusivo a questo record o a 1 record: &quot;ID record&quot;
**Cosa sta accadendo:** è probabile che un trigger stia causando più tentativi di accesso allo stesso record, probabilmente nel caso di un&#39;e-mail di gruppo.
**Passaggi per la risoluzione dei problemi:** La logica dei tentativi deve gestire questo problema. Se il problema persiste, rivolgiti all&#39;amministratore [!DNL Salesforce] per risolverlo.

**Errore:** ECCEZIONE_SCONOSCIUTA
**Categoria:** Altro
**Messaggio:** Si è verificata un&#39;eccezione sconosciuta
**In corso:** Eccezione non gestita in [!DNL Salesforce].
**Passaggi per la risoluzione dei problemi:** Archivia un caso con [!DNL Salesforce] e copia i valori numerici nel messaggio di errore. Il codice [!DNL Salesforce] non gestisce correttamente un errore.
