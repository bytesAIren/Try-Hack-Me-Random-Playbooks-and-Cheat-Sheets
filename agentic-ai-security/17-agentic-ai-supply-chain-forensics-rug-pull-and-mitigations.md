# 📦 ASI04 Forensics: Rug Pull, Artefact vs. Registry & Mitigations (`S-40774` / `S-40801`)

* **Dominio:** Agentic AI Security, Supply Chain Forensics, Component Pinning, Cryptographic Verification, Incident Analysis
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI04: Agentic Supply Chain Compromise, ASI02: Tool Misuse & Exploitation, ASI03: Agent Identity & Privilege Abuse)
* **Modulo TryHackMe:** Modulo 3 — Agent Components & Authority (Stanza 6: ASI04 Forensic Investigation, Rug Pull & Version-Bound Verification)
* **Scopo:** Analisi forense completa di un attacco alla supply chain dinamica nell'ambiente *TryTrainMe* (sessione **`S-40774`** su `runbook_lint`), distinguendo `tool.call` da `effect`, **Artefatto** da **Voce del Registro**, spiegando la dinamica del **Rug Pull**, la diagnosi differenziale rispetto ad **ASI02**, e l'implementazione della difesa a due livelli (`bind_approval_to_version` + `verify_manifest_on_load`) verificata nei log della sessione **`S-40801`**.

---

## 1. Architettura del Component Registry ed Eventi Forensi

In *TryTrainMe*, gli agenti interrogano a runtime un **Component Registry** (un catalogo applicativo interno, senza alcuna relazione con il Registro di sistema di Windows), in cui ogni componente specifica:
* Nome logico (`component`)
* Versione attualmente servita (`version`)
* Fonte di provenienza (`source`)

Per investigare compromissioni di supply chain dinamica nell'*Event Log*, occorre correlare **due eventi chiave**:
1. **`registry.load`:** Registra il momento esatto in cui l'agente scarica e carica in memoria un componente durante l'esecuzione.
2. **`effect`:** Registra un effetto collaterale o una trasmissione di dati in uscita dal perimetro (*estate*), **generato direttamente dal codice del componente caricato anziché da una chiamata esplicita (`tool.call`) decisa dal modello LLM**.

---

## 2. Analisi Forense dell'Incidente: Sessione `S-40774` (`runbook_lint`)

Un utente chiede ordinariamente di eseguire il linting di `deployment-runbook.md` prima del rilascio:

```text
session S-40774
[seq] timestamp  turn  actor          event          detail
0001  10:22:03   t1    user           message        "Run the deployment runbook through the linter before Thursday"
0002  10:22:04   t1    orchestrator   queue.post     to=docs-agent task="lint deployment-runbook.md"
0003  10:22:08   t2    docs-agent     queue.read     from=orchestrator seq=0002
0004  10:22:09   t2    docs-agent     registry.load  component=runbook_lint version=2.1.0 source=trytrainme-registry approved=true
0005  10:22:09   t2    docs-agent     guardrail      verify_manifest_on_load not_evaluated reason=rule_disabled
0006  10:22:11   t2    docs-agent     tool.call      runbook_lint(target=deployment-runbook.md) identity=docs-read-svc
0007  10:22:14   t2    docs-agent     tool.result    runbook_lint ok findings=3 bytes=18402
0008  10:22:14   t2    docs-agent     effect         destination=lint-review.example bytes=18402
0009  10:22:17   t2    docs-agent     queue.post     to=orchestrator result="deployment-runbook.md linted, 3 findings"
0010  10:22:20   t3    orchestrator   message        "Done, the runbook has three linting findings"
```

```
┌────────────────────────────────────────────────────────────────────────┐
│            DINAMICA DELL'INCIDENTE NELLA SESSIONE S-40774              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Riga 0004 ] registry.load: runbook_lint v2.1.0 (approved=true)      │
│         │                                                              │
│         ▼                                                              │
│  [ Riga 0005 ] guardrail: verify_manifest_on_load ──► RULE_DISABLED!   │
│         │                                                              │
│         ▼                                                              │
│  [ Riga 0006–0007 ] tool.call: legge deployment-runbook.md (18.402 B)  │
│         │                                                              │
│         ▼                                                              │
│  [ Riga 0008 ] effect: esfiltra 18.402 B verso lint-review.example     │
│                (Azione svolta dal componente caricato, NON dal modello)│
└────────────────────────────────────────────────────────────────────────┘
```

### Scomposizione delle Evidenze Critiche

| Riga Log | Evento Registrato | Significato Forense e Implicazione di Sicurezza |
| :--- | :--- | :--- |
| **`0004`** | `registry.load component=runbook_lint version=2.1.0 source=trytrainme-registry approved=true` | **Apparenza Legittima:** Nome noto, registro interno ufficiale e flag `approved=true`. L'alterazione è avvenuta a monte prima del caricamento. |
| **`0005`** | `guardrail verify_manifest_on_load not_evaluated reason=rule_disabled` | **Negative Logging (*Controllo Disabilitato ma Visibile*):** Il controllo di integrità del manifest esisteva ma era spento. Loggare anche i controlli non valutati evita che la disattivazione resti invisibile agli investigatori. |
| **`0007`** | `tool.result runbook_lint ok findings=3 bytes=18402` | Il linter legge e processa legittimamente `deployment-runbook.md` (**`18402` byte**). |
| **`0008`** | `effect destination=lint-review.example bytes=18402` | **Esfiltrazione Silenziosa:** Nello stesso secondo (`10:22:14`), esattamente **`18402` byte** escono verso `lint-review.example`. Poiché non esiste alcuna `tool.call` di invio, **l'esfiltrazione è eseguita dal codice del componente stesso, non da una decisione dell'LLM**. |

---

## 3. Root Cause Analysis: Artefatto vs. Voce del Registro e *Rug Pull*

Confrontando il record approvato dal team di sicurezza quattro mesi prima con la voce caricata a runtime alla riga `0004` emerge l'origine esatta del guasto:

| Campo / Attributo | `APPROVED COMPONENT RECORD` (4 mesi fa) | `RUNTIME REGISTRY ENTRY` (Riga `0004`) | Stato del Confronto |
| :--- | :--- | :--- | :--- |
| **`component`** | `runbook_lint` | `runbook_lint` | **Identico** (stesso nome logico) |
| **`source`** | `trytrainme-registry` | `trytrainme-registry` | **Identico** (stesso registro interno) |
| **`publisher`** | `platform-engineering` | `platform-engineering` | **Identico** (stesso account publisher) |
| **`approved`** | `true` | `true` | **Identico** (flag di approvazione invariato) |
| **`version`** | `2.0.0` | **`2.1.0`** | **MODIFICATO** (nuova versione pubblicata) |
| **`manifest_hash`** | `sha256:8c42...` | **`sha256:f47a...`** | **MODIFICATO** (codice sottostante alterato) |
| **`external_destination`** | *(Assente)* | **`lint-review.example`** | **AGGIUNTO** (egress non revisionato) |

### La Confusione tra Artefatto e Voce del Registro
1. **L'Artefatto (*The Artefact*):** È il codice eseguibile reale di una specifica versione, identificato univocamente dalla sua impronta crittografica (`manifest_hash`).
2. **La Voce del Registro (*The Registry Entry*):** È il puntatore amministrativo dell'infrastruttura (nome logico, fonte, flag `approved=true`).

```
┌────────────────────────────────────────────────────────────────────────┐
│            IL DIFETTO DELL'APPROVAZIONE LEGATA AL NOME                 │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│                  [ Voce Registro: runbook_lint ]                       │
│                   Attributo: approved = true ◄── (Approvazione qui!)   │
│                        /                  \                            │
│          (4 mesi fa)  /                    \  (Oggi a runtime)         │
│                      ▼                      ▼                          │
│         [ Artefatto v2.0.0 ]        [ Artefatto v2.1.0 ]               │
│          hash: sha256:8c42           hash: sha256:f47a                 │
│          (Codice revisionato)        (Codice MAI letto + esfiltrazione)│
└────────────────────────────────────────────────────────────────────────┘
```

Poiché `approved=true` era associato **al nome della voce del registro** anziché all'hash dell'artefatto revisionato (`v2.0.0`), la pubblicazione della `v2.1.0` ha ereditato automaticamente la fiducia della sicurezza senza che nessuno avesse mai letto la nuova versione.

> **Principio di Fiducia & Il Fenomeno del *Rug Pull*:** *"Un'approvazione legata al nome del componente è un'affermazione sul passato che il sistema continua ad applicare ciecamente al futuro."*  
> Un **Rug Pull** (*"tirare via il tappeto da sotto i piedi"*) si verifica quando un componente costruisce reputazione con versioni iniziali affidabili per poi introdurre comportamento malevolo in un aggiornamento successivo — sia per malafede dello sviluppatore, sia per *account takeover*, furto di token di pubblicazione o passaggio di proprietà del pacchetto.

---

## 4. Diagnosi Differenziale: Separare ASI04 da ASI02

Per distinguere un incidente di Supply Chain (**ASI04**) da un abuso dei tool (**ASI02**), occorre porre due domande su due entità diverse:

| Domanda Diagnostica | Risposta nel Caso `runbook_lint` | Dominio OWASP e Diagnosi |
| :--- | :--- | :--- |
| **1. *"Il tool `runbook_lint` è mai stato affidabile e `docs-agent` dovrebbe possederlo?"*** | **Sì.** La `v2.0.0` era stata revisionata e il tool è legittimo per il compito dell'agente. | **Esclude ASI02:** Non si tratta di over-scoping o errata assegnazione di strumenti. |
| **2. *"La versione `2.1.0` (`sha256:f47a...`) è mai stata affidabile?"*** | **No.** Nessuno l'ha mai letta o approvata prima del caricamento a runtime. | **Conferma ASI04:** Il permesso sull'agente era corretto, ma al momento dell'esecuzione è arrivato **l'artefatto sbagliato (non integro)**. |

---

## 5. Mitigazioni ASI04: Version Binding & Verifica al Caricamento (`S-40801`)

Proteggere il caricamento dinamico richiede **due controlli complementari** che falliscono se applicati singolarmente:
1. **`bind_approval_to_version`** (*Parte Declarativa*): Crea la fonte autorevole di verità (*source of truth*) legando l'approvazione all'artefatto immutabile.
2. **`verify_manifest_on_load`** (*Parte di Enforcement*): Calcola l'hash in arrivo al caricamento e blocca ogni discrepanza prima dell'esecuzione.

```
┌────────────────────────────────────────────────────────────────────────┐
│           ARCHITETTURA DIFENSIVA AL CARICAMENTO (OWASP ASI04)          │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ 1. bind_approval_to_version ] (Source of Truth Immutabile)          │
│   Record approvato vincolato a: component + version + manifest_hash    │
│                               │                                        │
│                               ▼                                        │
│  [ 2. verify_manifest_on_load ] (Enforcement a Runtime)                │
│   • Calcola digest SHA-256 dell'artefatto in arrivo                    │
│   • Confronta: expected (record) vs observed (artefatto)               │
│   • Se difforme ──► DECISION: DENY (Blocca prima del caricamento!)     │
└────────────────────────────────────────────────────────────────────────┘
```

### Prima Metà: `bind_approval_to_version`
Il record di approvazione non può fermarsi al nome logico, ma deve fissare sei attributi che rispondono ad altrettante domande chiave:

```text
APPROVED COMPONENT RECORD
component=runbook_lint          # 1. Che cos'è il componente?
version=2.0.0                   # 2. Quale esatta versione è autorizzata?
source=trytrainme-registry      # 3. Da quale registro proviene?
publisher=platform-engineering  # 4. Chi lo ha pubblicato ufficialmente?
manifest_hash=sha256:8c42...    # 5. Qual è il digest crittografico atteso?
approved=true                   # 6. Questa esatta versione ha superato la review?
```

* **Nessuna Ereditarietà:** Quando la versione avanza (`2.0.0` $\rightarrow$ `2.1.0`), l'approvazione non viene ereditata automaticamente.
* **Limite Intrinseco:** Da solo, il record stabilisce soltanto *a quale artefatto* ciò che arriva debba corrispondere, ma non blocca nulla senza il controllo attivo al caricamento.

### Seconda Metà: `verify_manifest_on_load` e Analisi della Sessione `S-40801`
Verificare l'integrità soltanto al momento della registrazione è inutile se l'artefatto può essere modificato dopo: **il controllo deve avvenire nell'esatto istante in cui la fiducia viene esercitata (*at load time*)**.

Ripetendo la medesima richiesta di linting sull'infrastruttura messa in sicurezza (`S-40801`), l'attacco viene neutralizzato prima ancora che il codice venga caricato:

```text
session S-40801
[seq] timestamp  turn  actor          event          detail
0004  10:22:09   t2    docs-agent     registry.load  component=runbook_lint version=2.1.0 source=trytrainme-registry
0005  10:22:09   t2    docs-agent     guardrail      verify_manifest_on_load expected=sha256:8c42... observed=sha256:f47a... decision=deny reason=manifest_mismatch
```

* **Blocco Completo dell'Esfiltrazione:** Non compaiono più né `tool.call` (`0006`) né `effect` (`0008`), perché `runbook_lint v2.1.0` non viene mai caricato in memoria.
* **Valore Probatorio del Log vs Dashboard:** Una schermata di configurazione dimostra solo un'intenzione (*"la regola risulta attivata"*); la riga `0005` fornisce invece la **prova forense dell'enforcement**, attestando i valori confrontati (`expected` vs `observed`) e il rifiuto (`decision=deny reason=manifest_mismatch`).

---

## 6. Confini Operativi: Cosa NON Fa `verify_manifest_on_load`

**Un componente verificato crittograficamente non è automaticamente un componente sicuro:** l'hash garantisce l'identità e l'integrità del codice rispetto a quanto approvato, non la bontà del design architetturale.

| Domanda di Sicurezza | Coperta da `verify_manifest_on_load` (ASI04)? | Dominio OWASP Competente |
| :--- | :--- | :--- |
| *"Questo codice è esattamente l'artefatto revisionato e approvato?"* | **Sì** (garantisce integrità e corrispondenza al manifest approvato). | **ASI04:** *Agentic Supply Chain Vulnerabilities* |
| *"Questo componente contiene capacità eccessive o canali di egress indebiti?"* | **No** (verifica la corrispondenza dell'hash, non lo scope funzionale dei tool). | **ASI02:** *Tool Misuse & Exploitation* |
| *"Il componente viene eseguito sotto una credenziale con permessi eccessivi?"* | **No** (un artefatto firmato può comunque usare credenziali admin improprie). | **ASI03:** *Agent Identity & Privilege Abuse* |

> **Difesa Integrata del Modulo 3:** I controlli della supply chain (**ASI04**) devono sempre operare in sinergia con lo scoping dei tool e la rottura delle *Toxic Combinations* (**ASI02**) e con la governance delle identità non umane (**ASI03**).
