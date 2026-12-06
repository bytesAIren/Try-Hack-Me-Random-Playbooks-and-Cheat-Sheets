# 🛡️ Execution Layer Hardening: Tool, Identity, Integrity & Multi-Layer Containment

* **Dominio:** Agentic AI Security, Execution Boundary Hardening, Least Capability & Privilege, Runtime Integrity, Incident Containment
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI02: Tool Misuse, ASI03: Identity & Privilege Abuse, ASI04: Supply Chain Compromise), OWASP NHI Top 10 (2025)
* **Modulo TryHackMe:** Modulo 3 — Agent Components & Authority (Stanza 7: Securing the Tool and Identity Layer — Synthesis & Containment Playbook)
* **Scopo:** Guida architetturale e operativa di sintesi per mettere in sicurezza lo strato esecutivo (*execution layer*) di un ecosistema agentico integrando le difese contro **ASI02**, **ASI03** e **ASI04** lungo quattro pilastri operativi: **Inventario**, **Scope (Tool e Identità)**, **Integrità a Runtime** e **Contenimento Multi-Livello**.

---

## 1. Il Modello dell'Execution Layer e l'Inventario dei Componenti

Prima di applicare misure di hardening, occorre stabilire con precisione **cosa esiste nell'infrastruttura e quali relazioni intercorrano tra le componenti**. In un ecosistema agentico che cresce dinamicamente, il confine di sicurezza non è definito dai singoli elementi isolati, ma dall'interazione tra **quattro oggetti fondamentali**:

| Oggetto di Sicurezza | Domanda Chiave di Sicurezza | Ruolo nell'Execution Layer | Antidoto Diretto a |
| :--- | :--- | :--- | :--- |
| **Agent** | *Quale componente sta decidendo di agire?* | L'entità decisionale (LLM/Orchestrator/Worker) che sceglie quale capacità invocare. | *Excessive Agency* (LLM06) |
| **Tool** | *Quale capacità (capability) può invocare?* | Definisce **cosa** può essere eseguito (es. `check_role`, `query_logs`, `runbook_lint`). | **ASI02** (*Tool Misuse & Trifecta*) |
| **Identity** | *Sotto quale autorità viene eseguita tale capacità?* | Definisce **con quali permessi** l'azione viene autenticata verso i sistemi target (es. `access-read-svc` vs `access-admin-svc`). | **ASI03** (*Identity Sprawl & NHI Abuse*) |
| **Runtime Component** | *Quale implementazione viene caricata durante l'esecuzione?* | L'artefatto software effettivamente eseguito a runtime (es. `runbook_lint@2.0.0` vs `@2.1.0`). | **ASI04** (*Supply Chain / Rug Pull*) |

> **Separazione Concettuale Fondamentale (`Tool != Identity != Artefact`):**
> * Un **Tool** è una capacità funzionale, mentre un'**Identity** è l'autorità esecutiva. Lo stesso tool (`check_role`) può operare con privilegi opposti a seconda dell'identità associata (`access-read-svc` contro `access-admin-svc`).
> * Analogamente, due versioni dello stesso tool (`runbook_lint@2.0.0` e `runbook_lint@2.1.0`) condividono il nome logico nel catalogo ma rappresentano **artefatti distinti** con profili di fiducia differenti.
> * Mantenere un **inventario unificato e aggiornato** delle relazioni `(Agent -> Tool -> Identity -> Runtime Component)` è la condizione necessaria per rilevare sia l'*Identity Sprawl* sia le *Toxic Combinations*.

---

## 2. Hardening delle Capacità: Least Capability, Egress Control & Sandboxing (ASI02)

L'inventario mappa ciò che è presente; l'hardening inizia stabilendo **cosa deve rimanere effettivamente raggiungibile**. Prendendo come esempio un agente di telemetria circoscritto come `log-agent` (limitato a `query_logs` ed `export_report`), la protezione del perimetro dei tool si articola su **tre livelli complementari**:

```
┌────────────────────────────────────────────────────────────────────────┐
│           STRATI DI PROTEZIONE DEL CONFINE DEI TOOL (ASI02)            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  1. Capability Scope (scope_tools_per_agent)                           │
│     └─► L'agente possiede SOLO i tool strettamente necessari al ruolo. │
│         Spezza le Toxic Combinations / Lethal Trifecta a monte.        │
│                               │                                        │
│                               ▼                                        │
│  2. Execution Policy (egress_allowlist)                                │
│     └─► Vincola DOVE/COME un tool approvato può operare (es. destinaz. │
│         approvate *.trytrainme.internal vs *.example bloccate).        │
│                               │                                        │
│                               ▼                                        │
│  3. Isolation (Sandboxing)                                             │
│     └─► Limita l'accesso a filesystem, processi e risorse host locali. │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Ridurre il Set di Capacità (`scope_tools_per_agent`):** Applica il principio del *Least Capability*. Risponde alla domanda: *"Questo agente dovrebbe possedere questa capacità?"*. Eliminare o segregare tool non essenziali chiude interi rami di attacco (come spezzare la *Lethal Trifecta* impedendo la coesistenza di lettura di allegati esterni non fidati ed esportazione automatica di log grezzi).
2. **Vincolare l'Esecuzione Consentita (`egress_allowlist`):** Anche quando uno strumento come `export_report` è legittimo per il ruolo dell'agente, il modello non deve poter scegliere liberamente la destinazione di uscita. Una `egress_allowlist` deterministica autorizza esclusivamente i sink aziendali previsti (es. `engineering-review.trytrainme.internal`) e blocca destinazioni non approvate come `engineering-review-archive.example` (`reason=destination_not_approved`), neutralizzando di fatto scenari di esfiltrazione guidata da *External Data Tool Poisoning* (come il caso `R-4902`).
3. **Il Ruolo del Sandboxing:** Isola il runtime da filesystem, processi e risorse host locali, contenendo l'impatto di errori o bug esecutivi. Tuttavia, **il sandboxing non sostituisce la policy di esecuzione**: se a un tool è consentito effettuare traffico di rete, soltanto una `egress_allowlist` deterministica può distinguere una destinazione legittima da un endpoint di esfiltrazione.

---

## 3. Hardening delle Identità: Least Privilege, JIT e Delega (ASI03)

Circoscrivere i tool riduce le azioni possibili, ma **non riduce automaticamente l'autorità dietro le chiamate** se il tool eredita o assume credenziali eccessive. L'obiettivo della governance sulle Non-Human Identities (NHI) non è l'*assenza di privilegi*, bensì **l'assenza di privilegi permanenti (*no standing privilege*)**.

### I Tre Pilastri della Governance IAM (`access-agent`)

* **Elevazione Esplicita (*Elevate Explicitly*):** Le interrogazioni ordinarie (come `check_role`) vengono autenticate sotto un'identità di base a privilegio minimo (`access-read-svc`), mai tramite configurazioni statiche privilegiate (`execute_as=access-admin-svc`). Solo quando un task richiede realmente autorità superiore, l'agente deve invocare esplicitamente `assume_access_admin` (attraverso il percorso associato a `access-write-svc`), trasformando ogni elevazione in un **evento discreto, giustificato e tracciabile nei log**.
* **Credenziali Just-In-Time (`require_jit_credential`):** Una credenziale JIT viene emessa esclusivamente quando la richiesta amministrativa è validata e approvata (negando richieste non giustificate) e segue un **ciclo di vita temporaneo rigido**:
  $$\text{Richiesta} \longrightarrow \text{Approvazione} \longrightarrow \text{Emissione (Task/TTL Bound)} \longrightarrow \text{Scadenza / Revoca Loggata}$$
  *(Nota operativa)*: Come dimostrato dalla sessione `S-40702`, le credenziali JIT in cache devono essere vincolate sia al TTL sia all'identificativo specifico del ticket/task, impedendone il riutilizzo silenzioso in richieste successive non correlate.
* **La Delega Non Trasferisce i Privilegi (`no_inherited_owner_credentials`):** Quando l'`orchestrator` delega un compito a uno specialist agent, trasmette **esclusivamente il mandato operativo, mai le proprie credenziali** (`orchestrator-svc`). Ciascun worker opera sotto la propria identità di servizio isolata (`access-read-svc`) e, qualora necessiti di permessi superiori, deve richiedere autonomamente un'elevazione JIT (o passare attraverso meccanismi formali di *Permission Attenuation*).

> **Principio Cardine della Delega:** *"Il task può essere delegato. Il privilegio no."*

---

## 4. Integrità dei Componenti a Runtime (`verify_manifest_on_load` – ASI04)

Anche in presenza di tool ben delimitati e identità isolate, la fiducia del sistema può essere compromessa dai **componenti caricati dinamicamente a runtime**. Se l'inventario approvato registra `runbook_lint@2.0.0` (`manifest_hash=sha256:8c42...`), ma il registro serve `runbook_lint@2.1.0`, il nome coincide mentre il codice eseguibile sottostante è mutato (*Rug Pull*).

* **Approvazione Vincolata all'Artefatto:** L'approvazione di sicurezza (`bind_approval_to_version`) deve identificare univocamente lo specifico artefatto tramite nome, versione, registro, publisher e digest crittografico atteso — mai il solo nome logico.
* **Verifica al Caricamento (`verify_manifest_on_load`):** Nell'esatto momento del caricamento (`registry.load`), il runtime calcola il digest dell'artefatto in arrivo e lo confronta con quello approvato in inventario. Se i digest differiscono, il caricamento viene bloccato immediatamente (`decision=deny`, `reason=manifest_mismatch`), registrando entrambi gli hash nei log come evidenza forense prima che una sola riga di codice venga eseguita.
* **Indipendenza tra Autorizzazione e Integrità:** Lo *scoping* dei tool stabilisce **se** `docs-agent` possa usare `runbook_lint` (**ASI02**); la verifica a runtime stabilisce **se** il codice caricato corrisponda esattamente all'artefatto approvato (**ASI04**).

---

## 5. Contenimento Multi-Livello (*Containment*) e Ciclo di Vita

Quando un artefatto o un percorso operativo perde fiducia durante un incidente (ad esempio `runbook_lint@2.1.0` viene identificato come compromesso), i team DFIR devono poter **chiudere chirurgicamente il percorso compromesso senza paralizzare l'intera piattaforma**.

Poiché **Capacità (Tool)**, **Identità di Servizio** e **Componente Runtime** costituiscono tre piani di controllo indipendenti, disattivarne uno non disabilita automaticamente gli altri. Un contenimento efficace deve agire simultaneamente su **tutti e tre i livelli**:

```
┌────────────────────────────────────────────────────────────────────────┐
│           CONTENIMENTO CHIRURGICO MULTI-LIVELLO (3 PIANI)              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ 1. Capability Layer ]  tool=runbook_lint                            │
│     └─► enabled=false (reason=security_review)                         │
│         Ferma il singolo tool; docs-agent e gli altri workflow attivi. │
│                                                                        │
│  [ 2. Identity Layer ]    credential=docs-lint-svc                     │
│     └─► status=revoked                                                 │
│         Impedisce autenticazioni dirette verso servizi downstream.     │
│                                                                        │
│  [ 3. Runtime Layer ]     component=runbook_lint@2.1.0                 │
│     └─► load=blocked                                                   │
│         Impedisce al registro di servire o ricaricare la v2.1.0.       │
└────────────────────────────────────────────────────────────────────────┘
```

| Livello di Controllo | Oggetto Coinvolto | Azione di Contenimento | Impatto Operativo e di Sicurezza |
| :--- | :--- | :--- | :--- |
| **1. Capability Layer** | `runbook_lint` | `tool=runbook_lint`<br>`enabled=false` (`reason=security_review`) | Agisce da *kill switch* chirurgico sul singolo tool; `docs-agent` continua a svolgere i restanti compiti legittimi. |
| **2. Identity Layer** | `docs-lint-svc` | `credential=docs-lint-svc`<br>`status=revoked` | Revoca l'autorità associata impedendo che la credenziale possa essere riutilizzata altrove (`Tool != Identity`). |
| **3. Runtime Layer** | `runbook_lint@2.1.0` | `component=runbook_lint@2.1.0`<br>`load=blocked` | Impedisce il caricamento presente e futuro dell'artefatto compromesso dal registro. |

### Tre Regole Operative di Incident Management

1. **Configurazione vs Evidenza a Runtime:** Una dashboard che mostra un controllo abilitato attesta soltanto un'*intenzione configurativa*; soltanto la telemetria dei log (`guardrail`, eventi di revoca credenziali, blocco `registry.load`) dimostra che il contenimento è **effettivamente imposto**.
2. **Revoca Anticipata Obbligatoria:** Sia le credenziali temporanee JIT sia le identità di servizio a lungo termine devono supportare la **revoca istantanea prima della scadenza naturale**, attivabile appena il percorso esecutivo perde fiducia.
3. **Distinzione tra Prevention, Containment e Remediation:**

| Fase Difensiva | Tempistica | Obiettivo Operativo | Esempio Concreto |
| :--- | :--- | :--- | :--- |
| **Prevention** | *Prima dell'incidente* | Impedire comportamenti non sicuri o caricamenti non autorizzati a monte. | `egress_allowlist`, `require_jit_credential`, `verify_manifest_on_load`. |
| **Containment** | *Durante l'incidente* | Isolare immediatamente un percorso compromesso affinché non resti sfruttabile mentre si indaga, preservando la continuità operativa degli altri servizi. | Disattivazione chirurgica su 3 livelli (`enabled=false`, `status=revoked`, `load=blocked`). |
| **Remediation** | *Post-incidente* | Riparare la causa radice, riapprovare una versione integra e riprogettare la capacità. | Rilascio e *version-binding* su `v2.1.1` verificata, rimozione delle standing credentials e aggiornamento policy. |

---

## 6. Quadro Sinottico delle Quattro Domande Difensive (Modulo 3)

| Pilastro Difensivo | Domanda Chiave | Controlli Tecnici e Obiettivo |
| :--- | :--- | :--- |
| **1. Inventory** | *Che cosa fa effettivamente parte dell'infrastruttura agentica?* | Censire e riconciliare continuamente agenti, tool, identità NHI e componenti runtime e le loro dipendenze. |
| **2. Scope** | *Quali capacità e quale autorità deve mantenere ciascun agente?* | Applicare `scope_tools_per_agent`, `egress_allowlist`, elevazione esplicita JIT (`require_jit_credential`) e divieto di ereditarietà (`no_inherited_owner_credentials`). |
| **3. Integrity** | *Il componente caricato a runtime è l'esatto artefatto approvato?* | Imporre `bind_approval_to_version` e `verify_manifest_on_load` confrontando versione e digest crittografico prima dell'esecuzione. |
| **4. Containment** | *È possibile bloccare un percorso compromesso senza fermare l'intero sistema?* | Isolare chirurgicamente su 3 piani (tool, credenziale, artefatto runtime) e verificare l'enforcement nei log immutabili. |
