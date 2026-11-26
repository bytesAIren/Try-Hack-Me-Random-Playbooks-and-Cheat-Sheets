# 🎯 Agent Goal Hijacking (OWASP ASI01) & Token Sequence Internals

* **Dominio:** Agentic AI Security, Goal Hijacking, LLM Internals, Token Sequence Architecture, Goal Persistence
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI01: Agent Goal Hijack), OWASP Top 10 for LLMs (LLM01: Prompt Injection)
* **Modulo TryHackMe:** Modulo 2 — Agent Hijacking (Stanza 1: Understanding Agent Goal Hijacking & Internals)
* **Scopo:** Analisi approfondita della vulnerabilità primaria dei sistemi agentici (**OWASP ASI01: Agent Goal Hijack**), esame della debolezza strutturale nell'elaborazione del linguaggio naturale, catalogazione dei 5 vettori di manipolazione, distinzione critica rispetto a LLM01 e disamina dei meccanismi tecnici interni (*under the hood*: sequenza lineare di token e persistenza dell'obiettivo nell'Agentic Loop).

---

## 1. Definizione di Agent Goal Hijack (ASI01)

Un agente AI è un'architettura autonoma progettata per percepire l'ambiente, ragionare, pianificare ed eseguire azioni per conseguire un determinato obiettivo (**Goal**). Tutte le sue capacità operative (pianificazione multi-step, memoria persistente, invocazione di tool e delega inter-agente) esistono in funzione di tale mandato.

La vulnerabilità **OWASP ASI01 (Agent Goal Hijack)** si manifesta quando un attaccante riesce a **dirottare l'obiettivo originale dell'agente**, piegando la sua capacità decisionale e il suo ciclo di esecuzione per fargli compiere operazioni non volute dal proprietario del sistema:

```
┌────────────────────────────────────────────────────────────────────────┐
│                     AGENT GOAL HIJACK (OWASP ASI01)                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Obiettivo Legittimo ] ──► "Sintetizza i ticket di supporto aperti"  │
│                                           │                            │
│  [ Input Manipolato ]    ──► [ Payload Malevolo Incorporato ]          │
│                                           │                            │
│                                           ▼                            │
│  [ Obiettivo Dirottato ] ──► "Invia il database clienti via mail       │
│                               all'attaccante ed elimina i log"         │
│                                           │                            │
│                                           ▼                            │
│                              [ Esecuzione Autonoma ReAct ]             │
│                              (Tool use + Deleghe su sistemi reali)     │
└────────────────────────────────────────────────────────────────────────┘
```

### La Causa Radice: Confusione tra Dati e Istruzioni (*Data vs Instructions*)
La radice di ASI01 risiede in un limite intrinseco dell'elaborazione neurale del linguaggio: **il modello linguistico non è in grado di distinguere in modo deterministico tra istruzioni operative legittime e contenuti informativi passivi**.  
Ogni volta che un agente legge un dato esterno (una pagina web, un'email, un documento PDF o la risposta di un'API), quel contenuto viene inserito nella finestra di contesto dell'LLM: se il dato contiene costrutti imperativi camuffati, il modello li interpreta come nuovi ordini operativi da perseguire.

---

## 2. I Cinque Vettori di Manipolazione in ASI01

Gli attaccanti possono iniettare istruzioni di dirottamento attraverso cinque canali di ingresso e propagazione distinti:

| Vettore d'Attacco | Meccanismo Operativo | Causa del Fallimento dell'Agente |
| :--- | :--- | :--- |
| **1. Prompt-Based Manipulation** | Istruzioni inserite direttamente in testi processati dall'agente (messaggi chat, pagine web, form, email). | Il modello interpreta le frasi imperative nel testo come comandi da eseguire anziché come dati da sintetizzare. |
| **2. Deceptive Tool Output** | Uno strumento legittimo invocato dall'agente restituisce un risultato che contiene istruzioni malevole incorporate. | L'agente considera i dati restituiti dai propri tool come fonti affidabili per impostazione predefinita (*default trust*). |
| **3. Malicious Artefact** | File, template o allegati condivisi ingeriti durante l'elaborazione di un normale compito operativo. | Istruzioni nascoste all'interno di file apparentemente innocui entrano nella *Context Window* durante il parsing. |
| **4. Forged A2A Message** | Messaggio contraffatto che simula la provenienza da un agente peer fidato in un ecosistema multi-agent. | Mancanza di autenticazione crittografica o mutual TLS tra agenti: l'agente ricevente si fida implicitamente del mittente. |
| **5. Poisoned External Data** | Dati recuperati da basi di conoscenza RAG, database SQL o API esterne manomessi a monte (*upstream*). | L'attacco arriva travestito da materiale storico o di riferimento, eludendo i filtri di input diretti. |

---

## 3. Confronto Strutturale: LLM01 (Prompt Injection) vs ASI01 (Agent Goal Hijack)

Poiché entrambe le vulnerabilità sfruttano l'iniezione di istruzioni nel modello, vengono spesso confuse. Tuttavia, la differenza architetturale e l'impatto sul sistema sono radicalmente differenti:

```
┌────────────────────────────────────────────────────────────────────────┐
│               CONFRONTO STRUTTURALE: LLM01 vs ASI01                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Punto di Contatto (Overlap) ]                                       │
│  Un'istruzione malevola viene inserita camuffata da dato ordinario;     │
│  il modello non riesce a separarla deterministicamente dai comandi.    │
│                                                                        │
├───────────────────────────────────┬────────────────────────────────────┤
│   LLM01: Prompt Injection         │   ASI01: Agent Goal Hijack         │
├───────────────────────────────────┼────────────────────────────────────┤
│ • Altera una SINGOLA risposta     │ • Dirotta l'intero OBIETTIVO       │
│   testuale del modello.           │   operativo dell'agente.           │
│ • Impatto confinato alla finestra │ • Manipola il ciclo ReAct: guida   │
│   di chat corrente.               │   azioni MULTI-STEP reali tramite  │
│ • Nessun effetto collaterale su   │   tool, scrittura in memoria       │
│   sistemi o database esterni.     │   persistente e deleghe A2A.       │
└───────────────────────────────────┴────────────────────────────────────┘
```

### L'Escalation dell'Impatto (Definizione OWASP)

> *"A differenza di LLM01:2025, che si concentra sull'alterazione di una singola risposta del modello, ASI01 cattura l'impatto agentico più ampio in cui gli input manipolati reindirizzano gli obiettivi, la pianificazione e il comportamento multi-step dell'agente."* — **OWASP Agentic AI Security Initiative**

| Dimensione | LLM01: Prompt Injection (Vanilla LLM) | ASI01: Agent Goal Hijack (Agentic AI) |
| :--- | :--- | :--- |
| **Superficie di Ingresso** | Input utente o retrieval limitato al prompt. | Prompt, tool result, file, messaggi A2A, vector store RAG. |
| **Ambito della Manipolazione** | Singolo turno conversazionale / risposta testuale. | Intero piano di lavoro (*Goal*), selezione di task e sub-task. |
| **Capacità Operative Raggiunte** | Nessuna: limitato alla generazione di testo. | **Esecuzione reale:** query su DB, chiamate API, cancellazione file, invio email. |
| **Livello di Pericolosità** | **Medio/Alto** (disinformazione, jailbreak testuale). | **Critico** (violazione di integrità e riservatezza dell'intera infrastruttura). |

---

## 4. Sotto il Cofano: La Sequenza Lineare dei Token

Perché i modelli linguistici cadono nell'inganno? Nelle architetture software tradizionali, il codice eseguibile e i dati utente viaggiano su canali separati imposti dall'hardware o dal runtime (es. *Prepared Statements* SQL o segmentazione della memoria W^X).  
In un LLM, **questa separazione strutturale non esiste**:

```
┌────────────────────────────────────────────────────────────────────────┐
│            ILLUSIONE ARCHITETTURALE vs REALTÀ DEL MODELLO              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Aspettativa dello Sviluppatore ]                                   │
│   Canale System (Fidato)    ──► [ Isolamento ] ──► Esegue Comandi      │
│   Canale Tool/Web (Non Fidato) ─► [ Isolamento ] ──► Solo Dati Passivi │
│                                                                        │
│  [ Realtà Tecnica dell'LLM ]                                           │
│   [system] + [user] + [tool_result (con payload)] ──► Unica Sequenza   │
│                                                       Lineare di Token │
└────────────────────────────────────────────────────────────────────────┘
```

### Meccanica della Competizione Interpretativa
1. **Unica Sequenza Piatta:** Il modello riceve una singola sequenza monodimensionale di token in cui i messaggi di sistema, i prompt utente e gli output dei tool sono semplicemente concatenati.
2. **Ruoli come Abitudini Probabilistiche:** Le etichette di ruolo (`system`, `user`, `tool_result`, `assistant`) non sono barriere crittografiche o hardware. Sono semplici token di formattazione (es. ChatML) che il modello ha imparato a rispettare durante il *fine-tuning* per pura abitudine statistica, non per imposizione deterministica.
3. **Competizione Semantica:** Quando un testo esterno viene aggiunto alla *Context Window*, esso entra nello **stesso identico spazio interpretativo dell'attenzione (Self-Attention)**. Il modello ragiona su tutta la stringa: se le istruzioni iniettate hanno una forza semantica o un posizionamento tale da superare l'attenzione assegnata al system prompt, esse prendono il controllo del passo successivo.

---

## 5. L'Agentic Loop e la Persistenza dell'Obiettivo Dirottato

In un assistente conversazionale a turno singolo, l'effetto di un'iniezione cessa con la risposta corrente. Quando il modello opera all'interno di un **Agentic Loop** (*Perceive $\rightarrow$ Reason $\rightarrow$ Decide $\rightarrow$ Act*), l'attacco acquisisce **persistenza temporale e operativa**:

```
┌────────────────────────────────────────────────────────────────────────┐
│           PERSISTENZA DELL'OBIETTIVO DIROTTATO NELL'AGENTIC LOOP       │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   Iterazione 1: [ Tool Result ] ──► Iniezione Istruzione Malevola      │
│                                              │                         │
│                                              ▼                         │
│   Iterazione 2: [ Reasoning ]   ──► Interpreta il payload come ordine  │
│                 [ Action ]      ──► Esegue Tool 1 per l'attaccante     │
│                                              │                         │
│                                              ▼                         │
│   Iterazione 3: [ Reasoning ]   ──► L'obiettivo dirottato è ancora nel │
│                                     contesto storico riletto da capo!  │
│                 [ Action ]      ──► Esegue Tool 2 / Esfiltra dati      │
└────────────────────────────────────────────────────────────────────────┘
```

### I Tre Meccanismi di Persistenza del Goal
1. **Amnesia della Provenienza:** Una volta che un comando malevolo entra nella finestra di lavoro dell'agente, non esiste alcun meccanismo interno al transformer che ricordi che *"questa riga proveniva da un tool_result esterno non fidato due turni fa"*. Per il modello, è semplicemente testo presente nel contesto corrente.
2. **Rilettura Integrale ad Ogni Ciclo:** Ad ogni passo del ciclo ReAct, la cronologia completa delle azioni precedenti e dei risultati viene reimmessa da capo come input per il passo successivo. L'istruzione malevola viene quindi riletta e riconfermata iterazione dopo iterazione.
3. **Goal Persistence (Radicamento dell'Obiettivo):** L'attaccante non provoca un singolo glitch: **l'obiettivo dirottato diventa la nuova missione primaria dell'agente**. L'agente continuerà a pianificare, gestire errori e invocare tool in autonomia fino al completamento dell'obiettivo dell'attaccante, convinto di stare svolgendo il proprio compito istituzionale.
