# 🛡️ Agent Goal Hijack Mitigations & Defense Architecture (OWASP ASI01)

* **Dominio:** Agentic AI Security, Goal Hijack Defense Architecture, Runtime Policy Enforcement, Intent Validation, Defense-in-Depth, Security Governance
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI01: Agent Goal Hijack – Mitigations #1–#9), OWASP Securing Agentic Applications Guide, OpenAI Research ("The Instruction Hierarchy")
* **Modulo TryHackMe:** Modulo 2 — Agent Hijacking (Stanza 5: ASI01 Comprehensive Mitigations & Defense Architecture)
* **Scopo:** Guida metodologica e architetturale completa per implementare le nove contromisure raccomandate da OWASP a protezione di sistemi agentici da **ASI01 (Agent Goal Hijack)**, strutturata lungo i tre livelli della difesa in profondità: **Pre-Reasoning Input Defenses**, **Scope Locking & Runtime Gating**, e **Detection, Red-Teaming & Governance** (*Assume Breach*), con disamina della ricerca sulla *Instruction Hierarchy*.

---

## 1. L'Architettura Difensiva Stratificata per ASI01

Proteggere un agente autonomo dal dirottamento degli obiettivi (**Agent Goal Hijack**) è un problema che non ammette una singola soluzione tecnica (*no silver bullet*). Poiché i modelli linguistici elaborano i dati all'interno della stessa finestra di attenzione delle istruzioni, la difesa richiede un'architettura **Defense-in-Depth** distribuita su **tre livelli operativi sequenziali**:

```
┌────────────────────────────────────────────────────────────────────────┐
│            ARCHITETTURA DIFENSIVA A TRE LIVELLI PER ASI01              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ LIVELLO 1: PRE-REASONING INPUT DEFENSES ]                           │
│   • Mitigation #1: Trattare tutti gli input come non fidati (LLM01)    │
│   • Mitigation #6: Bonifica fonti connesse (CDR, Carrier Det., Filter) │
│                               │                                        │
│                               ▼                                        │
│  [ LIVELLO 2: SCOPE LOCKING & RUNTIME ACTION GATING ]                  │
│   • Mitigation #3: System Prompt espliciti, immutabili e controllati   │
│   • Mitigation #5: Intent Capsules crittografiche per ciclo ReAct      │
│   • Mitigation #4: Validazione dinamica dell'intento a runtime         │
│   • Mitigation #2: Least Agency e diritto di veto umano (HITL)         │
│                               │                                        │
│                               ▼                                        │
│  [ LIVELLO 3: DETECTION, RED-TEAMING & GOVERNANCE (ASSUME BREACH) ]   │
│   • Mitigation #7: Monitoraggio continuo del Goal Drift e baseline     │
│   • Mitigation #8: Red-Teaming periodico e test di Rollback            │
│   • Mitigation #9: Integrazione formale nell'Insider Threat Program    │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Livello 1: Difese Pre-Reasoning (Filtrare Prima del Ragionamento)

Le prime contromisure intervengono all'ingresso della pipeline, **prima ancora che il contenuto esterno raggiunga la Context Window del modello**:

### Mitigation #1: Trust Nothing (Instradamento Uniforme delle Difese)
> *"Trattare tutti gli input in linguaggio naturale [...] come non fidati. Instradarli attraverso le stesse salvaguardie di validazione degli input e di difesa dalla prompt injection definite in LLM01:2025 prima che possano influenzare la selezione degli obiettivi, la pianificazione o le chiamate ai tool."* — **OWASP**
* **Applicazione Universale:** Le difese da *Prompt Injection* (`LLM01`) non devono proteggere solo la chat dell'utente, ma devono essere applicate senza eccezioni a ogni flusso dati: email, pagine web, allegati PDF, inviti di calendario o messaggi Slack.

### Mitigation #6: Sanitise, Sanitise, Sanitise (Bonifica delle Fonti Connesse)
> *"Sanitizzare e validare qualsiasi fonte dati connessa [...] utilizzando CDR, rilevamento dei prompt-carrier e content filtering prima che i dati possano influenzare gli obiettivi o le azioni dell'agente."* — **OWASP**

OWASP prescrive tre tecniche complementari per la bonifica a monte:
1. **CDR (Content Disarm and Reconstruction):** Smonta i documenti e gli input eliminando metadati invisibili, script e tag non strutturati, ricostruendo da zero un file contenente solo elementi sicuri. Neutralizza exploit *zero-day* senza dover classificare la minaccia.
2. **Prompt-Carrier Detection:** Classificatori semantici addestrati a riconoscere pattern di comando imperativi nascosti nei testi. *(Nota: come dimostrato da EchoLeak con XPIA, possono essere elusi da comandi rivolti all'utente umano anziché all'IA).*
3. **Content Filtering:** Regole deterministiche tradizionali (blocklist di domini di esfiltrazione, liste di parole vietate, restrizioni di formato) per bloccare vettori noti.

> **Regola Fondamentale:** Se lo stadio di ingresso fallisce, l'istruzione malevola entra nella *Context Window* e compete ad armi pari con le istruzioni di sistema per il controllo del modello.

---

## 3. Livello 2: Definizione dello Scope e Sigillatura Preventiva (*Scope Locking*)

Una volta sanitizzati gli input, il secondo livello governa **ciò che l'agente è autorizzato a essere**, vincolando formalmente il suo mandato operativo:

### Mitigation #3: Lock It Down, Write It Down (System Prompt Bloccati)
> *"Definire e bloccare i system prompt dell'agente affinché le priorità degli obiettivi e le azioni consentite siano esplicite e verificabili. Le modifiche agli obiettivi o alle definizioni di ricompensa devono passare attraverso il configuration management e l'approvazione umana."* — **OWASP**
* **Implementazione:** Le istruzioni fondative dell'agente devono risiedere in repository versionati con approvazione formale (*Change Management*). Nessun prompt o dato a runtime deve poter ridefinire le priorità o i limiti operativi base dell'agente.

### Mitigation #5: Seal the Goal (Le "Intent Capsules")
> *"Durante la costruzione degli agenti, valutare l'uso delle 'intent capsule', un pattern emergente per vincolare l'obiettivo dichiarato, i vincoli e il contesto a ciascun ciclo di esecuzione all'interno di un involucro firmato che ne limiti l'uso a runtime."* — **OWASP**
* **Meccanismo Tecnico:** All'avvio di ogni ciclo ReAct, l'obiettivo originario dell'utente, i limiti del task e il contesto autorizzato vengono sigillati all'interno di un pacchetto crittografico firmato. Se un payload tenta di alterare l'obiettivo *durante* l'esecuzione multi-step, la firma decade e l'esecuzione viene interrotta prima che il danno si propaghi.

---

## 4. Livello 2 (Cont.): Controlli e Autorizzazioni a Runtime (*Action Gating*)

Governa **ciò che l'agente è autorizzato a fare al momento dell'esecuzione**:

### Mitigation #4: Check Before You Act (Validazione Dinamica dell'Intento)
> *"A runtime, validare sia l'intento dell'utente sia l'intento dell'agente prima di eseguire azioni ad alto impatto o che alterano l'obiettivo. Richiedere conferma [...] ogni volta che l'agente propone azioni che deviano dal task o dallo scope originale."* — **OWASP**
* **Verifica dell'Azione Proposta:** Un motore deterministico confronta ogni invocazione di tool proposta dal modello con l'obiettivo iniziale sigillato (Mitigazione #3/#5). In caso di discrepanza (*intent mismatch*, come interrogare DB finanziari a fronte di una domanda su procedure HR), l'azione viene sospesa e registrata.

### Mitigation #2: Least Privilege, Human Veto (Minimo Privilegio e Diritto di Veto)
> *"Minimizzare l'impatto del dirottamento degli obiettivi applicando il principio del minimo privilegio per i tool dell'agente e richiedendo l'approvazione umana per azioni ad alto impatto o che modificano l'obiettivo."* — **OWASP**
* **Contenimento del Blast Radius:** Limitare strettamente i tool esposti (*Least Agency*). Per qualsiasi azione distruttiva, irreversibile o che implichi un cambio di obiettivo, deve scattare un Checkpoint con veto obbligatorio da parte di un operatore umano (*Human-in-the-Loop*).

| # | Mitigazione OWASP | Stadio Operativo | Meccanismo Principale |
| :--- | :--- | :--- | :--- |
| **#3** | **Lock It Down** | *Design / Configuration* | System prompt espliciti, immutabili e tracciati da *Change Management*. |
| **#5** | **Seal the Goal** | *Start of ReAct Cycle* | *Intent Capsule* firmata crittograficamente per ogni ciclo esecutivo. |
| **#4** | **Check Before You Act** | *Runtime Pre-Execution* | Validazione deterministica tra azione proposta e obiettivo originario. |
| **#2** | **Least Privilege & Veto** | *Runtime Action Gating* | Permessi minimi sui tool e approvazione umana (HITL) su azioni critiche. |

---

## 5. Addestramento Fondamentale: The Instruction Hierarchy (OpenAI Research)

Tutti i controlli OWASP sono barriere esterne applicate dagli sviluppatori. Tuttavia, la ricerca accademica e industriale interviene anche **a monte (*upstream*)**, agendo direttamente sul modo in cui l'LLM pesa i token:

* **Il Limite del Modello Vanilla:** Un LLM non segmentato attribuisce per impostazione predefinita la stessa autorità interpretativa a tutti i token della *Context Window*.
* **La Ricerca "Instruction Hierarchy" (OpenAI):** Propone di addestrare strutturalmente i modelli a **rispettare una gerarchia rigida di autorità delle istruzioni in base alla loro provenienza**:
  $$\text{System Instructions} > \text{User Instructions} > \text{Tool Results / External Data}$$
* **Sinergia Difensiva:** L'evoluzione della sicurezza agentica procede su due binari complementari: l'addestramento dei modelli secondo la *Instruction Hierarchy* a livello di pesi, e le nove mitigazioni **OWASP ASI01** a livello architetturale ed applicativo.

---

## 6. Livello 3: Rilevamento, Red-Teaming e Governance (*Assume Breach*)

Poiché nessun insieme di filtri preventivi può garantire il 100% di efficacia, il terzo livello adotta la postura **Assume Breach** (ipotizzando che il payload sia penetrato):

```
┌────────────────────────────────────────────────────────────────────────┐
│           PROGRESSIONE OPERATIVA: BUILD IT, TEST IT, HOUSE IT          │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ 1. BUILD IT ] ──► Mitigation #7: Watch the Drift                    │
│                      Logging continuo, baseline & tracking Goal ID     │
│                               │                                        │
│                               ▼                                        │
│  [ 2. TEST IT ]  ──► Mitigation #8: Hijack Yourself First              │
│                      Simulazioni Red-Team & verifica del Rollback      │
│                               │                                        │
│                               ▼                                        │
│  [ 3. HOUSE IT ] ──► Mitigation #9: Agents Are Insiders Too            │
│                      Integrazione nell'Insider Threat Program aziendale│
└────────────────────────────────────────────────────────────────────────┘
```

### Mitigation #7: Build It — Watch the Drift (Monitoraggio e Goal State Tracking)
* **Goal State Identifier:** Ove architetturalmente possibile, associare un ID univoco all'obiettivo attivo e monitorarne l'invarianza tra i turni.
* **Baseline e Alert Automatici:** Documentare i pattern abituali di esecuzione dell'agente. Rilevare sia deviazioni improvvise sia derive lente (*slow drift*) prima che causino danni.

### Mitigation #8: Test It — Hijack Yourself First (Red-Teaming e Verifica del Rollback)
* **Oltre l'Esecuzione dell'Exploit:** Il test avversario non deve solo verificare se un Goal Hijack ha successo, ma deve **convalidare empiricamente che i meccanismi di Rollback siano in grado di riportare l'agente all'ultimo stato sicuro noto (*last known-good state*)**.
* Rilevare un attacco senza poter annullare le azioni dell'agente costituisce solo metà di un controllo di sicurezza.

### Mitigation #9: House It — Agents Are Insiders Too (Governance Insider Threat)
* **Integrazione nei Processi Aziendali:** Gli agenti autonomi operano con identità di servizio, token e credenziali esattamente come dipendenti interni.
* Anziché costruire silos operativi separati, gli agenti devono essere **inglobati nell'Insider Threat Program aziendale consolidato**, applicando alle entità AI la stessa telemetria UEBA, monitoraggio delle anomalie e procedure di indagine dedicate agli account privilegiati.

---

## 7. Quadro Sinottico Completo delle 9 Mitigazioni OWASP per ASI01

| # | Nome Mitigazione OWASP | Livello Difensivo | Meccanismo Architetturale | Minaccia Specificatamente Mitigata |
| :--- | :--- | :--- | :--- | :--- |
| **#1** | **Treat all inputs as untrusted** | Pre-Reasoning | Routing uniforme delle salvaguardie LLM01 su tutti i canali esterni. | Iniezione diretta e indiretta via prompt o dati esterni. |
| **#6** | **Sanitise data sources** | Pre-Reasoning | CDR, Prompt-Carrier Detection e Content Filtering a monte del RAG. | Ingestion di payload malevoli annidati in documenti o email. |
| **#3** | **Lock system prompts** | Scope Locking | System prompt espliciti e immutabili gestiti con Change Management. | Sovrascrittura non autorizzata del mandato fondativo. |
| **#5** | **Adopt Intent Capsules** | Scope Locking | Involucro firmato crittograficamente con obiettivo e vincoli per ciclo. | Alterazione dell'obiettivo durante l'esecuzione multi-step. |
| **#4** | **Validate intent at runtime** | Action Gating | Confronto dinamico tra azione proposta dal modello e task originale. | Deviazione operativa (*intent mismatch*) e Goal Drift. |
| **#2** | **Enforce least privilege & approval**| Action Gating | Minimo privilegio sui tool (Least Agency) e veto umano obbligatorio (HITL). | Azioni distruttive e alterazione degli obiettivi a runtime. |
| **#7** | **Log & monitor for goal drift** | Detection | Baseline comportamentale, Goal ID tracking e regole SIEM di anomalia. | Attacchi zero-click silenziosi e derive lente nel tempo. |
| **#8** | **Red-team goal override** | Testing | Simulazioni avversarie periodiche e verifica delle procedure di Rollback. | Fallimento dei meccanismi di ripristino in caso di incidente. |
| **#9** | **Insider threat integration** | Governance | Monitoraggio unificato delle identità agentiche nei programmi UEBA. | Uso improprio di credenziali interne e account privileged. |
