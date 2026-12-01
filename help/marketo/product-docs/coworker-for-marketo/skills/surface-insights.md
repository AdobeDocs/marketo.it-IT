---
description: Scopri come Surface Insights ti consente di porre a Coworker domande in linguaggio semplice su reporting, analisi, utilizzo delle risorse e integrità del recapito messaggi di Marketo Engage.
title: Informazioni sulla superficie
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 93860bbe8ed1d8396c0d97692fe45609932cc060
workflow-type: tm+mt
source-wordcount: '1250'
ht-degree: 1%
---
# Informazioni sulla superficie {#surface-insights}

Surface Insights consente di porre domande sui dati Marketo Engage nel linguaggio corrente tramite Coworker. Utilizzala per esplorare reporting e analisi, analizzare l’utilizzo delle risorse e delle campagne e riepilogare i risultati senza creare manualmente un rapporto o eseguire ricerche all’interno di Marketo.

>[!NOTE]
>
>Surface Insights è di sola lettura: analizza e riepiloga i dati ma non modifica lead, programmi, campagne o risorse. I risultati sono limitati alle aree di lavoro a cui puoi accedere e i dati dei rapporti vengono aggiornati ogni giorno.

## Prima di iniziare {#before-you-begin}

Assicurati che:

- Surface Insights è abilitato per l’abbonamento a Marketo Engage.
- Hai effettuato l’accesso alla sottoscrizione Marketo Engage per la quale desideri eseguire una query. Il collaboratore deve essere in grado di verificare la sessione.
- È possibile accedere alle aree di lavoro di cui si desidera analizzare i dati.

La disponibilità e le funzionalità abilitate possono variare in base all’abbonamento. Se Surface Insights o una funzionalità specifica non è disponibile, contatta l’amministratore di Marketo o il servizio di assistenza Adobe.

## Come accedervi {#how-to-access}

1. In **Il mio Marketo**, seleziona il riquadro **CX Enterprise Coworker per Marketo Engage**.

1. Nel pannello chat di Collaboratore, fai la tua domanda in un linguaggio semplice. Includi un periodo di tempo in cui è importante (ad esempio, &quot;ultimi 90 giorni&quot; o &quot;T1 2026&quot;).

1. Per richiamare esplicitamente Surface Insights, immettere `/surface-insights`.

1. Rivedi la risposta, che può includere una tabella o un grafico. Poni una domanda di follow-up per restringere o estendere l’analisi (ad esempio, &quot;Ora mostra solo i programmi dei webinar&quot; o &quot;Suddividili per mese&quot;).

## Cosa puoi chiedere {#what-you-can-ask}

Surface Insights include diversi tipi di domande. Le funzionalità disponibili dipendono dall’abbonamento.

### Reporting e analisi {#reporting-and-analytics}

Chiedi informazioni su prestazioni e recapito messaggi e-mail, programmi, canali, ricavi e il tuo database di lead. Ad esempio:

- &quot;Primi 10 messaggi e-mail in base al tasso di apertura dei clic negli ultimi 90 giorni.&quot;
- &quot;Confronta i tassi di successo tra i canali di quest’anno.&quot;
- &quot;Mostra costo per successo per i programmi del webinar.&quot;
- &quot;Quali programmi hanno influenzato di più la pipeline?&quot;
- &quot;Riepiloga il mio database di lead: commerciabile, rinuncia e non valido.&quot;
- &quot;Nuovi lead mensili negli ultimi 12 mesi&quot;.

### Ricerca risorse e campagne {#asset-and-campaign-search}

Cerca dove vengono utilizzate campagne avanzate, campi, e-mail, pagine di destinazione, moduli e snippet oppure chiedi informazioni sul loro contenuto. Questa funzionalità viene abilitata separatamente per ogni abbonamento. Se le domande sulle risorse non funzionano, chiedi all’amministratore di Marketo o al servizio di assistenza Adobe se la ricerca di risorse e campagne è abilitata.

Domande di esempio:

- &quot;Quali campagne intelligenti vengono attivate nel modulo &#39;Contattaci&#39; compilato?&quot;
- &quot;Quali campagne modificano lo stato del lead nel loro flusso?&quot;
- &quot;Dove viene utilizzato il campo Punteggio lead?&quot;
- &quot;Quali email abbiamo creato questa settimana?&quot;
- &quot;Quali pagine di destinazione menzionano ancora un dominio precedente?&quot;

### Domande personalizzate {#custom-questions}

Se un rapporto preparato non è adatto alla tua domanda, puoi creare un’analisi dai tuoi dati. Ogni analisi viene controllata prima di essere eseguita e i risultati provengono da query convalidate di sola lettura.

Ad esempio: &quot;Quale percentuale di lead da webinar a pagamento nel primo trimestre ha raggiunto MQL entro 90 giorni?&quot;

### Controlli di integrità del recapito messaggi {#deliverability-health-checks}

Chiedi un controllo di integrità del recapito messaggi per ricevere un verdetto sullo stato di recente invio. Le soglie documentate sono:

| Metrica | Soglia del verdetto |
| --- | --- |
| Percentuale mancati recapiti permanenti | **Non riuscito** al 2% o superiore |
| Percentuale reclami spam | **Non riuscito** a 0,1% o superiore |
| Tasso di annullamenti iscrizione | **Avviso** a 0,5% o superiore |
| Tasso di consegna | **Avviso** inferiore al 95% |

Ad esempio, chiedi: &quot;Esegui una verifica stato del recapito messaggi per gli ultimi 30 giorni&quot;.

## Ottieni risposte più utili {#get-more-useful-answers}

- **Specificare un periodo di tempo.** &quot;Ultimi 30 giorni&quot; o &quot;Primo trimestre 2026&quot; è più chiaro di &quot;recenti&quot;.
- **Assegna un nome all&#39;elemento desiderato.** Includi il nome dell’e-mail, del programma, del canale o della campagna quando lo conosci.
- **Richiedi un conteggio quando i risultati potrebbero essere estesi.** Ad esempio: &quot;Quante campagne di attivazione attive utilizzano Persona è creata?&quot;
- **Utilizza nomi dall&#39;interfaccia di Marketo.** Coworker comprende sia &quot;Persona&quot; che &quot;Lead&quot; nei nomi delle campagne e dei campi.
- **Verifica l&#39;aggiornamento dei dati.** I dati vengono aggiornati ogni giorno, pertanto l’attività a partire da oggi potrebbe non essere ancora visualizzata.
- **Domande sull&#39;accesso all&#39;area di lavoro.** Se non riesci ad accedere a tutte le aree di lavoro attive, chiedi informazioni su quelle a cui puoi accedere piuttosto che richiedere un rapporto per tutte le aree di lavoro.

## Accesso ai dati e limitazioni {#data-access-and-limitations}

### Accesso a Workspace {#workspace-access}

I risultati includono solo i dati delle aree di lavoro a cui è possibile accedere. Alcuni rapporti coprono tutte le aree di lavoro e sono disponibili solo per gli utenti che possono accedere a ogni area di lavoro attiva. Se non si dispone dell&#39;accesso a tutte le aree di lavoro, porre una domanda più breve che indichi il nome di un&#39;area di lavoro a cui è possibile accedere oppure chiedere a un amministratore di eseguire il report.

### Aggiornamento dei dati e date {#data-freshness-and-dates}

- I risultati riflettono l’aggiornamento giornaliero più recente; l’attività di oggi potrebbe non essere ancora visualizzata.
- I filtri per la data di creazione sono affidabili. I filtri aggiornati potrebbero non essere accurati per alcuni tipi di risorse, tra cui pagine di destinazione e snippet. Per domande quali &quot;creato questa settimana&quot;, utilizza un filtro per la data di creazione.
- Le ricerche nelle campagne non vengono filtrate in base alle modifiche recenti. Richiedi le campagne create dopo una data specificata.

### Ricerca contenuto risorsa {#asset-content-search}

La ricerca di testo all’interno delle risorse riguarda il contenuto della pagina di destinazione. Non effettua ricerche nei corpi e nei soggetti delle e-mail e non trova token di personalizzazione. Per trovare l’utilizzo del token, chiedi a quali risorse viene utilizzato un token specifico.

Se Collaboratore dice che i dati della risorsa non sono ancora disponibili, è possibile che i dati della risorsa per l’abbonamento siano ancora in fase di caricamento. Riprova più tardi o contatta il supporto Adobe.

## Risoluzione dei problemi {#troubleshooting}

| Cosa vedi | Cosa fare |
| --- | --- |
| Collaboratore: gli strumenti di reporting sono disabilitati in questo ambiente. | Surface Insights potrebbe non essere abilitato per l’abbonamento. Contatta l’amministratore di Marketo o il supporto Adobe. |
| Impossibile verificare l’accesso all’abbonamento. | Esci da Marketo Engage, accedi di nuovo e riprova. Se il problema persiste, contatta il supporto Adobe. |
| &quot;Non si dispone dell&#39;accesso all&#39;area di lavoro &#39;X&#39;.&quot; | Chiedi informazioni su un&#39;area di lavoro a cui puoi accedere oppure chiedi l&#39;accesso all&#39;amministratore. |
| &quot;Questo report non è ancora disponibile con accesso con ambito di area di lavoro.&quot; | Il report copre tutte le aree di lavoro e richiede l’accesso a ogni area di lavoro attiva. Fai una domanda più ristretta o chiedi a un amministratore di eseguirla. |
| &quot;I dati richiesti non sono disponibili&quot; o &quot;L’accesso ai dati richiesti è limitato&quot;. | I dati potrebbero non essere disponibili per l’abbonamento. Prova con un altro intervallo di tempo o contatta il supporto Adobe. |
| &quot;I dati di reporting non sono al momento disponibili.&quot; | Riprova tra qualche minuto. |
| Risorsa: viene restituita la risposta &quot;La ricerca di risorse non è abilitata per questa sottoscrizione&quot;. | Chiedi all’amministratore o al supporto Adobe di abilitare la ricerca di risorse e campagne. |
| Risultati diversi da quelli previsti. | Controlla l’intervallo di date e l’area di lavoro, conferma che i dati siano stati aggiornati e confronta i dati con lo stesso rapporto in Marketo Engage. Se la differenza persiste, contatta il supporto Adobe con la domanda e l’ora approssimativa. |

## Domande di esempio {#example-questions}

Utilizzate questi prompt come punto di partenza. Sostituisci date e nomi con valori relativi all’abbonamento a Marketo Engage.

### Prestazioni e recapito messaggi e-mail {#email-performance-and-deliverability}

- &quot;Mostrami lo stato delle e-mail degli ultimi 90 giorni&quot;.
- &quot;Primi 10 messaggi e-mail in base al tasso di apertura dei clic negli ultimi 90 giorni.&quot;
- &quot;Esegui una verifica stato recapito messaggi per gli ultimi 30 giorni.&quot;
- &quot;Mostra le percentuali di mancato recapito e reclami per dominio del destinatario.&quot;
- &quot;Quanti lead non si sono impegnati in 180 giorni?&quot;

### Programmi, canali e ricavi {#programs-channels-and-revenue}

- &quot;Quali programmi hanno ottenuto il maggior numero di clienti potenziali nell&#39;ultimo anno?&quot;
- &quot;Confronta i tassi di successo tra i canali di quest’anno.&quot;
- &quot;Mostra costo per successo per i programmi del webinar.&quot;
- &quot;Quali programmi hanno influenzato di più la pipeline?&quot;

### Database lead {#lead-database}

- &quot;Riepiloga il mio database di lead: commerciabile, rinuncia e non valido.&quot;
- &quot;Da dove vengono le mie tracce?&quot;
- &quot;Quali origini presentano le peggiori percentuali di e-mail non valide?&quot;
- &quot;Nuovi lead mensili negli ultimi 12 mesi&quot;.

### Governance di campagne, campi e risorse {#campaign-field-and-asset-governance}

- &quot;Quali campagne intelligenti vengono attivate nel modulo &#39;Contattaci&#39; compilato?&quot;
- &quot;Quali campagne modificano lo stato del lead nel loro flusso?&quot;
- &quot;Dove viene utilizzato il campo Punteggio lead?&quot;
- &quot;Quali email abbiamo creato questa settimana?&quot;
- &quot;Quali pagine di destinazione menzionano ancora un dominio precedente?&quot;
