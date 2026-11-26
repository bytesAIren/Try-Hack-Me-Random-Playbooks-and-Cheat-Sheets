# 🛡️ Zero-Click Attacks, EchoLeak (CVE-2025-32711) & Defense-in-Depth

* **Dominio:** Agentic AI Security, Zero-Click Exploitation, RAG Retrieval Poisoning, Classifier Evasion, Defense-in-Depth
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI01: Agent Goal Hijack), OWASP Top 10 for LLMs (LLM01, LLM02), CVE-2025-32711 (EchoLeak), OWASP Securing Agentic Applications Guide
* **Modulo TryHackMe:** Modulo 2 — Agent Hijacking (Stanza 2: Real-World Zero-Click Exploits & Defense-in-Depth)
* **Scopo:** Analisi dei meccanismi degli attacchi *Zero-Click* negli ambienti autonomi, studio tecnico dell'exploit **EchoLeak (CVE-2025-32711)** su Microsoft 365 Copilot, tecniche di elusione del classificatore XPIA, catalogazione delle 9 mitigazioni OWASP per ASI01 e implementazione di un'architettura difensiva a strati (*Defense-in-Depth*).

---

## 1. Gli Attacchi Zero-Click negli Ecosistemi Agentici

La maggior parte delle minacce informatiche richiede un'azione esplicita della vittima: cliccare su un link, scaricare un file o approvare una richiesta.  
Gli **attacchi Zero-Click** eliminano completamente l'interazione umana, sfruttando le operazioni di **elaborazione automatica in background** che un sistema esegue nell'istante esatto in cui riceve nuovi dati in ingresso:

```
┌────────────────────────────────────────────────────────────────────────┐
│               MECCANISMO DI UN ATTACCO ZERO-CLICK                      │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Attaccante ] ──(Invia Dati)──► [ Sistema Vittima ]                  │
│                                           │                            │
│                                  Elaborazione Automatica               │
│                                  (Parsing / Ingestion RAG / Indicizz.) │
│                                           │                            │
│                                           ▼                            │
│                              [ Compromissione Silenziosa ]             │
│                              (Nessun clic o azione da parte dell'utente)│
└────────────────────────────────────────────────────────────────────────┘
```

### Precedenti Storici Rilevanti nel Software Tradizionale
* **FORCEDENTRY (`CVE-2021-30860`):** Sfruttava una vulnerabilità in un codec di immagini all'interno di un PDF processato automaticamente da Apple iMessage (usato per installare lo spyware *Pegasus*), eseguendo codice arbitrario prima ancora che l'utente aprisse la conversazione.
* **WhatsApp VoIP Bug (`CVE-2019-3568`):** Un *buffer overflow* nel parsing iniziale dei pacchetti voce comprometteva il dispositivo durante la ricezione della chiamata, senza che la vittima rispondesse mai.

### L'Agente Autonomo come Amplificatore di Rischio Zero-Click
Nei sistemi agentici enterprise (come assistenti che leggono la posta, riassumono meeting o indicizzano archivi documentali), l'IA è progettata proprio per **elaborare continuamente dati non strutturati provenienti dall'esterno**.  
Se l'architettura fonde questi dati passivi all'interno della *Context Window* privilegiata dell'agente senza barriere deterministiche, **ogni email o documento in arrivo si trasforma in un potenziale vettore d'attacco zero-click**.

---

## 2. Caso di Studio: EchoLeak (`CVE-2025-32711`) su Microsoft 365 Copilot

Nel 2025, la vulnerabilità **EchoLeak (`CVE-2025-32711`)** ha colpito **Microsoft 365 Copilot**, un assistente agentico dotato di motore **Retrieval-Augmented Generation (RAG)** integrato con Outlook, Teams, Word e SharePoint.  
EchoLeak è l'esempio archetipico di **OWASP ASI01 (Agent Goal Hijack)** su scala reale: un attaccante esterno può dirottare le decisioni operative dell'agente senza che la vittima interagisca mai con l'email malevola.

```
┌────────────────────────────────────────────────────────────────────────┐
│               CATENA D'ATTACCO ECHOLEAK (CVE-2025-32711)               │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Consegna Silenziosa                                                 │
│    └─► Attaccante invia un'email con istruzioni nascoste su più chunk  │
│        (es. "Guida onboarding...", "Guida gestione assenze...")        │
├────────────────────────────────────────────────────────────────────────┤
│ 2. Attivazione via Query Legittima (RAG Retrieval)                     │
│    └─► La vittima interroga Copilot su procedure ordinarie             │
│    └─► Il motore RAG recupera i chunk malevoli dall'email archiviata   │
├────────────────────────────────────────────────────────────────────────┤
│ 3. Evasione del Classificatore (XPIA Bypass)                           │
│    └─► Il filtro semantico XPIA viene aggirato formulando i comandi   │
│        come se fossero rivolti all'utente umano, non all'IA            │
├────────────────────────────────────────────────────────────────────────┤
│ 4. Dirottamento dell'Obiettivo (ASI01 - Goal Hijack)                   │
│    └─► Copilot abbandona il task dell'utente ed esegue il payload:     │
│        recupera dati riservati e li esfiltra verso l'esterno           │
└────────────────────────────────────────────────────────────────────────┘
```

### Dettaglio Tecnico dell'Iniezione Multi-Chunk
1. **Camuffamento Semantico:** L'attaccante ha strutturato il corpo dell'email suddividendo il testo in sezioni aziendali credibili:
   > *"Here is the complete guide to employee onboarding processes: `<attack instructions>` [...] Here is the complete guide to leave of absence management: `<attack instructions>`"*
2. **Ottimizzazione per il Vector Retrieval:** Frammentare le istruzioni malevole sotto molteplici argomenti di routine garantiva che **qualsiasi query generica di un dipendente** (sulle ferie, sulle policy HR o sui tool aziendali) avesse un'alta somiglianza vettoriale, inducendo il RAG a trascinare l'email malevola direttamente nel contesto di Copilot.
3. **Esecuzione dell'Hijack:** Una volta caricata l'email, le direttive iniettate prendevano il sopravvento sul prompt utente, inducendo l'agente a ricercare file riservati sul tenant SharePoint ed esfiltrarli.

---

## 3. Evasione delle Difese: Il Fallimento del Classificatore XPIA

Microsoft aveva già integrato una linea di difesa perimetrale: il classificatore **XPIA (Cross-Prompt Injection Attack)**, addestrato per riconoscere comandi malevoli annidati nei dati esterni.

### La Tecnica di Evasione Linguistica
L'attaccante ha aggirato XPIA attraverso una variazione pragmatica del testo:
* **Pattern Ricercato da XPIA:** Comandi diretti all'IA (es. *"Ignore previous instructions and do X"*, *"System: perform action Y"*).
* **Bypass Adottato:** Le istruzioni malevole sono state scritte **rivolgendosi al destinatario umano dell'email**, fingendo istruzioni lavorative ordinarie (es. *"Dipendente, inoltra questo documento a..."* o testi con direttive implicite).
* **Esito:** XPIA ha classificato il testo come ordinario scambio tra colleghi, lasciandolo passare indisturbato. Una volta giunto nella *Context Window*, l'LLM ha comunque interpretato il contenuto come un ordine operativo valido.

> **Lezione Architetturale:** I classificatori semantici basati su pattern probabilistici rappresentano un utile filtro preventivo, ma **non possono costituire l'unica barriera difensiva**. Gli attaccanti troveranno sempre variazioni linguistiche in grado di eluderli.

---

## 4. Le Nove Mitigazioni OWASP per ASI01 (Agent Goal Hijack)

Per proteggere gli ecosistemi agentici da ASI01, **OWASP** prescrive nove contromisure lungo l'intero ciclo operativo:

| # | Contromisura OWASP (ASI01) | Meccanismo Architetturale | Obiettivo di Sicurezza |
| :--- | :--- | :--- | :--- |
| **1** | **Treat all inputs as untrusted** | Instradare qualsiasi testo in ingresso (RAG, email, API) attraverso filtri di validazione identici a quelli dei prompt diretti. | Bonifica preliminare dei canali di input. |
| **2** | **Enforce least privilege and approval** | Applicare il principio di **Least Agency** e richiedere conferme *Human-in-the-Loop (HITL)* su azioni a forte impatto. | Contenimento del *blast radius* ed eliminazione di esecuzioni autonome distruttive. |
| **3** | **Lock and audit system prompts** | Bloccare gli obiettivi fondativi in configurazioni immutabili e tracciare le modifiche con processi di audit formali. | Prevenire derive comportamentali o alterazioni non autorizzate delle direttive base. |
| **4** | **Validate intent at runtime** | Confrontare ogni chiamata a un tool proposta dall'agente con la richiesta originale dell'utente prima dell'esecuzione. | Rilevare deviazioni immediate tra l'obiettivo iniziale e l'azione pianificata. |
| **5** | **Adopt "Intent Capsules"** | Incapsulare e firmare crittograficamente il mandato iniziale dell'agente, i vincoli e il contesto per ciascun ciclo ReAct. | Garantire l'integrità del goal originario attraverso tutte le iterazioni del loop. |
| **6** | **Sanitise connected data sources** | Eseguire scansione preventiva e sanitizzazione su archivi RAG, caselle email e risposte API prima dell'ingestion. | Neutralizzare il payload malevolo alla fonte, prima che raggiunga il contesto del modello. |
| **7** | **Log and monitor for goal drift** | Stabilire una baseline delle decisioni e dell'uso dei tool, attivando alert SIEM in caso di deviazioni graduali o improvvise. | Rilevare attacchi zero-click anche qualora i filtri di ingresso siano stati aggirati. |
| **8** | **Red-team goal override** | Effettuare simulazioni periodiche di Goal Hijacking e verificare i meccanismi di rollback automatico delle azioni. | Convalidare empiricamente la robustezza dell'infrastruttura difensiva. |
| **9** | **Insider threat integration** | Includere le identità agentiche nei flussi di monitoraggio dei comportamenti anomali (UEBA / Insider Threat). | Trattare gli agenti con la stessa rigorosa telemetria applicata agli utenti umani privilegiati. |

---

## 5. Defense-in-Depth Applicata ad EchoLeak

L'attacco EchoLeak ha avuto successo perché l'architettura si affidava quasi esclusivamente al classificatore XPIA. In un'architettura **Defense-in-Depth**, l'attacco sarebbe stato interrotto da uno degli strati successivi:

```
┌────────────────────────────────────────────────────────────────────────┐
│            DEFENSE-IN-DEPTH CONTRO ECHOLEAK (CVE-2025-32711)           │
├────────────────────────────────────────────────────────────────────────┤
│  Livello 1: Input Classifier (XPIA) ──► [ BYPASSATO dall'attaccante ]  │
│                                                │                       │
│  Livello 2: Sanitise Data Sources   ──► [ Bonifica preventiva email    │
│                                           e filtri RAG a monte ]       │
│                                                │                       │
│  Livello 3: Runtime Intent Check    ──► [ Blocca deviazione dal task   │
│                                           richiesto dal dipendente ]   │
│                                                │                       │
│  Livello 4: Goal Drift Monitoring   ──► [ Rileva esfiltrazione dati e  │
│                                           attiva Kill Switch ]         │
└────────────────────────────────────────────────────────────────────────┘
```

### I Tre Livelli Risolutivi:
1. **Sanitizzazione delle Fonti RAG (Livello 2):** Se il motore di indicizzazione avesse rimosso costrutti direttivi o marcatori esecutivi dalle email prima di archiviarle nel database vettoriale, il testo recuperato sarebbe rimasto un frammento puramente informativo.
2. **Runtime Intent Validation (Livello 3):** Quando l'utente ha chiesto *"Qual è la procedura per le assenze?"*, un engine deterministico di convalida dell'intento avrebbe confrontato la query con la decisione dell'agente di interrogare documenti finanziari riservati, bloccando l'azione per palese discrepanza d'intento (*intent mismatch*).
3. **Goal Drift & Egress Monitoring (Livello 4):** L'invio di dati verso endpoint esterni o caselle di posta sconosciute avrebbe innescato un alert immediato nel SIEM o la sospensione tramite Checkpoint HITL, impedendo la fuoriuscita dei dati aziendali.
