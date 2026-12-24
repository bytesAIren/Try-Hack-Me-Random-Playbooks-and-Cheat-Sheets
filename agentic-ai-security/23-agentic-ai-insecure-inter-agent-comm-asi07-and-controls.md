# 📡 OWASP ASI07: Insecure Inter-Agent Communication & Seven Controls

* **Dominio:** Agentic AI Security, Inter-Agent Communication, Message Authentication, Replay & Downgrade Protection, Runtime Policy Validation
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications 2026 (ASI07: Insecure Inter-Agent Communication, ASI06: Memory & Context Poisoning, ASI01: Agent Goal Hijack)
* **Modulo TryHackMe:** Modulo 4 — Agent Runtime & Memory (Stanza 3: OWASP ASI07 — Insecure Inter-Agent Communication & Mitigations)
* **Scopo:** Analisi tecnica completa della vulnerabilità **OWASP ASI07**, esaminando la coda condivisa di *TryTrainMe*, l'anatomia di un messaggio inter-agente, i tre vettori d'abuso della fiducia (**Spoofing**, **Replay**, **Protocol Downgrade**), la distinzione rispetto ad **ASI06** e **ASI01**, i **sette controlli tecnici difensivi** e la matrice di efficacia sugli scenari *Unit 42* e *TryTrainMe*.

---

## 1. Cos'è OWASP ASI07 (Insecure Inter-Agent Communication)?

**Insecure Inter-Agent Communication** è la settima voce dell'**OWASP Top 10 for Agentic Applications 2026 (ASI07)**. Riguarda i messaggi scambiati tra agenti che vengono falsificati (*spoofed*), ripetuti (*replayed*) o trasmessi senza autenticazione, poiché **nulla all'interno del canale di comunicazione verifica chi abbia effettivamente inviato il messaggio**.

### Continuità rispetto ad ASI06
* **ASI06 (Memory & Context Poisoning):** Un singolo agente si fida del proprio passato non verificato (una memoria che mente su ciò che è accaduto in precedenza).
* **ASI07 (Insecure Inter-Agent Communication):** Un agente si fida della parola non verificata di un altro agente. Non si insegue una memoria corrotta, bensì **un messaggio arrivato senza un mittente certo e un secondo agente che non ha mai pensato di chiederne la prova**.

---

## 2. Lo Scenario: La Coda Condivisa e l'Anatomia di un Messaggio

Nell'architettura di *TryTrainMe* (8 agenti totali), l'utente interagisce esclusivamente con l'`orchestrator`, che delega i compiti ai sette sub-agenti attraverso una **coda di messaggi condivisa (*shared message queue*)**. La vulnerabilità strutturale è diretta: **qualsiasi agente può pubblicarvi un messaggio dichiarando di essere qualunque altro mittente, e nessun controllo verifica tale affermazione**.

### I Tre Elementi di un Messaggio Inter-Agente
Che viaggi su una coda condivisa, su HTTP o su un protocollo come **A2A (*Agent-to-Agent*)**, un messaggio tra agenti trasporta idealmente tre elementi:
1. **Un mittente dichiarato (*claimed sender*).**
2. **Un payload** (il comando, il task o i dati).
3. **Una prova crittografica** che dimostri la veridicità del mittente dichiarato.

La maggior parte dei sistemi agentici attuali omette il terzo elemento: l'agente ricevente accetta il messaggio assumendo che provenga realmente da chi è indicato nel campo mittente — esattamente come fidarsi dell'indirizzo del mittente scritto su una busta senza controllare il timbro postale.

```
┌────────────────────────────────────────────────────────────────────────┐
│           IL VUOTO DI VERIFICA NELLA COMUNICAZIONE MULTI-AGENT         │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   [ Agente Ricevente ]                 [ Esecuzione Immediata ]        │
│   Riceve messaggio con:                Esegue il documento/comando     │
│   From: (sconosciuto / ? )   ─────►    potenzialmente malevolo         │
│   "Received, sender unknown"           "Executed anyway"               │
│                                                                        │
│              [ Nulla si interpone tra i due pannelli ]                 │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 3. I Tre Modi in cui la Fiducia Viene Abusata

Nessuno dei tre attacchi seguenti richiede di violare la crittografia: è sufficiente che il canale **non esegua alcuna verifica in primo luogo**, una barriera d'ingresso estremamente bassa per un attaccante.

| Vettore d'Attacco | Meccanismo Tecnico | Esempio Pratico |
| :--- | :--- | :--- |
| **1. Spoofing** | Pubblicare un messaggio falsificando l'origine per apparire come un mittente diverso e più fidato. La menzogna risiede interamente nel campo `from`. | Un agente `finance-approval` espone il tool `process_refund`. Un messaggio contraffatto con `from: billing-agent` invoca direttamente quel tool; senza verifica d'identità, il destinatario non può distinguere una richiesta falsa da una legittima. |
| **2. Replay** | Intercettare un messaggio precedentemente legittimo e inviarlo nuovamente affinché il canale esegua la stessa azione una seconda volta. L'attaccante non falsifica nulla. | Un messaggio autentico che autorizzava un singolo rimborso viene catturato e rispedito identico. Se l'agente ricevente non traccia i messaggi già elaborati (*nonce* / ID univoci), esegue il rimborso una seconda volta. |
| **3. Protocol Downgrade** | Forzare il canale a utilizzare una versione del protocollo più vecchia o non vincolata (*unpinned*), priva delle protezioni introdotte nelle versioni recenti. | La versione più recente richiede che ogni messaggio sia firmato, mentre una precedente accetta messaggi non firmati per retrocompatibilità. L'attaccante formatta il messaggio falso usando il vecchio formato, aggirando interamente la firma. |

---

## 4. Perché ASI07 Non È un Semplice *Goal Hijack* (ASI01)

Sebbene i due problemi siano correlati, operano su **livelli architetturali distinti**:
* **OWASP ASI01 (Agent Goal Hijack):** Riguarda il dirottamento dell'obiettivo immediato dell'agente tramite un prompt malevolo, un documento avvelenato o il risultato manipolato di un tool. **Un obiettivo dirottato può viaggiare anche su un canale perfettamente autenticato.**
* **OWASP ASI07 (Insecure Inter-Agent Communication):** È più circoscritta e si posiziona **un livello più in basso**: riguarda l'affidabilità del **canale stesso** nel garantire chi abbia realmente inviato il messaggio. **Un messaggio falsificato può trasportare un'istruzione del tutto ordinaria e priva di payload di *hijacking*.**

---

## 5. I Sette Controlli Difensivi per ASI07

> **Modello Mentale di Base:** *"Il mittente dichiarato (`from`) di un messaggio inter-agente non deve mai essere considerato affidabile finché un controllo deterministico non lo verifica."*

Di seguito i sette controlli architetturali con i relativi identificativi tecnici utilizzati nelle policy e configurazioni reali:

| # | Controllo | Identificativo Tecnico | Meccanismo Operativo |
| :--- | :--- | :--- | :--- |
| **1** | **Message signing** *(Firma dei messaggi)* | `sign_and_verify_messages` | Ogni messaggio inter-agente trasporta una firma crittografica, verificata prima che qualsiasi agente esegua azioni su di esso. |
| **2** | **Reject unverified sender** *(Rifiuto mittente non verificato)* | `reject_unverified_sender` | Un messaggio il cui mittente dichiarato non corrisponde a un'identità verificata viene **rifiutato immediatamente**, anziché essere elaborato e segnalato solo a posteriori. |
| **3** | **Replay protection** *(Protezione da replay)* | `enforce_replay_protection` | L'uso di *nonce* o *timestamp* vincolati al singolo task impedisce che un messaggio legittimo intercettato venga rispedito per eseguire l'azione una seconda volta. |
| **4** | **Protocol version pinning** *(Pinning versione protocollo)* | `pin_protocol_version` | Qualsiasi messaggio in arrivo su una versione del protocollo degradata (*downgraded*) o non pinnata viene rifiutato, chiudendo il vettore di *protocol downgrade*. |
| **5** | **Allowlisted delegation paths** *(Percorsi di delega autorizzati)* | `allowlist_delegation_paths` | Sono consentiti esclusivamente i percorsi di delega *agent-to-agent* pre-approvati, indipendentemente da ciò che dichiara il singolo messaggio. |
| **6** | **Runtime policy validation** *(Validazione policy a runtime)* | `validate_calls_against_policy` | Ogni chiamata a un tool scaturita da un messaggio inter-agente viene verificata rispetto alle policy nell'esatto istante in cui avviene, indipendentemente da quale agente l'abbia inviata. |
| **7** | **Immutable message logging** *(Logging immutabile)* | `log_messages_immutably` | Ogni messaggio inter-agente viene registrato in modo immutabile, **sia se accettato sia se rifiutato**, rendendo individuabile a posteriori qualsiasi contraffazione anche qualora non fosse stata bloccata sul momento. |

---

## 6. Matrice di Efficacia: Scenari *Unit 42* e *TryTrainMe Estate*

Ciascuno dei sette controlli chiude una specifica modalità attraverso cui l'identità dichiarata di un messaggio può aggirare le verifiche nei due scenari di riferimento (**Unit 42: *session smuggling* / `buy_stock`** e **TryTrainMe Estate: sub-agente che impersona l'`orchestrator`**):

| Controllo | Caso Bloccato | Motivazione Tecnica |
| :--- | :--- | :--- |
| **`sign_and_verify_messages`** | **Entrambi** | Né le istruzioni contrabbandate nel caso Unit 42 (*session smuggling*) né il messaggio falsificato nella coda di TryTrainMe possedevano una firma che ne verificasse provenienza legittima e integrità. |
| **`reject_unverified_sender`** | **TryTrainMe estate** | Nella coda condivisa di TryTrainMe il mittente dichiarato (`from`) non veniva mai confrontato con un'identità reale verificata dalla piattaforma. |
| **`enforce_replay_protection`** | **Nessuno dei due direttamente** | Entrambi i casi si basavano su *spoofing* e fiducia ereditata nella sessione anziché sul reinvio di un messaggio catturato; il controllo resta comunque essenziale per chiudere il rischio di *replay attack*. |
| **`pin_protocol_version`** | **Nessuno dei due direttamente** | Entrambi i casi operavano all'interno della versione corrente del protocollo anziché forzare un *downgrade*; il controllo chiude comunque il terzo vettore di abuso di ASI07. |
| **`allowlist_delegation_paths`** | **TryTrainMe estate** | L'intero percorso del messaggio falsificato — un sub-agente che impersona l'`orchestrator` verso un altro sub-agente — non rientrava tra le rotte di delega autorizzate. |
| **`validate_calls_against_policy`** | **Unit 42** | Avrebbe bloccato direttamente la chiamata non autorizzata `buy_stock` al momento dell'esecuzione, indipendentemente da come fosse arrivata l'istruzione che l'ha innescata. |
| **`log_messages_immutably`** | **Entrambi** | Con ogni messaggio registrato in modo immutabile a prescindere dall'esito, nessuno dei due incidenti sarebbe potuto rimanere non rilevato a tempo indeterminato. |
