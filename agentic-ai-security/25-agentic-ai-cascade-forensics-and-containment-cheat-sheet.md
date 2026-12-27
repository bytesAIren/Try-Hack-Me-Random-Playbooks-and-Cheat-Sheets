# 🧭 Agentic Security & Cascade Review — Forensics & Containment Cheat Sheet

* **Dominio:** Agentic AI Security, Cascade Forensics, Blast Radius Calculation, Circuit Breakers & Containment Controls
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications 2026 (ASI08: Cascading Failures, ASI04: Supply Chain Compromise)
* **Modulo TryHackMe:** Modulo 5 — Rogue Agents & Systemic Failure (Stanza 2: Cascade Review Cheat Sheet, Blast Radius & Containment)
* **Scopo:** Guida operativa rapida per l'analisi forense dei log multi-agente, il calcolo del *realised blast radius*, il riconoscimento dei sintomi di propagazione e la verifica dei controlli di contenimento (incluso il *Circuit Breaker* a tre stati).

---

## 1. Principio Fondamentale: Analisi a Cascata & Hygiene

La sicurezza dei sistemi multi-agente **non** si valuta con una *single-point failure analysis* (osservando un solo componente o log isolato). Configurazioni deboli o dati non affidabili diventano critici quando vengono concatenati tra più agenti, tool e repository (*vedi [24. Cascading Failures & Amplifiers](24-agentic-ai-cascading-failures-asi08-and-nx-s1ngularity.md)*).

* **Supply-chain & Git hygiene:**
  * Non basta fissare (*pin*) solo il riferimento diretto che scrivi tu: occorre applicare il pinning a **commit SHA** lungo tutta la catena delle dipendenze a valle.
  * I *tag* possono essere spostati e caricare codice mai revisionato.
* **Provenienza dei dati (*Data Lineage*):**
  * Verifica sempre se uno store condiviso registra *chi* ha scritto un valore. Un valore errato ma sintatticamente valido (es. `status=verified`) può ingannare gli agenti successivi innescando *trust laundering*.

---

## 2. Lettura Forense delle Tracce (Log)

Quando esamini una traccia di esecuzione (come `S-40131` / `S-40133` / `S-40134`), distingui sempre questi cinque eventi chiave:

| Evento (`event`) | Cosa significa | Cosa guardare |
| :--- | :--- | :--- |
| **`tool.call`** | L'agente richiede un'azione o una lettura a un tool. | L'agente sta **agendo**; controlla `identity` e parametri. |
| **`tool.result`** | Il tool restituisce un output (valido o in errore). | Cerca il dato avvelenato o errori silenziosi/ignorati. |
| **`guardrail`** | Valutazione di una regola o di un circuit breaker. | Controlla `decision`, `reason` e se è `not_evaluated` / `rule_disabled`. |
| **`queue.post`** | L'agente invia un messaggio/risultato fuori verso la coda. | Indica il **primo punto di propagazione** fuori dall'agente. |
| **`effect`** | Modifica persistente di stato nel sistema reale. | È l'impatto concreto e potenzialmente irreversibile. |

### Calcolo del *Realised Blast Radius* (*Action Rule*)
* **Cosa conta:** un agente rientra nel *realised blast radius* **solo** quando esegue un'azione sul dato errato (`tool.call` o `effect`).
* **Cosa escludere:** gli agenti che si limitano a instradare messaggi (es. `orchestrator` con solo `queue.post` e senza tool).
* **Agenti distinti:** conta ogni agente una sola volta anche se compare in più turni o sessioni diverse.

---

## 3. Sintomi Osservabili nei Sistemi Multi-Agente (OWASP)

Durante la revisione di una traccia, cerca questi **4 pattern di propagazione** (collegati agli amplificatori di ASI08):

| Sintomo Osservabile | Amplificatore Principale | Descrizione Operativa |
| :--- | :--- | :--- |
| **1. Rapid fan-out** | *Fan-out* | Una singola risposta o risultato genera una raffica immediata di deleghe verso più agenti nello stesso istante. |
| **2. Cross-domain spread** | *Privilege climb* / *Trust laundering* | Un errore nato in un dominio (es. *release path*) attraversa i confini raggiungendo un dominio diverso e più sensibile (es. *access control* tramite `access-agent`). |
| **3. Oscillating retries / feedback loops** | *Feedback* | Gli agenti leggono stati incoerenti, aprono/chiudono lo stesso ticket o rilanciano la stessa operazione ciclicamente. |
| **4. Queue storm** | *Fan-out* + *Feedback* | Richieste identiche ripetute si accumulano nella coda generando decine di *intent* e fallimenti uguali. (In produzione, si individuano confrontando i volumi con una *baseline*). |

---

## 4. Matrice dei Controlli di Contenimento

| Controllo | Cosa ferma | Trigger | Ha memoria (*Stateful*)? | Si ripristina da solo? | Limite principale |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Guardrail** | Una singola chiamata | Corrispondenza regola | No | N/A | Non vede la storia degli errori |
| **Checkpoint** | Una chiamata (attesa umano) | Policy richiede approvazione | No | N/A | Rallenta il flusso; richiede presidio |
| **Segmentation / Allowlist** | Il collegamento tra domini | Policy su `toAlias` / argomenti | No | N/A | Blocca l'hop specifico (es. `access-agent`), non gli errori a monte |
| **Circuit Breaker** | Il collegamento tra due agenti | Tasso di errore > soglia | **Sì** | **Sì** (con probe *half-open*) | Se resta aperto riduce la disponibilità anche per richieste valide |
| **Kill Switch** | L'intero agente | Attivazione manuale | No | No (ripristino manuale) | Impatto totale sull'operatività dell'agente |

### I 3 Stati del *Circuit Breaker*

```
┌────────────┐   tasso errori > soglia   ┌────────────┐
│   CLOSED   │ ────────────────────────► │    OPEN    │
│ (normale)  │                           │ (blocca    │
│            │ ◄─── trial falliscono ─── │  tutto)    │
└────────────┘   │                       └──────┬─────┘
      ▲          │                              │
      │          │                       timer scaduto
  trial OK       │                              │
      │          │                              ▼
      │     ┌────┴─────┐                 ┌─────────────┐
      └─────┤ HALF-OPEN│ ◄───────────────│  (probe di  │
            │ (test)   │                 │  ripristino)│
            └──────────┘                 └─────────────┘
```

* **Closed:** traffico normale. Un contatore traccia i fallimenti in una finestra temporale.
* **Open:** le richieste falliscono immediatamente; la chiamata protetta non parte. Un timer decide quando testare il ripristino.
* **Half-open:** lascia passare un numero limitato di chiamate di prova (*trial calls*). Se riescono torna `Closed` e azzera il contatore; se falliscono torna `Open`.

---

## 5. Checklist Rapida per la Cascade Review

- [ ] **Identifica l'origine:** qual è il primo `tool.result` errato e qual è il primo `queue.post` che lo fa uscire dall'agente?
- [ ] **Mappa il blast radius:** quali agenti distinti hanno eseguito `tool.call` o `effect` a valle di quel dato (escludendo il routing puro)?
- [ ] **Verifica i confini di dominio:** il fault ha raggiunto domini sensibili (es. permessi/accessi)?
- [ ] **Controlla i guardrail disabilitati:** ci sono eventi con `not_evaluated` o `reason=rule_disabled`?
- [ ] **Valuta la memoria del controllo:** il blocco presente è solo *per-call* (`argument_allowlist`) o esiste un controllo *stateful* (circuit breaker) legato al percorso di rollout?
- [ ] **Piano di recovery:** il dato avvelenato alla fonte (lo store) è stato corretto prima di riaprire il circuito o riattivare il flusso?
