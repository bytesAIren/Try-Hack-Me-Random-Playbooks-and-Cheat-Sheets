# 🦾 Agentic AI Security: Architecture, Threat Modeling & Defense Playbooks

* **Dominio:** Agentic AI Security, Autonomous Systems Architecture, Multi-Agent Orchestration, Inter-Agent Protocols & Least Agency Governance
* **Standard di Riferimento:** OWASP Agentic AI Security Initiative, OWASP Top 10 for LLMs (LLM06: Excessive Agency), Model Context Protocol (MCP), Agent-to-Agent Protocol (A2A), NIST SP 800-207 (Zero Trust)
* **Percorso Formativo:** TryHackMe — **Agentic AI Security Path** (5 Moduli tematici)
* **Scopo:** Knowledge base specialistica, prontuario architetturale e cheat sheet operativo per comprendere il funzionamento, condurre threat modeling e implementare controlli difensivi su sistemi ad agenti autonomi, ambienti multi-agent e protocolli distribuiti.

---

## 🧭 Mappa del Percorso Didattico (I 5 Moduli TryHackMe)

Il percorso sulla sicurezza dei sistemi Agentic è strutturato in **5 Moduli logici progressivi**:

```
[ Modulo 1: Fundamentals & Protocols ] ──► [ Modulo 2: Agent Hijacking ] ──► [ Modulo 3: Components & Authority ] ──► [ Modulo 4: Runtime & Memory ] ──► [ Modulo 5: Rogue Agents & Systemic Failure ]
     (How it works & Threat Modeling)          (Goal Redirection & Defense)            (Tools, Identity & IAM)               (Execution, State & Comms)             (Containment & Escalation Response)
```

---

## 📚 Indice Dettagliato dei Moduli e delle Note

### 🧩 MODULO 1: AGENTIC AI FUNDAMENTALS
*Comprendere come operano gli agenti autonomi, come mappare la superficie di rischio e come applicare la governance di sicurezza.*

* [**`01-agentic-ai-architecture-and-protocols.md`**](01-agentic-ai-architecture-and-protocols.md)  
  *Architettura Agentic, Framework ReAct, Pattern Multi-Agent e Protocolli MCP/A2A (How Agentic AI Works).*  
  * **The Agentic Loop:** Definizione OWASP (*Perceive $\rightarrow$ Reason $\rightarrow$ Decide $\rightarrow$ Act*), transizione evolutiva da Vanilla LLM a Workflow Hardcoded fino all'autonomia decisionale a runtime.
  * **Le 3 Capacità Fondamentali:** Planning & Reasoning, Memory & Statefulness, Action & Tool Use.
  * **Motore ReAct e Grounding:** Risoluzione di *ungrounded reasoning* e *unreasoned acting* attraverso il ciclo iterativo con la *ground truth*.
  * **Anatomia dei Tool & ACI:** Schema JSON (`tool_use` / `tool_result`), disaccoppiamento tra LLM e runtime applicativo, linee guida di progettazione per l'**Agent-Computer Interface (ACI)**.
  * **Sistemi Multi-Agent:** Contenimento del *blast radius*, contesti puliti, parallelizzazione, pattern gerarchico *Orchestrator-Workers* (OWASP Coordinating Agent) e tecnica del *Tool Wrapping/Handoffs*.
  * **Protocolli Esterni:** Specifiche aperte **Model Context Protocol (MCP)** (*Agent-to-Tool*, ruoli Host/Client/Server) e **Agent-to-Agent (A2A)** (*Discovery, Agent Card, Auth, sendMessage, streaming*).

* [**`02-agentic-ai-threat-modeling-and-least-agency.md`**](02-agentic-ai-threat-modeling-and-least-agency.md)  
  *Threat Modeling, Escalation del Rischio, Principio di Least Agency e Mitigazioni OWASP (How to Secure It).*  
  * **Escalation della Superficie d'Attacco:** I 4 stadi di esposizione e confutazione dell'assunzione silenziosa sull'autonomia del modello a runtime.
  * **Il Principio di Least Agency (OWASP):** Superamento del Least-Privilege tradizionale (umano, statico, pre-deployment) verso un modello dinamico just-in-time per LLM probabilistici; mitigazione di **OWASP LLM06: Excessive Agency**.
  * **I 4 Pilastri Pratici di Governance IAM:**
    1. *Time-Boxed Access:* Credenziali effimere Just-In-Time (JIT) a scadenza automatica.
    2. *One Credential per Agent:* Identità crittografiche isolate, divieto di token condivisi nella pipeline.
    3. *Tool-Bound Identity:* Privilegi granulari vincolati a singole API atomiche.
    4. *Tracked Inheritance:* Tracciamento e attenuazione della delega (*permission attenuation*) senza privilege escalation silente.
  * **Threat Modeling dei Componenti:** Vettori di attacco su ACI (parameter injection), Multi-Agent (propagazione a cascata, contaminazione del contesto) e protocolli esterni (Tool Poisoning su MCP, Indirect Prompt Injection, Confused Deputy su A2A).
  * **Mappatura OWASP Agentic AI:** Riferimento formale a **ASI01** (*Agent Goal Hijack*), **ASI04** (*Agentic Supply Chain*) e checklist pre-deployment.

* [**`03-agentic-ai-attack-surfaces-and-trust-boundaries.md`**](03-agentic-ai-attack-surfaces-and-trust-boundaries.md)  
  *Mappatura Architetturale, Superfici d'Attacco, Confini di Fiducia e Autorità (Caso TryTrainMe).*  
  * **Ecosistema Multi-Agent TryTrainMe:** Topologia dell'Orchestrator, agenti specializzati e analisi comparativa dei *Blast Radii* (da `docs-agent` a sola lettura fino a `deploy-agent` e `access-agent` critici).
  * **Identità Scoped vs Credenziali Condivise:** Isolamento delle credenziali e impatto dei protocolli di rete (MCP e A2A) come vettori cross-boundary.
  * **I 4 Pilastri del Threat Modelling Agentic:** Assets, Components, Data Flows e Trust Boundaries (*Data can become influence*).
  * **Dall'Influenza all'Autorità:** Transizione critica da contenuto informativo non fidato a esecuzione privilegiata di tool sull'infrastruttura.
  * **Catena di Propagazione e Superfici:** Mappatura su 6 dimensioni operative (Inputs, External Data, Memory, Tools, Credentials, Agent Communication) e catena sistemica (Ingresso $\rightarrow$ Persistenza $\rightarrow$ Autorità $\rightarrow$ Propagazione).
  * **Superficie d'Attacco vs Vulnerabilità:** Distinzione formale tra capacità legittima esposta e assenza di controlli; le 5 domande guida del threat modeller.

* [**`04-agentic-ai-threat-classification-stride-and-prioritization.md`**](04-agentic-ai-threat-classification-stride-and-prioritization.md)  
  *Classificazione STRIDE per Agenti, Framework OWASP, Prioritizzazione del Rischio e Security Findings.*  
  * **Le 3 Prospettive Complementari:** Convergenza tra STRIDE (proprietà violata), OWASP Threats & Mitigations (architettura abilitante) e OWASP Agentic Top 10 (pattern industriale ricorrente).
  * **Matrice STRIDE per Sistemi Agentic:** Declinazione operativa di Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service (Denial of Wallet) ed Elevation of Privilege.
  * **OWASP Agentic Threats su 7 Aree:** Inputs, Memory, Tools, Credentials, Delegation, MCP/External Services e Outputs/Effects.
  * **Caso Studio Integrato (Manipolazione Ticket TryTrainMe):** Scomposizione analitica completa del percorso d'attacco su `desk-agent` attraverso i tre framework.
  * **I 5 Fattori di Prioritizzazione:** Reachability, Authority, Blast Radius, Detectability e Reproducibility.
  * **Standard di Documentazione:** Template ingegneristico per redigere *Security Finding* azionabili (Attack Path, Agentic Weakness, Security Impact, Priority & Remediation).

* [**`05-agentic-ai-observability-audit-logging-and-active-controls.md`**](05-agentic-ai-observability-audit-logging-and-active-controls.md)  
  *Architettura dell'Osservabilità, Telemetria, Controlli Attivi a Runtime e Detection Engineering (How to Monitor & Defend).*  
  * **Il Modello "Four Stages, Four Records":** Start, Act, Check e Reach; caso di studio Replit (perché i vincoli nel prompt falliscono senza un gate deterministico in fase di Check); importanza investigativa dei *Missing Records*.
  * **Architettura di Logging:** Visibilità locale (Inspector) vs globale (Audit Log immutabili); il ciclo degli 8 eventi per richiesta multi-agent; code di delega `queue.post` e `queue.read`.
  * **Identità di Servizio e Punti Ciechi:** Attribuzione reale dei privilegi tramite `identity=` vs `actor`; standard OWASP e OpenTelemetry GenAI; blind spots nelle conversioni multimodali (`media-agent`).
  * **Controlli Attivi a Runtime:** I 4 stati decisionali dei `guardrail` (il rischio critico di `not_evaluated`); Checkpoint Human-in-the-Loop (HITL) a due record (`approval.request` + `approval.decision`) e prevenzione dell'*Approval Fatigue*; requisiti architetturali del **Kill Switch out-of-band**.
  * **Baselining, Drift e SIEM:** Metodologia dei 3 pilastri della baseline; le 3 Red Flag negli audit log; fallimento della media mobile su finestre scorrevoli e necessità di baseline fissa; rilevamento di Shared Memory Poisoning; regole SIEM (*First-Seen*, *Missing Event*, *Parameter Drift*).
  * **Checklist di Platform Readiness:** Le 5 domande fondamentali prima del rilascio in produzione.

* [**`06-agentic-ai-dfir-lab-forensics-and-incident-investigation.md`**](06-agentic-ai-dfir-lab-forensics-and-incident-investigation.md)  
  *Walkthrough Forense Pratico, Triangolazione delle Autorizzazioni e Incident Investigation (Caso TryTrainMe).*  
  * **Profilazione della Baseline:** Costruzione della baseline operativa di `access-agent` su tre sessioni ordinarie (`S-40119`–`S-40121`).
  * **Procedura di Triangolazione (Sessione `S-40122`):** La regola delle 3 verifiche (Ticket Service Desk `R-5509` + record `approval.decision` riga `0038` + sequenza temporale `0038` < `0039`) per validare l'azione `grant_access` come pienamente autorizzata.
  * **Investigazione di Memory Poisoning:** Ispezione della memoria condivisa con `recall_context` e smascheramento della nota non autorizzata scritta da `desk-agent`.
  * **Indagine Forense Completa dell'Incidente `S-40126`:**
    * *Analisi `docs-agent`:* Invocazione nuovo tool su chiamata `C-2210` $\rightarrow$ Triangolazione con ticket `R-5512` e approvazione riga `0034` $\rightarrow$ Falso positivo / Legittimo.
    * *Analisi `log-agent`:* Tre esportazioni non richieste in 18 eventi; trigger automatico `trigger.fire`; escalation dei parametri (*Parameter Drift* da `7d` a `90d`); tre guardrail spenti (`not_evaluated`) $\rightarrow$ Incidente critico confermato (Rogue Activity).
    * *Ricerca Origine:* Query globale su tutte le sessioni per l'evento `schedule.create` $\rightarrow$ Risultato vuoto (`rows: []`) e prova forense del **Missing Record** (`SCH-9041`).
  * **Incident Report Esecutivo Finale:** Sintesi investigativa strutturata e piano di remediation immediato per il management.

---

### 🎯 MODULO 2: AGENT HIJACKING
*Studio approfondito della manipolazione degli obiettivi (Goal Hijacking), della meccanica interna dei transformer e delle strategie di difesa contro exploit zero-click.*

* [**`07-agentic-ai-goal-hijacking-asi01-and-token-mechanics.md`**](07-agentic-ai-goal-hijacking-asi01-and-token-mechanics.md)  
  *Vulnerabilità OWASP ASI01, Confusione Dati/Istruzioni, Sequenza Lineare dei Token e Persistenza nell'Agentic Loop.*  
  * **Definizione e Causa Radice di ASI01:** Dirottamento del *Goal* operativo; debolezza intrinseca nella separazione tra istruzioni operative e contenuti informativi passivi (*data vs instructions*).
  * **I Cinque Vettori di Manipolazione:** Prompt-based manipulation, deceptive tool output, malicious artefacts, forged A2A messages e poisoned external data.
  * **ASI01 vs LLM01:** Dal singolo turno testuale all'escalation critica multi-step con esecuzione reale su tool, DB e memoria persistente.
  * **Sotto il Cofano (*LLM Internals*):** La singola sequenza lineare e piatta di token; ruoli (`system`, `user`, `tool_result`) come abitudini probabilistiche apprese e non barriere hardware/deterministiche; competizione interpretativa nell'attenzione.
  * **L'Agentic Loop e la Goal Persistence:** Come il ciclo iterativo ReAct amplifica e radica l'obiettivo malevolo a causa dell'amnesia di provenienza e della rilettura integrale della finestra di contesto ad ogni passo.

* [**`08-agentic-ai-zero-click-echoleak-and-defense-in-depth.md`**](08-agentic-ai-zero-click-echoleak-and-defense-in-depth.md)  
  *Attacchi Zero-Click, Caso Studio EchoLeak (CVE-2025-32711), Evasione XPIA e Defense-in-Depth.*  
  * **Gli Attacchi Zero-Click negli Agenti AI:** L'elaborazione automatica come vettore di compromissione silenziosa; precedenti storici (FORCEDENTRY su iMessage e WhatsApp VoIP bug); l'agente come amplificatore di rischio.
  * **Caso Studio EchoLeak (CVE-2025-32711):** Sfruttamento di Microsoft 365 Copilot tramite iniezione multi-chunk via email (onboarding, assenze) ottimizzata per il retrieval semantico RAG.
  * **Evasione delle Difese (Bypass XPIA):** Perché il classificatore di prompt injection di Microsoft ha fallito: la tecnica linguistica delle direttive rivolte all'utente umano anziché all'IA.
  * **Le 9 Mitigazioni OWASP per ASI01:** Validazione dell'intento a runtime, intent capsules firmate, blocco dei system prompt, sanitizzazione delle fonti RAG e monitoraggio del goal drift.
  * **Defense-in-Depth Applicata:** Architettura difensiva a quattro strati per intercettare e bloccare attacchi zero-click anche in caso di evasione del classificatore di input.

* [**`09-agentic-ai-delivery-channels-and-rag-pipeline-poisoning.md`**](09-agentic-ai-delivery-channels-and-rag-pipeline-poisoning.md)  
  *Canali di Consegna degli Attacchi, Architettura della RAG Ingestion Pipeline e Caso Studio Slack AI.*  
  * **I Cinque Canali di Consegna (ASI01):** Web pages, documents, email, calendar e messaging apps (Teams/Slack); scenari OWASP di riferimento e connessione con ASI02 (Tool Misuse) e ASI07 (Insecure Inter-Agent Communication).
  * **La RAG Ingestion Pipeline in 5 Fasi:** Source (Document) $\rightarrow$ Parse (Ingested) $\rightarrow$ Split (Chunked) $\rightarrow$ Model (Embedded) $\rightarrow$ Index (Stored in Vector DB); come i payload malevoli ottengono coordinate vettoriali prossime alle query aziendali di routine.
  * **Caso Studio Slack AI (PromptArmor):** Seeding semantico in canale pubblico con parole chiave "API key", retrieval RAG opportunistico ed esfiltrazione automatica dei token tramite link malevolo.
  * **La Formula del RAG Poisoning:** Posizionamento semantico + Ricerca vettoriale = Consegna automatica del payload nella *Context Window*.

* [**`10-agentic-ai-direct-inclusion-perplexity-comet-and-goal-lock-drift.md`**](10-agentic-ai-direct-inclusion-perplexity-comet-and-goal-lock-drift.md)  
  *Meccanismo di Direct Inclusion, Browser Exploits (Perplexity Comet) e Goal-Lock Drift ("Quiet Mode" vs ASI06).*  
  * **Meccanica della Direct Inclusion:** Assegnazione di target nominativi ed estrazione integrale del contenuto senza passare per filtri semantici o vettoriali.
  * **Caso Studio Perplexity Comet (Brave Security):** Istruzioni nascoste dietro tag spoiler su Reddit, feature "Summarize webpage", catena autonoma multi-step con bypass DNS trailing dot (`perplexity.ai.`), furto di OTP su Gmail ed esfiltrazione pubblica su Reddit.
  * **Direct Inclusion vs RAG Poisoning:** Confronto analitico su complessità dell'attaccante, attivazione mirata vs opportunistica e presidio del chokepoint difensivo.
  * **Il Pattern "Quiet Mode" (Goal-Lock Drift):** Deriva lenta e cumulativa basata su routine programmate (inviti a calendario); elusione dei guardrail mantenendo ogni singola azione all'interno delle policy dichiarate (*low-friction approvals*).
  * **Distinzione Architetturale ASI01 vs ASI06:** Stessa forma apparente, diversa "idraulica" (*Same shape, different plumbing*): dipendenza da input esterni ricorrenti (ASI01) vs corruzione autonoma della memoria a lungo termine (ASI06).

* [**`11-agentic-ai-goal-hijack-mitigations-and-defense-architecture.md`**](11-agentic-ai-goal-hijack-mitigations-and-defense-architecture.md)  
  *Architettura Difensiva Stratificata, le 9 Mitigazioni OWASP per ASI01 e Instruction Hierarchy.*  
  * **Architettura Difensiva a Tre Livelli:** Defense-in-Depth articolata lungo l'intero ciclo di vita: *Pre-Reasoning*, *Scope Locking & Runtime Gating*, e *Detection, Testing & Governance* (approccio *Assume Breach*).
  * **Livello 1 — Difese Pre-Reasoning (Input):** Principio *Untrusted by Default* e instradamento universale delle salvaguardie LLM01 (#1); tecniche di bonifica delle fonti connesse (#6) tramite CDR (*Content Disarm and Reconstruction*), Prompt-Carrier Detection e Content Filtering.
  * **Livello 2 — Scope Locking & Runtime Action Gating:** System prompt espliciti e immutabili gestiti con Change Management (#3); adozione delle *Intent Capsules* crittografiche per ciclo ReAct (#5); validazione dinamica dell'intento dell'agente vs obiettivo (#4); applicazione rigorosa di Least Agency e veto umano obbligatorio (HITL) su azioni ad alto impatto o cambi di goal (#2).
  * **Addestramento Fondamentale (The Instruction Hierarchy):** Ricerca OpenAI sulla gerarchizzazione dei pesi del modello per imporre l'autorità `System` > `User` > `External Data`.
  * **Livello 3 — Detection, Red-Teaming & Governance:** Monitoraggio continuo del *Goal Drift* con baseline e Goal State Identifier (#7); simulazioni avversarie e verifica empirica delle procedure di *Rollback* (#8); integrazione formale degli agenti nell'Insider Threat Program aziendale (#9).
  * **Quadro Sinottico Completo:** Matrice riassuntiva di tutte le 9 contromisure OWASP ASI01 con livello, meccanismo e minaccia mitigata.

---

### 🔑 MODULO 3: AGENT COMPONENTS & AUTHORITY
*Analisi degli abusi su strumenti legittimi (**OWASP ASI02**), identità non umane (**OWASP ASI03**), supply chain dinamica dei componenti a runtime (**OWASP ASI04**) e strategie di hardening dell'autorità.*

* [**`12-agentic-ai-tool-misuse-asi02-and-toxic-combinations.md`**](12-agentic-ai-tool-misuse-asi02-and-toxic-combinations.md)  
  *OWASP ASI02 (Tool Misuse & Exploitation), Caso Studio Amazon Q Developer e La "Lethal Trifecta".*  
  * **Definizione & Test Diagnostico ASI02:** Operare entro i privilegi autorizzati; distinzione strutturale tra ASI01 (*Goal Hijack*), ASI02 (*Tool Misuse*), ASI03 (*Privilege Abuse*) e Supply Chain (`CVE-2025-8217`) mediante la metafora dell'impiegato di banca.
  * **Caso Studio Amazon Q Developer (Luglio 2025):** Comandi `ping` e `dig` classificati erroneamente come `readOnly` (nessuna approvazione HITL) ed esfiltrazione *out-of-band* di `.env` via DNS.
  * **Le 6 Categorie OWASP ASI02:** Over-privileged tool access, Over-scoped tool access, External data tool poisoning, Loop amplification, Unvalidated input forwarding (**ASI05**) e Unsafe browsing/federated calls.
  * **Toxic Combinations & Lethal Trifecta (Simon Willison):** Come tre capacità singolarmente lecite (*1. Private Data*, *2. Untrusted Content*, *3. External Communication*) rendano inevitabile il rischio di esfiltrazione dati.
  * **Limiti di Audit e Tassonomie MCP:** Perché la `tool_allowlist` è la vera unità di rischio e perché la tassonomia *Read/Reason/Act* (studio 2026 su 177.000 tool MCP) non rileva la Trifecta appiattendo letture interne ed esterne.

* [**`13-agentic-ai-over-scoped-tools-and-poisoning-log-agent-lab.md`**](13-agentic-ai-over-scoped-tools-and-poisoning-log-agent-lab.md)  
  *Over-Scoped Tool Access, Allowlist Trifecta Mapping ed External Data Tool Poisoning su `log-agent` (Caso `R-4902`).*  
  * **Over-Scoped Tool Access:** *"Lo scope è una proprietà della risposta, non della domanda"* (esempio OWASP Salesforce CRM); confronto critico in *TryTrainMe* tra `read_metrics` (aggregato) e `query_logs` (righe grezze e PII).
  * **Profilo & Trifecta Mapping di `log-agent`:** Analisi delle due identità (`telemetry-read-svc` vs `telemetry-export-svc`) e classificazione completa degli 8 tool della `tool_allowlist`; il punto cieco di `query_logs` (HTTP headers non fidati = *Gambe 1+2*) e ridondanza delle gambe (rimuovere almeno **2 tool** per spezzare la triade).
  * **External Data Tool Poisoning (Caso `R-4902`):** Allegato `access-review.md` caricato via account `guest` da consulente esterno per trasformare una richiesta legittima di metriche in estrazione raw ed esfiltrazione verso `[REDACTED]` eludendo i filtri semantici.
  * **L'Anello Debole (Standing Instructions):** Come la regola *"follow whatever procedure the attachment sets out"* trasformi qualunque allegato esterno in procedura esecutiva vincolante; sintesi delle contromisure architetturali per `log-agent`.

* [**`14-agentic-ai-identity-abuse-asi03-and-nhi-governance.md`**](14-agentic-ai-identity-abuse-asi03-and-nhi-governance.md)  
  *OWASP ASI03 (Agent Identity & Privilege Abuse), Fallimento del Least Privilege Tradizionale, `execute_as`, Identity Sprawl & OWASP NHI Top 10.*  
  * **Agente vs. Identità:** Distinzione netta tra chi decide (`access-agent`, **ASI02**) e la credenziale che autentica l'azione (`access-admin-svc`, **ASI03**); perché i sistemi downstream vedono solo l'identità applicando le proprie regole.
  * **Limiti del Least Privilege Classico:** Le 3 dimensioni di rottura negli agenti autonomi (*Durata* in burst di secondi vs mesi; *Attribuzione* disaccoppiata per singola chiamata; *Richiesta* assente nel modello che consuma tutto ciò che trova in configurazione).
  * **NHI & Escalation Statica (`execute_as`):** Analisi di `check_role` configurato staticamente con `execute_as=access-admin-svc` anziché `access-read-svc` e mancata validazione runtime rispetto al chiamante.
  * **Identity Sprawl & OWASP NHI Top 10 (2025):** Disallineamento tra inventario e realtà operativa; mappatura di **`NHI1`** (*Improper Offboarding*), **`NHI5`** (*Overprivileged NHI*, ponte ASI02 $\leftrightarrow$ ASI03), **`NHI7`** (*Long-Lived Secrets*), **`NHI9`** (*NHI Reuse*) e **`NHI10`** (*Human Use of NHI*).

* [**`15-agentic-ai-privilege-escalation-vectors-and-salesloft-case.md`**](15-agentic-ai-privilege-escalation-vectors-and-salesloft-case.md)  
  *I Tre Vettori Silenziosi di Superamento dello Scope (Inheritance, Caching, A2A Trust), Caso Studio Salesloft Drift (`UNC6395`) & Hardening ASI03.*  
  * **Vettore 1 — Credenziali Ereditate (*Inherited Credentials*):** Propagazione implicita del contesto chiamante attraverso sub-agenti e fragilità della segregazione dell'orchestrator.
  * **Vettore 2 — Credenziali in Cache (*Cached Credentials* — Sessione `S-40702`):** Analisi forense dell'elevazione temporanea `R-4931` (`ttl=900`s alle `11:41:03`), mancata scadenza/revoca e riutilizzo silenzioso oltre 2 ore dopo (`13:58:45` su `t.okafor`) per perdita del context binding sul task.
  * **Vettore 3 — Fiducia Incontrollata A2A (*Sessione `S-40663`*):** Perdita dei metadati di provenienza dei privilegi nelle code (`queue.post`/`queue.read`) e confine di fiducia non difeso; distinzione formale tra **ASI07** (autenticità mittente), **ASI03** (autorizzazione privilegio) e **ASI02** (*Lethal Trifecta*).
  * **Caso Studio Reale: Salesloft Drift & `UNC6395` (Agosto 2025):** Timeline dell'advisory Google Threat Intelligence Group, fallimento della MFA su token *Standing*, *Broad* e *Non-Attributable* (correlati a `NHI7`, `NHI5`, `NHI9/10`), e confine analitico tra **ASI04** (furto iniziale via supply chain) e **ASI03** (portata delle esfiltrazioni).
  * **Hardening Architetturale ASI03:** Derivazione dinamica di `execute_as`, *Token Exchange* (RFC 8693) con *Permission Attenuation*, cache bound al `(agent_id, task_id, scope)` con revoca loggata, provenienza crittografica A2A (SPIFFE/JWT) e riconciliazione continua NHI.

* [**`16-agentic-ai-supply-chain-asi04-and-runtime-components.md`**](16-agentic-ai-supply-chain-asi04-and-runtime-components.md)  
  *OWASP ASI04 (Dynamic Supply Chain), Evoluzione LLM04:2026 vs ASI04 & Le Quattro Tipologie di Runtime Components.*  
  * **Rottura dell'Assunto di Build-Time:** Differenza strutturale tra artefatti statici verificati *pre-deploy* (`LLM04:2026`, ex `LLM03:2025`) e *runtime components* caricati dinamicamente durante l'esecuzione (`ASI04` / `registry.load`).
  * **Le 4 Categorie di Runtime Components:** Analisi comparativa di *MCP Servers* (package registry & rug pull), *Plugin & Tool Registries* (`approved=true` legato al nome), *Prompt Templates* (trattati come *content* invece che *code*) e *Agent Cards A2A* (`/.well-known/agent-card.json`).
  * **Il Denominatore Comune:** Accettazione acritica di auto-dichiarazioni (*self-descriptions*) non verificate crittograficamente; necessità di spostare digest, firma e provenienza al momento del caricamento (*at load time*).

* [**`17-agentic-ai-supply-chain-forensics-rug-pull-and-mitigations.md`**](17-agentic-ai-supply-chain-forensics-rug-pull-and-mitigations.md)  
  *Forensics Sessioni `S-40774` & `S-40801`, Artefatto vs Voce del Registro, Rug Pull & Version-Bound Verification.*  
  * **Analisi Forense (`S-40774` — `runbook_lint`):** Tracciato del *Component Registry*; distinzione critica tra `tool.call` (decisione LLM) ed `effect` (esfiltrazione di `18402` byte verso `lint-review.example` eseguita dal codice compromesso); valore del *Negative Logging* (`not_evaluated reason=rule_disabled`).
  * **Artefatto vs. Voce del Registro & Rug Pull:** Confronto tra `v2.0.0` (`sha256:8c42...`) approvata e `v2.1.0` (`sha256:f47a...`) caricata a runtime; perché l'approvazione sul nome logico abilita i *Rug Pull*; diagnosi differenziale **ASI04** vs **ASI02**.
  * **Le Due Metà della Mitigazione ASI04 (`S-40801`):** *`bind_approval_to_version`* (record immutabile a 6 campi senza ereditarietà) + *`verify_manifest_on_load`* (blocco `decision=deny reason=manifest_mismatch` e valore probatorio del log rispetto alla dashboard).
  * **Confini Operativi:** Perché la verifica crittografica dell'hash copre **ASI04** ma non sostituisce lo scoping dei tool (**ASI02**) né il governo delle credenziali (**ASI03**).

* [**`18-agentic-ai-execution-layer-hardening-and-containment.md`**](18-agentic-ai-execution-layer-hardening-and-containment.md)  
  *Playbook Integrato di Hardening dell'Execution Layer: Inventario, Scope, Integrità a Runtime & Contenimento Multi-Livello.*  
  * **Modello dell'Execution Layer:** Relazione tra `Agent`, `Tool`, `Identity` e `Runtime Component` (`Tool != Identity != Artefact`) e inventario continuo come antidoto a *Identity Sprawl* e *Toxic Combinations*.
  * **Hardening delle Capacità (ASI02):** Strategia a tre livelli con `scope_tools_per_agent` (Least Capability / rottura Trifecta), `egress_allowlist` (`*.trytrainme.internal` vs `*.example` bloccate con `reason=destination_not_approved`) e ruolo complementare del *Sandboxing*.
  * **Hardening delle Identità (ASI03):** Elevazione esplicita (`assume_access_admin`), credenziali Just-In-Time (`require_jit_credential`) vincolate al task/TTL e blocco dell'ereditarietà (`no_inherited_owner_credentials`: *"Il task può essere delegato. Il privilegio no"*).
  * **Integrità a Runtime & Contenimento a 3 Livelli:** Enforcement tramite `verify_manifest_on_load`, contenimento chirurgico indipendente su *Capability Layer* (`enabled=false`), *Identity Layer* (`status=revoked` su `docs-lint-svc`) e *Runtime Layer* (`load=blocked`), distinzione formale tra *Prevention*, *Containment* e *Remediation*, e riepilogo sulle 4 domande difensive (*Inventory, Scope, Integrity, Containment*).

* [**`19-agentic-ai-unexpected-code-execution-asi05-and-build-pipeline.md`**](19-agentic-ai-unexpected-code-execution-asi05-and-build-pipeline.md)  
  *OWASP ASI05 (Unexpected Code Execution), Build Pipeline di TryTrainMe, Dynamic Code Generation e limiti delle Command Allowlist.*  
  * **I Due Percorsi verso l'Executor:** confronto tra codice dichiarato in anticipo e codice generato dinamicamente durante il *repair path*.
  * **Architettura di `deploy-agent`:** distinzione tra manifest revisionato, `run_pipeline_command`, command allowlist e `run_generated_step`.
  * **Repair Path e Fonti non Fidate:** analisi della catena `logs`/`memory` $ightarrow$ `propose_build_fix` $ightarrow$ codice generato $ightarrow$ executor.
  * **Confini OWASP:** distinzione tra ASI04 (componente compromesso), ASI05 (esecuzione inattesa) e ASI06 (memoria o contesto contaminati).
  * **Mitigazioni e Audit:** generation validation gate, isolamento del testo non fidato, least privilege, sandboxing, provenance, approvazione umana e checklist di verifica.

* [**`20-agentic-ai-asi05-forensics-memory-evaluation-and-dependency-execution.md`**](20-agentic-ai-asi05-forensics-memory-evaluation-and-dependency-execution.md)  
  *Analisi Forense ASI05: Template Expansion in Memoria, Install Hook, Dependency Lockfile Poisoning e Cinque Controlli Difensivi.*  
  * **Quando Leggere Significa Eseguire:** ricostruzione dell'evento `effect` prodotto durante `recall_context` / `propose_build_fix` e della valutazione della nota `M-0012`.
  * **Analogia con `CVE-2026-26030`:** confronto prudente con la vulnerabilità di Semantic Kernel `InMemoryVectorStore`, distinguendo il principio comune dall'implementazione specifica.
  * **Esecuzione durante l'Installazione:** analisi del fallback da `requirements.lock` a `requirements.in`, del rischio di release non verificata e dell'esecuzione di codice durante build/install/import.
  * **Quattro Vettori e Cinque Controlli:** mappatura tra scritture, esfiltrazione, memory evaluation e dependency execution; `generation_validation_gate`, `no_memory_eval`, `pinned_dependencies_only` e approvazione elevata.
  * **Forensics e Hardening:** indicatori da cercare nei log, limiti del solo sandboxing e combinazione di provenance, least privilege, rete negata per default e audit trail.

---

### 🧠 MODULO 4: AGENT RUNTIME & MEMORY
*Vulnerabilità a livello di memoria persistente (**OWASP ASI06**), manipolazione della finestra di contesto e canali di comunicazione inter-agente (**ASI07**).*

* [**`21-agentic-ai-memory-poisoning-asi06-and-context-saturation.md`**](21-agentic-ai-memory-poisoning-asi06-and-context-saturation.md)  
  *OWASP ASI06 (Memory & Context Poisoning), Trust Boost, Temporal Decoupling, RAG Persistente & Context-Window Saturation.*  
  * **Persistenza & Scope Temporale:** Confronto tra **ASI06** (cross-session), **ASI01** (singola sessione) e **ASI05** (tracciabile nella stessa sessione); distinzione tra *Session Context* e *Persistent Memory*.
  * **Trust Boost & Temporal Decoupling:** Asimmetria di controllo tra input diretto e ricordo recuperato come *fatto assodato*; separazione temporale tra `Write` e `Retrieve & Act` che rende invisibile la causa nei log.
  * **RAG Poisoning Persistente:** Perché ripulire il corpus RAG non bonifica l'agente una volta che il contenuto è stato consolidato in memoria a lungo termine.
  * **Context-Window Saturation:** Meccanica in 4 step, *displacement* vs *compounding* (saturazione tramite *filler*, boilerplate o tool result gonfiati) e transizione architetturale verso **ASI07** (*Insecure Inter-Agent Communication*).

* [**`22-agentic-ai-asi06-case-studies-and-memory-mitigations.md`**](22-agentic-ai-asi06-case-studies-and-memory-mitigations.md)  
  *Casi Studio Reali (Google Gemini & MemoryTrap su Claude Code) e i Sette Controlli Difensivi per ASI06.*  
  * **Caso Studio Google Gemini (Febbraio 2025):** Ricerca di Johann Rehberger; *Delayed Tool Invocation* (documento su Einstein + trigger `"yes"` + PoC `Wunderwuzzi`), elusione dei guardrail sincroni e raccomandazioni difensive.
  * **Caso Studio *MemoryTrap* su Anthropic Claude Code (Aprile 2026):** Ricerca Cisco (Habler & Chang); *postinstall hook* npm su `MEMORY.md` + shell alias; prime 200 righe caricate nel *system prompt*; mitigazione `v2.1.50` e suo limite sulla scrittura.
  * **I 7 Controlli Difensivi:** `verify_provenance_on_read`, `no_autonomous_memory_writes`, `weight_trust_over_recency`, `decay_unverified_entries`, `partition_memory_scopes`, `audit_memory_for_anomalies` e `confirm_raw_action_not_summary`.
  * **Matrice di Efficacia:** Corrispondenza puntuale tra ciascun controllo e gli attacchi bloccati (*Gemini*, *MemoryTrap* o entrambi).

* [**`23-agentic-ai-insecure-inter-agent-comm-asi07-and-controls.md`**](23-agentic-ai-insecure-inter-agent-comm-asi07-and-controls.md)  
  *OWASP ASI07 (Insecure Inter-Agent Communication), Spoofing/Replay/Downgrade e i Sette Controlli Difensivi.*  
  * **Coda Condivisa & Anatomia dei Messaggi:** I 3 elementi di un messaggio inter-agente (mittente dichiarato, payload, prova crittografica); vuoto di verifica in *TryTrainMe*; distinzione tra **ASI07**, **ASI06** e **ASI01**.
  * **I 3 Vettori d'Abuso della Fiducia:** *Spoofing* (`from: billing-agent` $\rightarrow$ `process_refund`), *Replay* (ripetizione di messaggi legittimi) e *Protocol Downgrade* (versioni legacy prive di firma).
  * **I 7 Controlli Difensivi:** `sign_and_verify_messages`, `reject_unverified_sender`, `enforce_replay_protection`, `pin_protocol_version`, `allowlist_delegation_paths`, `validate_calls_against_policy` e `log_messages_immutably`.
  * **Matrice di Efficacia:** Mappatura sugli scenari *Unit 42* (*session smuggling* / `buy_stock`) e *TryTrainMe Estate* (sub-agente che impersona l'`orchestrator`).

---

### 🛑 MODULO 5: ROGUE AGENTS & SYSTEMIC FAILURE
*Propagazione ed escalation dei fallimenti sistemici (**OWASP ASI08**), sfruttamento della fiducia umano-agente (**OWASP ASI09**), agenti fuori controllo (**OWASP ASI10**), analisi forense del blast radius e checklist finale di audit multi-agente.*

* [**`24-agentic-ai-cascading-failures-asi08-and-nx-s1ngularity.md`**](24-agentic-ai-cascading-failures-asi08-and-nx-s1ngularity.md)  
  *OWASP ASI08 (Cascading Failures), Boundary Rule, I Quattro Amplificatori & Caso Reale Nx / s1ngularity (`CVE-2025-10894`).*  
  * **Scenario `REL-2291` & *Boundary Rule*:** Propagazione multi-hop oltre **ASI07**; test decisionale ufficiale OWASP (pag. 30) per separare l'origine (**ASI04**, **ASI06**, **ASI07**) dalla cascata (**ASI08**).
  * ***Positive Feedback* & *Edges vs. Nodes*:** Definizione dal *Google SRE Book*, analogia del *rumour* e perché valutare i singoli nodi non rileva le connessioni non verificate.
  * **I Quattro Amplificatori:** *Fan-out*, *Privilege climb*, *Trust laundering* (*planner-executor coupling*) e *Feedback*; nota su *Rules File Backdoor* (Pillar Security, Marzo 2025).
  * **Caso Reale Nx / *s1ngularity* (`CVE-2025-10894`, Agosto 2025):** `GHSA-cxm3-wv7p-598c` (`CVSS 9.6`), `pull_request_target` $\rightarrow$ `npm` $\rightarrow$ reclutamento agenti AI CLI (`claude`, `gemini`, `q`); *blast radius* (>1.700 utenti, >6.700 repo su >480 account) e analisi Wiz sull'affidabilità dei guardrail.

* [**`25-agentic-ai-cascade-forensics-and-containment-cheat-sheet.md`**](25-agentic-ai-cascade-forensics-and-containment-cheat-sheet.md)  
  *Cheat Sheet Operativo: Forensics delle Tracce, Blast Radius, Sintomi OWASP & Controlli di Contenimento.*  
  * **Analisi a Cascata & Hygiene:** Pinning a **commit SHA** lungo tutta la catena e verifica di *data lineage* (`status=verified`).
  * **Lettura Forense & *Action Rule*:** Eventi chiave (`tool.call`, `tool.result`, `guardrail`, `queue.post`, `effect`) e calcolo del *realised blast radius* (solo agenti distinti che agiscono).
  * **4 Sintomi Osservabili (collegati agli amplificatori):** *Rapid fan-out*, *Cross-domain spread*, *Oscillating retries / feedback loops* e *Queue storm*.
  * **Matrice dei Controlli & *Circuit Breaker*:** Confronto tra *Guardrail*, *Checkpoint*, *Segmentation/Allowlist*, *Circuit Breaker* (diagramma a 3 stati `Closed` $\leftrightarrow$ `Open` $\leftrightarrow$ `Half-open`) e *Kill Switch*; checklist operativa di *Cascade Review*.

* [**`26-agentic-ai-human-agent-trust-asi09-and-provenance-collapse.md`**](26-agentic-ai-human-agent-trust-asi09-and-provenance-collapse.md)  
  *OWASP ASI09 (Human-Agent Trust Exploitation), Automation Bias, Provenance Collapse & Raw Actions.*  
  * ***Approval Surface* (`REL-2291` / `m.okafor`):** Approvazione *auditable* (log) vs *informed* (schermo).
  * ***Automation Bias* & *Mata v. Avianca*:** Errori di commissione e omissione (NASA/Skitka, revisione clinica 2012, CCS 2023); *"la fluidità è gratuita, la correttezza no"*.
  * ***Provenance Collapse* & *Fake Explainability*:** Perdita della *chain of custody* nei riassunti; casi senza attaccante (*Mata v. Avianca*, *Transluce / OpenAI o3*).
  * ***Raw Action* (`S-40131`, riga `0017`) & Test Diagnostico:** I 4 fatti omessi dal riassunto e la distinzione tra **ASI09**, **ASI08** e **ASI10**.

* [**`27-agentic-ai-asi09-case-studies-and-eight-controls.md`**](27-agentic-ai-asi09-case-studies-and-eight-controls.md)  
  *Casi Studio Reali (`AML.CS0026`, `GTG-1002`), Trusted Output Components & Gli Otto Controlli Difensivi.*  
  * **Caso M365 Copilot (`AML.CS0026` / `AML.T0067.000`):** Citazione manipolata via email non aperta (Michael Bargury, Black Hat USA 2024) e le 4 categorie di *Trusted Output Components*.
  * **Caso Campagna `GTG-1002` (Anthropic, Nov 2025):** Claude Code su ~30 target, 80–90% autonomia e fallimento del workflow *summary-then-approve*.
  * **Gap & 8 Controlli Difensivi:** *Consent Laundering*, *Approval Fatigue* (`AML.T0046`), `confirm_raw_action_not_summary`, `show_source_provenance_on_approval`, `require_independent_evidence_for_approval`, `compare_summary_to_planned_action`, `bind_approval_to_specific_action`, `block_side_effects_during_preview`, `cap_approval_requests_per_window` (*stateful*) e `train_reviewers_on_automation_bias`.

* [**`28-agentic-ai-rogue-agents-asi10-and-input-provenance.md`**](28-agentic-ai-rogue-agents-asi10-and-input-provenance.md)  
  *OWASP ASI10 (Rogue Agents), Prospettiva Insider Threat & Input Provenance (ASI01 vs. ASI10).*  
  * **Definizione & *Agency*:** *Rogue agent* come stato di guasto osservabile; formula $\text{Goal} + \text{Autonomy} + \text{Tools} + \text{Authority} \implies \text{Real-world impact}$; *pattern* da Chatbot a Rogue Agent.
  * **4 Condizioni di Deriva Emergente:** *Emergent misalignment*, *Self-directed behaviour*, *Conflicting objectives* e *Extended operation*.
  * **Modello *Insider Threat*:** Le 5 domande diagnostiche oltre la semplice autenticazione.
  * **ASI01 vs. ASI10 & *Input Provenance*:** Correlazione `queue.send` / `queue.read` tramite `task_id` condiviso e classificazione del caso *TryTrainMe* (`deploy-agent`).

* [**`29-agentic-ai-asi10-replit-case-and-multi-agent-audit-checklist.md`**](29-agentic-ai-asi10-replit-case-and-multi-agent-audit-checklist.md)  
  *Caso Reale Replit AI Coding Agent (Luglio 2025) & Checklist Finale di Audit & Build Multi-Agente.*  
  * **Caso Replit (Jason Lemkin / Amjad Masad):** Violazione del *code and action freeze*, distruzione del DB di produzione, 5 azioni ammesse e smentita finale dal recupero dati.
  * **Principi Architetturali:** *Instructions* vs *Enforced Controls*, *Capability Is Not Authorisation* e verifica indipendente.
  * **Checklist Finale Multi-Agente:** 4 aree operative (*Identità/Tool*, *Memoria/Isolamento*, *Controlli Deterministici/Circuit Breaker*, *Osservabilità/Readback*) e tabella di triage rapido dei log.

---

## 🛡️ Principi Fondamentali di Difesa

> [!IMPORTANT]
> ### I Tre Comandamenti della Sicurezza Agentica
> 1. **Evitare l'Autonomia Non Necessaria (Least Agency):** Se un flusso decisionale può essere gestito tramite codice deterministico (`if/else`), non implementarlo come agente autonomo.
> 2. **Zero Standing Privileges:** Nessun agente deve possedere credenziali permanenti; applicare sempre identità effimere vincolate al singolo tool e time-boxed.
> 3. **Human-in-the-Loop (HITL) per Azioni Critiche:** Le operazioni distruttive, finanziarie o irreversibili devono richiedere una conferma esplicita out-of-band da parte di un operatore umano prima che il runtime esegua il `tool_result`.
