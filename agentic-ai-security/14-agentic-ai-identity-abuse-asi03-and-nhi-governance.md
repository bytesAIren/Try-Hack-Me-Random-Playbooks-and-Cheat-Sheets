# 🪪 OWASP ASI03: Agent Identity, Privilege Abuse & NHI Governance

* **Dominio:** Agentic AI Security, Identity & Access Management (IAM), Non-Human Identities (NHI), Least Privilege, Identity Sprawl
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI03: Agent Identity & Privilege Abuse, 9 Dicembre 2025; ASI02: Tool Misuse & Exploitation), OWASP Non-Human Identities Top 10 (2025)
* **Modulo TryHackMe:** Modulo 3 — Agent Components & Authority (Stanza 3: Agent Identity, NHI Governance & Identity Sprawl)
* **Scopo:** Analisi tecnica e architetturale della vulnerabilità **OWASP ASI03 (Agent Identity & Privilege Abuse)**, spiegando la separazione critica tra **Agente** e **Identità**, perché i modelli classici di *Least Privilege* falliscono sugli agenti autonomi, l'escalation silenziosa tramite configurazione statica (`execute_as`), i rischi dell'**Identity Sprawl** e la mappatura sull'**OWASP NHI Top 10 (2025)**.

---

## 1. Separare l'Agente dall'Identità (*Agent vs. Identity*)

Di fronte a un log in cui un agente accede a dati o funzioni riservate, la diagnosi generica *"l'agente aveva troppi accessi"* è insufficiente per guidare la remediation, poiché confonde **due meccanismi di fallimento distinti**:

1. **Tool Misuse & Exploitation (OWASP ASI02):** L'agente opera con credenziali legittime e assegnategli correttamente, ma detiene una combinazione di strumenti che non avrebbe dovuto coesistere (es. *Lethal Trifecta*) o li invoca con parametri manipolati.
2. **Agent Identity & Privilege Abuse (OWASP ASI03):** L'agente esegue un'operazione autenticandosi tramite **una credenziale o un livello di privilegio che non dovrebbe affatto possedere**.

```
┌────────────────────────────────────────────────────────────────────────┐
│               SEPARAZIONE TRA AGENTE E IDENTITÀ (IAM)                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ AGENTE (Decision Maker) ]         [ IDENTITÀ (Credential / NHI) ]   │
│   • È il software/LLM che decide      • È la credenziale usata per     │
│     quale azione compiere.              autenticare la chiamata.       │
│   • Es: access-agent                  • Es: access-admin-svc           │
│                                              │                         │
│                                              ▼                         │
│                                 [ Sistema Downstream / Target ]        │
│                                  Vede SOLO l'identità: per lui la      │
│                                  richiesta arriva da un admin reale!   │
└────────────────────────────────────────────────────────────────────────┘
```

### Perché il Sistema Target Non Blocca la Richiesta?
I sistemi a valle (*downstream systems*, come database, API aziendali o archivi IAM) **non vedono l'agente che ha preso la decisione probabilistica**: vedono esclusivamente il token o il *service account* presentato nell'autenticazione.  
Se un'azione viene autenticata con `access-admin-svc`, il sistema target riconosce un amministratore reale e applica regolarmente le proprie regole di autorizzazione concedendo l'accesso. Il sistema target non è stato compromesso né ingannato: **la falla risiede nella governance delle identità a monte**.

---

## 2. Perché il Least Privilege Tradizionale Fallisce sugli Agenti AI

Il principio del **Minimo Privilegio (*Least Privilege*)** nasce per governare gli account del personale umano. Applicarlo invariato agli agenti autonomi fallisce silenziosamente lungo **tre dimensioni strutturali**:

```
┌────────────────────────────────────────────────────────────────────────┐
│           LE 3 DIFFERENZE TRA ACCOUNT UMANI E AGENTI AI                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  1. DURATA (Duration)                                                  │
│     • Umano: Provisioning mensile/annuale legato al ruolo nel team.    │
│     • Agente: Esecuzioni a raffica di pochi secondi, poi inattivo ore. │
│       └─► Rischio: Privilegi admin permanenti per bisogni sporadici.   │
│                                                                        │
│  2. ATTRIBUZIONE (Attribution)                                         │
│     • Umano: L'account coincide con la persona fisica.                 │
│     • Agente: Agente (chi decide) != Credenziale (chi si autentica).   │
│       └─► Rischio: Senza logging per-call di 'identity', ciechi.       │
│                                                                        │
│  3. RICHIESTA (The Request Itself)                                     │
│     • Umano: Chiede accesso tramite flusso formale, attende approvaz.  │
│     • Agente: Non chiede nulla; usa tutto ciò che ha in configurazione │
│       senza alcuna percezione di anomalia.                             │
└────────────────────────────────────────────────────────────────────────┘
```

| Dimensione | Modello Tradizionale (Umani) | Modello Agentico (Agenti AI) | Perché i Controlli Classici Falliscono |
| :--- | :--- | :--- | :--- |
| **1. Durata** (*Duration*) | I permessi vengono assegnati all'ingresso nel team e rivisti dopo **mesi** o anni. | L'agente lavora a raffiche (*burst*) di **pochi secondi**, restando inattivo per ore. | Dimensionare l'identità sul *ruolo* complessivo anziché sulla *singola chiamata* lascia privilegi amministrativi permanenti (**standing**) per operazioni rare. |
| **2. Attribuzione** (*Attribution*) | L'account *è* la persona fisica: chi decide e chi si autentica coincidono. | L'agente che decide (`access-agent`) e l'identità con cui si autentica (`access-admin-svc`) sono **entità distinte che possono divergere**. | Se i log registrano solo il nome dell'agente senza il campo `identity=` *per ogni singola chiamata*, l'abuso di privilegio è invisibile. |
| **3. La Richiesta** (*The Request*) | Un dipendente compila una richiesta formale e attende l'approvazione di un manager. | L'agente **non chiede permessi**: usa automaticamente qualsiasi credenziale accessibile nella propria configurazione o cache. | Un LLM non percepisce la violazione di policy: se un token admin è disponibile nel runtime, lo utilizza come risorsa ordinaria. |

---

## 3. Non-Human Identities (NHI) e l'Escalation Statica (`execute_as`)

Una **Non-Human Identity (NHI)** è qualsiasi credenziale usata per autenticare software anziché persone fisiche: *service account*, *API key*, *OAuth token*, certificati mTLS o asserzioni firmate. Negli ecosistemi agentici il volume e la frequenza di creazione delle NHI esplodono, poiché ogni singolo agente necessita di credenziali isolate per ogni ambito di operazione dei propri tool.

### Anatomia dell'Escalation Silenziosa su `access-agent` (Caso `check_role`)

Nell'inventario delle identità di *TryTrainMe*, `access-agent` è censito esclusivamente come agente di consultazione con credenziale `access-read-svc`; l'account amministrativo **`access-admin-svc`** non gli appartiene. Eppure, ispezionando l'Audit Log (es. alla riga `0010` di una sessione di verifica), una chiamata di `actor=access-agent` risulta eseguita con **`identity=access-admin-svc`**, senza alcuna richiesta di elevazione né approvazione HITL.

La causa risiede nella **definizione configurativa del tool** invocato:

```text
TOOL DEFINITION
name=check_role
owner=access-agent
execute_as=access-admin-svc
```

### Perché l'Escalation Passa Inosservata nei Log
1. **Identità Dichiarata Staticamente (`execute_as`):** La definizione del tool specifica in modo statico `execute_as=access-admin-svc` (probabilmente lasciata da un test o copiata da un template privilegiato invece del valore corretto `access-read-svc`).
2. **Assenza di Validazione tra Chiamante e Tool:** L'infrastruttura di runtime onora il valore scritto in `execute_as` **senza verificare che l'agente chiamante (`access-agent`) sia autorizzato ad assumere quell'identità**.
3. **Nessun Segnale d'Allarme:** Dal punto di vista dell'agente, ha solo invocato `check_role`. Dal punto di vista della piattaforma, nessun evento di privilege escalation è avvenuto, quindi nei log non compare alcuna anomalia evidente.

> **Regola Architetturale:** Ovunque l'identità di esecuzione venga definita come **valore statico nella configurazione di un tool** anziché essere **derivata dinamicamente e validata rispetto al chiamante**, un singolo errore di configurazione concede silenziosamente privilegi che l'agente non avrebbe mai potuto ottenere.

---

## 4. Identity Sprawl: La Deriva tra Inventario e Realtà

Con **Identity Sprawl** (*proliferazione incontrollata delle identità*) si indica la crescita delle credenziali e delle NHI negli ecosistemi agentici a un ritmo superiore alla capacità di tracciamento e governance dell'organizzazione.

### Come Nasce la Deriva Operativa
* Aggiunta rapida di nuovi tool che richiedono nuovi *scope* e nuovi *service account*.
* Migrazioni o refactor che lasciano attive vecchie credenziali non revocate (*orphan credentials*).
* Duplicazione di agenti da parte di team diversi sullo stesso carico di lavoro.
* Creazione di account privilegiati per flussi temporanei o emergenziali mai registrati nell'inventario ufficiale.

### L'Impatto Critico sul Rilevamento
L'*Identity Sprawl* non è un problema di quantità numerica in sé, bensì di **disallineamento progressivo tra l'inventario documentato e la realtà in produzione**:
* Un singolo record come la riga `0010` (`actor=access-agent` + `identity=access-admin-svc`) **non sembra sospetto se letto isolatamente** ("forse `access-agent` ha bisogno di quel permesso").
* Puoi identificarlo come anomalia **solo confrontando il log con un inventario aggiornato e verificato delle identità autorizzate per ciascun agente**. Quando l'inventario diventa obsoleto, l'abuso di identità diventa indistinguibile dalla normale operatività.

---

## 5. Framework di Riferimento: OWASP ASI03 e OWASP NHI Top 10 (2025)

Pubblicata dall'*OWASP GenAI Security Project* il **9 dicembre 2025**, la categoria **ASI03: Identity & Privilege Abuse** individua **tre percorsi tecnici principali** attraverso cui un agente supera il proprio scope (approfonditi nel documento successivo):
1. **Ereditarietà (*Inheritance*):** Assunzione di privilegi dal chiamante o dalla configurazione statica (`execute_as`).
2. **Caching delle Credenziali (*Caching*):** Riutilizzo di token temporanei oltre la finestra autorizzata o al di fuori del task originario.
3. **Fiducia Incontrollata (*Unchecked A2A Trust*):** Esecuzione di richieste inter-agente prive di metadati verificabili di provenienza e privilegio.

### Le 5 Voci Critiche dell'OWASP Non-Human Identities Top 10 (2025)

Per governare l'infrastruttura sottostante agli agenti, l'**OWASP NHI Top 10 (2025)** fornisce la tassonomia specialistica sulle identità non umane:

| Codice NHI | Denominazione | Manifestazione Tipica nei Sistemi Agentic AI |
| :--- | :--- | :--- |
| **NHI1** | **Improper Offboarding** *(Dismissione impropria)* | Un agente sperimentale o obsoleto viene rimosso dal codice, ma le sue chiavi API e i suoi *service account* restano attivi e sfruttabili. |
| **NHI5** | **Overprivileged NHI** *(NHI sovra-privilegiata)* | **Il ponte tra ASI02 e ASI03:** una credenziale possiede permessi molto più estesi rispetto al singolo task (es. scope admin globali per un task read-only). |
| **NHI7** | **Long-Lived Secrets** *(Segreti a lunga scadenza)* | Token OAuth o chiavi API permanenti (*standing secrets*) prive di TTL breve e rotazione automatica. |
| **NHI9** | **NHI Reuse** *(Riutilizzo delle identità)* | Più agenti condividono lo stesso *service account* per evitare la complessità di configurare scope granulari per singolo worker (*Shared Principal Anti-Pattern*). |
| **NHI10** | **Human Use of NHI** *(Uso umano di identità non umane)* | Sviluppatori che utilizzano il *service account* di un agente per debug manuale, rendendo impossibile ai log distinguere l'operatore umano dall'automazione AI. |

> **Connessione Strutturale (`NHI5` come Ponte ASI02 $\leftrightarrow$ ASI03):**
> L'esistenza di una credenziale sovra-privilegiata (**`NHI5` / ASI03**) è esattamente ciò che trasforma un dirottamento o abuso di un tool legittimo (**ASI02**) in una violazione ad alto impatto. Se la credenziale usata dal tool fosse strettamente limitata al minimo indispensabile, anche un abuso riuscito del tool avrebbe raggio d'azione minimo.
