---
description: Scopri in che modo la migrazione di AWS influisce sull’abbonamento a Marketo Engage, compresi la pianificazione, l’impatto previsto sui servizi e i passaggi di preparazione consigliati.
title: Migrazione AWS
feature: Getting Started
exl-id: a4bb6c23-ec63-43ec-9fbe-b1cb3928f233
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
source-git-commit: 3d6924894c5de2b13e55051eb7cb8a7544304e8a
workflow-type: tm+mt
source-wordcount: '1459'
ht-degree: 5%
---
# Migrazione AWS {#aws-migration}

Nei prossimi mesi, tutti gli abbonamenti Marketo Engage verranno migrati da un data center privato al cloud pubblico AWS per migliorare l’affidabilità, la scalabilità e la velocità.

Riceverai un&#39;e-mail e una notifica in-app circa 30 giorni prima della [migrazione](#identify). Utilizza questa guida per preparare.

## Azioni consigliate {#actions}

Durante la finestra di migrazione, tutti i servizi Marketo Engage non saranno disponibili. Per mitigare l’impatto sull’azienda, consigliamo di effettuare le seguenti operazioni.

* **Evita di creare o aggiornare lead/persone** o di eseguire processi che modificano i record Persona.

* **Non attivare i processi di follow-on**, poiché tutte le campagne pianificate verranno sospese.

* **Disattivare temporaneamente le integrazioni** che inviano o ricevono dati da o verso Marketo Engage.

* **Evita di eseguire** importazioni o esportazioni di dati o qualsiasi campagna principale di generazione di lead/persone.

* **Rivedi e aggiorna i inserisce nell&#39;elenco Consentiti di accesso, accesso API, invio di e-mail, tracciamento web e integrazioni (come sincronizzazione CRM e webhook) per i IP di accesso**.

* **Aggiungi nuovi indirizzi IP** e mantieni invariati gli IP correnti. Vedi la [tabella seguente](#ip-addresses) per gli indirizzi IP da aggiungere.

## Impatto previsto sui servizi {#impacts}

Gli impatti riportati di seguito non richiedono alcuna azione da parte tua.

* **Le integrazioni CRM e i servizi LaunchPoint** verranno disabilitati, ma dovrebbero riprendere automaticamente in seguito.
* **Le pagine di destinazione, i moduli e la raccolta dati** non saranno disponibili e verrà visualizzato un messaggio di manutenzione (vedere di seguito).

  ![Invia un messaggio ai clienti quando accedono alle pagine di destinazione di Marketo Engage durante il periodo di inattività](assets/maintenance-in-progress.png)

>[!IMPORTANT]
>
>Se utilizzi [moduli esterni](/help/marketo/product-docs/demand-generation/forms/form-actions/embed-a-form-on-your-website.md){target="_blank"} e desideri evitare di perdere i dati di invio dei moduli raccolti mentre Marketo Engage non è disponibile durante la finestra di migrazione, contatta il [Supporto Adobe](https://experienceleague.adobe.com/it/support){target="_blank"} **almeno due giorni lavorativi** in anticipo e fornisci l&#39;ID modulo e l&#39;ID Munchkin dell&#39;abbonamento.

## Identificazione del centro dati/pod {#identify}

Prima di esaminare la pianificazione seguente, [scopri come identificare](/help/marketo/getting-started/things-to-know/system-status-notifications.md#identify){target="_blank"} il centro dati e il pod/server in cui si trova la sottoscrizione.

## Pianificazione {#schedule}

Le nuove date e le informazioni relative al centro dati/pod vengono aggiunte o modificate periodicamente, pertanto è necessario monitorare questa pianificazione per eventuali aggiornamenti. Non è possibile rinunciare o richiedere di spostare la migrazione a una data diversa.

Se per qualche motivo una migrazione non ha esito positivo, riceverai una notifica e Adobe la ripianifica.

+++Pianificazione 2026

### luglio 2026 {#july-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data center/pod</th>
   <th style="width:25%">Ora</th>
   <th style="width:25%">Stato</th>
  </tr>
  <tr>
   <td>8 luglio 2026</td>
   <td>AB69<br>
   AB64</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Completato<br>
   Completato</td>
  </tr>
  <tr>
   <td>9 luglio 2026</td>
   <td>AB70</td>
   <td>17:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>11 luglio 2026</td>
   <td>AB46</td>
   <td>10:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>13 luglio 2026</td>
   <td>NLD101</td>
   <td>10:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>15 luglio 2026</td>
   <td>NLD102<br>
   NLD104</td>
   <td>10:00 PDT<br>
   11:00 PDT</td>
   <td>Completato<br>
   Completato</td>
  </tr>
  <tr>
   <td>17 luglio 2026</td>
   <td>NLD103<br>
   NLD105</td>
   <td>10:00 PDT<br>
   11:00 PDT</td>
   <td>Completato<br>
   Completato</td>
  </tr>
  <tr>
   <td>21 luglio 2026</td>
   <td>AB54</td>
   <td>17:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>23 luglio 2026</td>
   <td>AB48</td>
   <td>17:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>31 luglio 2026</td>
   <td>AB43</td>
   <td>15:00 PDT</td>
   <td>Completato</td>
  </tr>
  </tbody>
</table>

### Agosto 2026 {#aug-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data center/pod</th>
   <th style="width:25%">Ora</th>
   <th style="width:25%">Stato</th>
  </tr>
  <tr>
   <td>12 agosto 2026</td>
   <td>AB61<br>
   AB17</td>
   <td>15:00 PDT<br>
   16:00 PDT</td>
   <td>Completato<br>
   Completato</td>
  </tr>
  <tr>
  <td>13 agosto 2026</td>
   <td>AB68</td>
   <td>16:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>20 agosto 2026</td>
   <td>AB42</td>
   <td>17:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>26 agosto 2026</td>
   <td><i>AB40</i><br>
   AB50</td>
   <td><i>17:00 PDT</i><br>
   18:00 PDT</td>
   <td><i>Posticipato (data da definire)</i><br>
   Completato</td>
  </tr>
  <tr>
   <td>28 agosto 2026</td>
   <td><i>AB53</i><br>
   AB56</td>
   <td><i>15:00 PDT</i><br>
   16:00 PDT</td>
   <td><i>Posticipato (data da definire)</i><br>
   Completato</td>
  </tr>
  </tbody>
</table>

### Settembre 2026 {#sep-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data center/pod</th>
   <th style="width:25%">Ora</th>
   <th style="width:25%">Stato</th>
  </tr>
  <tr>
   <td>8 settembre 2026</td>
   <td>AB01<br>
   AB02</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Completato<br>
   Completato</td>
  </tr>
  <tr>
   <td>10 settembre 2026</td>
   <td>AB03</td>
   <td>17:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>15 settembre 2026</td>
   <td>AB05</td>
   <td>17:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>17 settembre 2026</td>
   <td>AB07</td>
   <td>17:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>22 settembre 2026</td>
   <td>AB09</td>
   <td>17:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>25 settembre 2026</td>
   <td><i>AB10</i><br>
   AB11</td>
   <td><i>16:00 PDT</i><br>
   17:00 PDT</td>
   <td><i>Posticipato (data da definire)</i><br>
   Completato</td>
  </tr>
  <tr>
   <td>29 settembre 2026</td>
   <td><i>AB14</i></td>
   <td><i>18:00 PDT</i></td>
   <td><i>Posticipato (data da definire)</i></td>
  </tr>
  </tbody>
</table>

### Ottobre 2026 {#oct-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data center/pod</th>
   <th style="width:25%">Ora</th>
   <th style="width:25%">Stato</th>
  </tr>
  <tr>
   <td>1 ottobre 2026</td>
   <td>AB16</td>
   <td>18:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>9 ottobre 2026</td>
   <td>AB19<br>
   AB22</td>
   <td>16:00 PDT<br>
   17:00 PDT</td>
   <td>Completato<br>
   Completato</td>
  </tr>
  <tr>
   <td>16 ottobre 2026</td>
   <td>AB23</td>
   <td>16:00 PDT</td>
   <td>Completato</td>
  </tr>
   <tr>
   <td>21 ottobre 2026</td>
   <td>AB38</td>
   <td>17:00 PDT</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>22 ottobre 2026</td>
   <td>AB51<br>
   AB52</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Completato<br>
   Completato</td>
  </tr>
  <tr>
   <td>28 ottobre 2026</td>
   <td>AB15<br>
   AB25</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Completato<br>
   Completato</td>
  </tr>
  </tbody>
</table>

### Novembre 2026 {#nov-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data center/pod</th>
   <th style="width:25%">Ora</th>
   <th style="width:25%">Stato</th>
  </tr>
  <tr>
   <td>6 novembre 2026</td>
   <td>AB18</td>
   <td>16:00 PST</td>
   <td>Completato</td>
  </tr>
  <tr>
   <td>18 novembre 2026</td>
   <td><i>SJ14</i></td>
   <td><i>17:00 PST</i></td>
   <td><i>Posticipato (data da definire)</i></td>
  </tr>
  <tr>
   <td>20 novembre 2026</td>
   <td>AB44<br>
   SJ38</td>
   <td>17:00 PST<br>
   18:00 PST</td>
   <td>Completato<br>
   Completato</td>
  </tr>
  </tbody>
</table>

+++

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data center/pod</th>
   <th style="width:25%">Ora</th>
   <th style="width:25%">Stato</th>
  </tr>
  <tr>
   <td>14 gennaio 2027</td>
   <td>SJ01<br>
   ABQ</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Secondo pianificazione<br>
   Nei tempi previsti</td>
  </tr>
  <tr>
   <td>20 gennaio 2027</td>
   <td>AB04<br>
   SJ19</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Secondo pianificazione<br>
   Nei tempi previsti</td>
  </tr>
  <tr>
   <td>22 gennaio 2027</td>
   <td>SJ27<br>
   AB21</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Secondo pianificazione<br>
   Nei tempi previsti</td>
  </tr>
  <tr>
   <td>27 gennaio 2027</td>
   <td>SJ03<br>
   AB12</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Secondo pianificazione<br>
   Nei tempi previsti</td>
  </tr>
  <tr>
   <td>29 gennaio 2027</td>
   <td>SJ39<br>
   SJ29</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>Secondo pianificazione<br>
   Nei tempi previsti</td>
  </tr>
  </tbody>
</table>

## Indirizzi IP da aggiungere {#ip-addresses}

Se l&#39;organizzazione utilizza un elenco Consentiti di IP, un firewall, un elenco di controllo di accesso, un gruppo di sicurezza o qualsiasi altro server o servizio di terze parti configurato per accettare connessioni da Marketo Engage, rivolgersi al reparto IT per aggiungere gli indirizzi IP elencati nella tabella seguente per il centro dati.

<table>
<tbody>
<tr>
  <th style="width:25%">Data center</th>
  <th style="width:75%">Indirizzi IP</th>
</tr>
<tr>
  <td>AB</td>
  <td>54.160.246.246<br>
  54.237.141.197<br>
  52.20.211.99</td>
</tr>
<tr>
  <td>NLD</td>
  <td>34.247.24.245<br>
18.200.201.81<br>
54.220.138.65</td>
</tr>
<tr>
  <td>SJ</td>
  <td>54.212.167.17<br>
35.165.244.220<br>
44.235.171.179</td>
</tr>
</tbody>
</table>

## Aggiornamenti e supporto {#support}

Per informazioni aggiornate, aggiungi un segnalibro a questa pagina.

Per gli aggiornamenti sullo stato, puoi [abbonarti per riceverli](https://experienceleague.adobe.com/it/docs/marketo/using/getting-started/things-to-know/system-status-notifications){target="_blank"} all&#39;inizio e al completamento della migrazione. Puoi anche visitare [status.adobe.com](https://status.adobe.com/it){target="_blank"} durante la finestra di migrazione.

In caso di domande, contatta il supporto Adobe tramite il portale di supporto in Admin Console o [Experience League](https://experienceleague.adobe.com/it/support){target="_blank"}.

## Domande frequenti {#faq}

**Dove sono memorizzati i dati?**

Tutti i dati utente di Marketo vengono memorizzati su Amazon Web Services (AWS). Marketo ha trasferito la propria infrastruttura dai data center fisici di proprietà alla piattaforma cloud di livello enterprise di AWS.

**Dove vengono memorizzati i dati personali in modo specifico?**

I dati personali vengono memorizzati in Amazon Aurora, il servizio di database relazionale completamente gestito di AWS. Aurora replica i dati in sei modi in tre aree di disponibilità separate all&#39;interno dell&#39;area AWS per proteggere i dati personali da guasti hardware, deterioramento dello storage ed eventi dell&#39;infrastruttura localizzata.

**A chi appartiene l&#39;ambiente di archiviazione?**

L&#39;infrastruttura di storage è di proprietà e gestita da Amazon Web Services (AWS). Adobe (Marketo) opera come cliente di AWS secondo un modello di responsabilità condivisa: AWS è responsabile della sicurezza e della disponibilità dell’infrastruttura sottostante, mentre Adobe è responsabile della sicurezza dei dati e delle applicazioni in esecuzione al suo interno.

**Quali sono i dettagli completi su produzione, percorsi di backup/ripristino di emergenza e tecnologia di storage?**

Marketo utilizza Amazon Aurora, un motore di database relazionale nativo per il cloud completamente gestito da AWS, come tecnologia di database primaria. Aurora separa il calcolo e lo storage, replicando automaticamente i dati in sei modi in tre aree di disponibilità all&#39;interno dell&#39;area di produzione e richiedendo un quorum di quattro copie per confermare qualsiasi operazione di scrittura.

Aurora esegue inoltre backup continui e automatici su Amazon S3 in tempo reale, consentendo il ripristino point-in-time (PITR) in qualsiasi secondo all&#39;interno della finestra di conservazione configurata.

Al momento, l&#39;implementazione di Marketo per Aurora opera all&#39;interno di un&#39;unica area geografica AWS, senza replica tra aree geografiche diverse. I dati di produzione rimangono all&#39;interno dell&#39;infrastruttura regionale designata e il ripristino di emergenza viene fornito tramite la ridondanza dello storage AZ multiplo di Aurora e backup continui, anziché il failover geografico su un&#39;area secondaria. Questo aspetto può essere ulteriormente valutato con la maturazione dell’infrastruttura AWS di Marketo.

**Come vengono gestiti gli annullamenti degli abbonamenti durante il periodo di inattività?**

Gli abbonamenti standard e quelli annullati dagli elenchi (dai client e-mail) vengono ancora ricevuti e verranno elaborati poco dopo la migrazione.

**Esistono alternative alla sospensione delle campagne?**

Sì. Se desideri impedire alle persone di avanzare ma non perdere i dati in arrivo, considera queste opzioni:

* Aggiungi un passaggio di scelta: invece di disabilitare la campagna, lasciala attiva ma aggiungi un [passaggio del flusso di attesa](https://experienceleague.adobe.com/it/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/wait/wait-overview){target="_blank"} o un passaggio immediato &quot;Non eseguire nulla&quot; nella parte superiore del flusso. Imposta una [regola di scelta](https://experienceleague.adobe.com/it/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/use-add-choice-in-a-flow-step){target="_blank"} che indirizza le persone in questo stato di pausa, quindi aggiorna le regole di scelta quando sei pronto.
* Rimuovi dal flusso: se alcune persone sono già entrate nella campagna ma è necessario arrestarne l&#39;avanzamento, utilizza l&#39;azione [Rimuovi dal flusso](https://experienceleague.adobe.com/it/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/remove-from-flow){target="_blank"} per estrarle senza disabilitare definitivamente il trigger della campagna.
* Alternativa batch: se non hai bisogno di instradamenti o risposte istantanei e desideri semplicemente elaborare le persone durante la notte o a intervalli pianificati, puoi convertire le campagne trigger in campagne batch.
