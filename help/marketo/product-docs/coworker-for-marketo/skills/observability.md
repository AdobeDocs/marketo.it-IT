---
description: Scopri in che modo l’abilità di osservabilità di Coworker risponde a domande in linguaggio semplice su elenchi, persone, e-mail, campagne e attività di sincronizzazione CRM in Marketo Engage.
title: Osservabilità
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 0785c266cefb455e6ae0d78426837de97bd552fc
workflow-type: tm+mt
source-wordcount: '1160'
ht-degree: 0%
---
# Osservabilità {#observability}

Poni domande in linguaggio semplice per comprendere l’attività nell’ambiente Marketo Engage, ad esempio cosa ha cambiato il campo di una persona, perché una campagna ha agito o meno, come un utente è entrato in un elenco, se è stata consegnata un’e-mail o cosa è pianificata l’esecuzione.

## Informazioni sull’abilità di osservabilità {#about-the-observability-skill}

L’abilità di osservabilità è disponibile dalla barra chat di Coworker su una pagina Marketo. Seleziona una ricetta di abilità corrispondente e la esegue una volta. La ricetta legge i dati di Marketo tramite gli strumenti `marketo-mcp`, gestisce il paging e il conteggio e restituisce un risultato compatto che l&#39;agente potrà spiegare.

Le risposte identificano le cause dal record attività, ad esempio una campagna, un&#39;origine come un&#39;importazione, un&#39;API, una sincronizzazione CRM o un modulo, un utente Marketo o un motivo registrato. L&#39;abilità non indovina. In **Modalità di risposta**, ogni risposta mostra il passaggio di abilità, il comando e le chiamate dello strumento utilizzate.

## Aspetti da considerare {#things-to-note}

- **Sola lettura:** L&#39;abilità legge e spiega i dati, ma non modifica i dati di Marketo.
- **Cronologia attività:** Marketo conserva l&#39;attività per circa 90 giorni. Le modifiche precedenti potrebbero non essere visibili; la risposta lo rileva quando la finestra temporale è importante.
- **Fuso orario:** volte le risposte sono in UTC. La barra di chat può visualizzarli nel fuso orario locale.
- **Tempo di risposta:** la maggior parte delle risposte richiede alcuni secondi di tempo per l&#39;utilità. L’elenco di aggiunte e rimozioni per settimana può richiedere circa 20 secondi.

## Informazioni utili {#what-you-can-investigate}

| Area | Domande che puoi fare | Esempio del risultato |
| --- | --- | --- |
| **Elenchi** | Se esiste un elenco statico; elenchi creati durante un periodo; dettagli dell’elenco e numero di membri; chi è in un elenco; aggiunte e rimozioni nel tempo; e come sono state aggiunte le persone. | Un conteggio di membri, una tabella settimanale di aggiunte/rimozioni o aggiunte raggruppate per campagna, importazione e API. |
| **Persone** | Chi o cosa ha modificato un campo; perché è cambiato un punteggio; come una persona è stata creata o aggiunta a un elenco; stato di annullamento dell’iscrizione e dell’e-mail non valido; se è stato elaborato un riempimento di modulo; e chi ha eliminato le persone. | La campagna e l’azione di flusso che ha modificato un campo, con l’ora e l’origine. |
| **E-Mail** | Se un’e-mail è stata inviata a una persona, consegnata o non recapitata, perché è stata recapitata e perché è stata inviata più di una volta. | Dettagli della consegna o del mancato recapito e, se disponibile, il motivo del rifiuto registrato. |
| **Campagne** | Perché una campagna ha agito o ha saltato una persona; che attivano il trigger; regole della campagna e criteri non soddisfatti; raggiungimento dell’ultimo passaggio di flusso; tempo impiegato per l’azione della campagna; cosa accade dopo un passaggio di attesa; e esecuzioni pianificate. | Perché una persona ha trovato un trigger ma non è stata eseguita di nuovo, ad esempio una regola di qualificazione. |
| **Sincronizzazione CRM** | Indica se l&#39;integrazione con Salesforce crea ancora le persone e quando è arrivata l&#39;ultima persona. | Indica se una persona è stata creata, quando è arrivato l&#39;ultimo e i risultati sono raggruppati per Lead Source. |
| **Importazioni, API e integrazioni** | Errori del webhook durante una finestra temporale, inclusi errori e campagne correlate. | Errori raggruppati per errore e campagna o conferma che non ne è stato trovato nessuno nel periodo richiesto. |

## Come usare {#how-to-use}

1. In Marketo Engage, fai clic sull&#39;icona **Collaboratore** per accedere alla barra di chat di Collaboratore.

   ![](assets/observability-1.png)

1. Fai una domanda in linguaggio semplice. Includi la persona, la campagna, l’elenco o il nome o l’ID e-mail esatti, quando possibile.

1. Rivedi la risposta e i relativi **Dettagli della risposta** per visualizzare il passaggio di abilità, il comando e le chiamate allo strumento.

1. Se hai bisogno di maggiori dettagli, segui questa pagina. Le risposte possono offrire informazioni correlate, ad esempio i passaggi di flusso di una campagna.

>[!TIP]
>
>I prompt contrassegnati come **(Apri prima l&#39;elenco)** utilizzano l&#39;elenco aperto accanto alla chat. Apri l’elenco pertinente prima di chiedere.

## Esempi di prompt {#example-prompts}

Sostituire il testo tra parentesi con valori personalizzati. Se possibile, utilizza nomi, ID, campi e finestre temporali esatti.

### Elenchi {#lists}

- Esiste un elenco statico denominato &quot;[nome elenco]&quot;?
- Quali elenchi statici sono stati creati in [mese]?
- Apri l&#39;elenco [ID elenco] in Marketo.
- Mi mostri questo elenco. **(Aprire prima l&#39;elenco)**
- Quante persone ci sono in questa lista? **(Aprire prima l&#39;elenco)**
- Chi c&#39;è su questa lista? **(Aprire prima l&#39;elenco)**
- Chi è stato aggiunto o rimosso da questo elenco dopo [data], per settimana? **(Aprire prima l&#39;elenco)**
- In che modo le persone sono entrate in questo elenco: quali campagne, importazioni o chiamate API le hanno aggiunte? **(Aprire prima l&#39;elenco)**

### People {#people}

- Chi ha cambiato il [campo] per [indirizzo e-mail] e qual è stata l&#39;origine?
- Perché il punteggio lead di [indirizzo e-mail] è aumentato di [numero]?
- Quale sistema ha modificato l&#39;ultima volta il [campo] per [indirizzo e-mail]: una sincronizzazione CRM, un&#39;importazione, un modulo o l&#39;API?
- Come è stato creato [indirizzo e-mail]: tramite un modulo, un&#39;importazione, l&#39;API o una sincronizzazione CRM?
- Perché è stato aggiunto [l&#39;indirizzo e-mail] all&#39;elenco [nome elenco]?
- La persona [ID persona] è stata annullata o l&#39;indirizzo e-mail contrassegnato non è valido?
- Il modulo di [indirizzo e-mail] è stato compilato? Quale campagna è stata attivata?
- Chi ha eliminato persone negli ultimi 90 giorni e quando?

### E-mail {#emails}

- L&#39;e-mail &quot;[nome e-mail]&quot; è stata inviata alla persona [ID persona] ed è stata recapitata o non è stata recapitata?
- Perché la persona [ID persona] ha ricevuto l&#39;e-mail &quot;[nome e-mail]&quot; [numero] volte il [data]?
- Perché l&#39;e-mail &quot;[nome e-mail]&quot; inviata alla persona [ID persona] non è stata recapitata?

>[!TIP]
>
>Se il nome e-mail utilizza il formato `Program.Email` di Marketo, potrebbe essere necessario riprovare a utilizzare il nome o l&#39;ID dell&#39;e-mail o chiederti di scegliere tra le e-mail corrispondenti. L’indicazione dell’ID e-mail all’inizio può evitare questa ambiguità.

### Campagne {#campaigns}

- Perché &quot;[nome campagna]&quot; ha agito su [indirizzo e-mail]? Quale trigger è stato attivato?
- Perché &quot;[nome campagna]&quot; non ha agito su [indirizzo e-mail] quando hanno [azione] la seconda volta?
- Perché [email A] si è qualificato per &quot;[campaign name]&quot; ma [email B] no?
- Quali sono le regole per &quot;[nome campagna]&quot; e quali non soddisfano [indirizzo e-mail]?
- Perché &quot;[nome campagna]&quot; ha saltato [indirizzo e-mail] la seconda volta? Si trattava della regola di qualificazione o dei limiti di comunicazione?
- Quale passaggio di &quot;[nome campagna]&quot; ha raggiunto [l&#39;indirizzo e-mail] l&#39;ultima volta e quando?
- Per quanto tempo dopo la compilazione del modulo da parte di [indirizzo e-mail], &quot;[nome campagna]&quot; ha agito su di essi?
- Il passaggio successivo per [indirizzo e-mail] in &quot;[nome campagna]&quot; è un&#39;attesa e quando deve terminare?
- Sono state eseguite tutte le campagne batch pianificate per oggi?
- Quali campagne sono pianificate per l’esecuzione nei prossimi 7 giorni?

### Sincronizzazione, importazioni e integrazioni CRM {#crm-sync-imports-and-integrations}

- L&#39;integrazione con Salesforce crea ancora nuove persone? Quando è arrivato l&#39;ultimo?
- Quali webhook non sono riusciti nelle ultime [numero] ore, con quali errori e in quali campagne?

## Ottieni risposte migliori {#get-better-answers}

- **Assegna un nome alla persona e alla campagna.** Utilizza l’indirizzo e-mail o l’ID della persona e il nome esatto della campagna. Questo aiuta a rispondere alla domanda in una nuova chat da qualsiasi pagina.
- **Specificare il campo o la finestra temporale.** Ad esempio, chiedi di `Lead Status`, &quot;dal 7 agosto&quot; o &quot;dagli ultimi 90 giorni&quot;.
- **Chiedi la causa.** Domande come &quot;perché&quot; e &quot;quale sistema&quot; aiutano a identificare la sorgente registrata nell’attività.
- **Segui i dettagli offerti.** Se la risposta offre informazioni correlate, come passaggi del flusso della campagna, richiedila.
- **Controlla le note &quot;Modifiche dopo&quot;.** Alcune risposte cambiano dopo una data nota, ad esempio quando termina un passaggio di attesa.
