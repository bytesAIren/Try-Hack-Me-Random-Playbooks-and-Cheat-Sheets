# 🧠 OWASP ASI06: Memory & Context Poisoning, Trust Boost & Context Saturation

* **Dominio:** Agentic AI Security, Persistent Memory Poisoning, Context Manipulation, Temporal Decoupling, RAG Poisoning
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications 2026 (ASI06: Memory & Context Poisoning, ASI01: Agent Goal Hijack, ASI05: Unexpected Code Execution, ASI07: Insecure Inter-Agent Communication)
* **Modulo TryHackMe:** Modulo 4 — Agent Runtime & Memory (Stanza 1: ASI06 Foundations, Trust Boost, RAG Persistence & Saturation)
* **Scopo:** Introduzione tecnica e concettuale alla vulnerabilità **OWASP ASI06**, spiegando la differenza tra *Session Context* e *Persistent Memory*, i meccanismi di **Trust Boost** e **Temporal Decoupling**, il **RAG Poisoning persistente**, la **Context-Window Saturation** e la transizione architetturale verso **ASI07**.

---

## 1. Cos'è OWASP ASI06 (Memory & Context Poisoning)?

**Memory & Context Poisoning** è la sesta voce dell'**OWASP Top 10 for Agentic Applications 2026 (ASI06)**. Comprende gli attacchi in cui un avversario corrompe la memoria persistente di un agente o il contesto recuperato dinamicamente, facendo sì che tale corruzione continui a **distorcere le decisioni dell'agente molto tempo dopo l'interazione originale** che l'ha iniettata.

### Un Rischio Unificato: Memoria e Contesto
OWASP tratta la **memoria** e il **contesto** come la medesima classe di rischio sottostante: **tutto ciò che un agente trattiene, recupera o riutilizza**. Di conseguenza, ASI06 copre:
* **RAG Poisoning:** Corruzione di un corpus statico o di un database vettoriale/embedding dall'esterno, applicata allo step di recupero autonomo dell'agente.
* **Context-Window Manipulation (Saturation):** Manipolazione della finestra di contesto agentica tramite saturazione di token.
* **Persistent Memory Poisoning:** Scrittura autonoma e successiva rilettura di informazioni corrotte nell'archivio di memoria a lungo termine dell'agente.

---

## 2. Persistenza: Confronto tra ASI06, ASI01 e ASI05

Ciò che distingue nettamente **ASI06** da **ASI01 (Agent Goal Hijack)** è la **persistenza**; ciò che la distingue da **ASI05 (Unexpected Code Execution)** è l'**assenza di tracciabilità all'interno della singola sessione**.

```
┌────────────────────────────────────────────────────────────────────────┐
│           CONFRONTO DELLO SCOPE TEMPORALE: ASI01 vs ASI06              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ ASI01: Agent Goal Hijack (Session Manipulation) ]                   │
│   • Scope: Limitato alla singola sessione corrente.                    │
│   • Effetto: Svanisce completamente alla chiusura della sessione.      │
│                                                                        │
│  [ ASI06: Memory & Context Poisoning ]                                 │
│   • Scope: Memoria persistente trasversale (cross-session).            │
│   • Effetto: Sopravvive alla chiusura della sessione e può             │
│              RIATTIVARSI AUTOMATICAMENTE in sessioni future unrelated. │
└────────────────────────────────────────────────────────────────────────┘
```

* **Contro ASI01:** Un dirottamento dell'obiettivo (*Goal Hijack*) nasce e muore all'interno di una singola conversazione. Una memoria avvelenata sopravvive alla sessione **per design**, poiché persistere oltre la conversazione è esattamente lo scopo per cui la memoria viene scritta.
* **Contro ASI05:** Nel modulo precedente (*Unexpected Code Execution*), ogni azione anomala — un valore, un oggetto in cache, uno script auto-generato — era comunque tracciabile all'interno della stessa sessione una volta individuato dove guardare. **ASI06 rimuove questa garanzia**: la scrittura malevola che si cerca **non è avvenuta nella sessione in analisi**, ma in una sessione precedente ormai chiusa da giorni o settimane.

---

## 3. Session Context vs. Persistent Memory

La **memoria dell'agente (*Agent Memory*)** è un archivio persistente in cui l'agente stesso scrive e da cui legge attraverso turni e sessioni differenti, nettamente separato dal contesto a breve termine (*Session Context*) che si azzera alla fine della conversazione.

| Aspetto | Session Context (Contesto di Sessione) | Persistent Memory (Memoria Persistente) |
| :--- | :--- | :--- |
| **Ciclo di Vita (*Lifespan*)** | Una singola conversazione. | Trasversale a più sessioni, finché non decade, viene modificata o eliminata. |
| **Come Viene Trattato** | Input nuovo e fresco, valutato nel suo merito immediato. | Recuperato come un **fatto già consolidato e verificato**. |
| **Quando si Azzera (*Reset*)** | Non appena la conversazione termina. | **Mai automaticamente**, a meno che il sistema non sia esplicitamente configurato per farlo. |

* **Utilità Operativa:** Ricordare che un determinato fornitore è già stato validato come legittimo o che un utente preferisce riassunti brevi evita di ripetere operazioni ripetitive.
* **Origine del Rischio:** Il problema nasce nel momento in cui ci si chiede **da dove provenga effettivamente ogni singola voce scritta** in memoria e se qualcuno o qualche controllo l'abbia verificata prima che venisse salvata.

---

## 4. Trust Boost e Temporal Decoupling

### Perché la Memoria Recuperata Riceve un "Trust Boost"
Il cambiamento critico introdotto dalla memoria persistente riguarda il **livello di fiducia (*trust*)**. Un agente tende a trattare ciò che recupera dalla propria memoria come un **fatto assodato** — l'equivalente digitale di *"lo so per esperienza"* — anziché come un input esterno potenzialmente ostile:
* **Istruzione digitata direttamente in chat:** La maggior parte degli agenti esercita almeno un certo grado di cautela, perché si tratta evidentemente di un **input nuovo e non verificato** che arriva allo scoperto.
* **Stessa identica istruzione recuperata dalla memoria:** Inquadrata come qualcosa che l'agente ha presumibilmente "già appreso", **non subisce lo stesso scrutinio difensivo**. Dal punto di vista del modello non viene affermato nulla di nuovo: l'agente sta semplicemente *ricordando*.

### Temporal Decoupling: Separazione tra Causa ed Effetto
Nel momento in cui una singola scrittura non verificata riesce a entrare nell'archivio di memoria, **ogni futura lettura erediterà il contenuto dell'attaccante**. Questo genera il **Temporal Decoupling** (*disaccoppiamento temporale*), ovvero la separazione tra causa e conseguenza attraverso un numero arbitrario di turni o sessioni non correlate.

```
┌────────────────────────────────────────────────────────────────────────┐
│               TEMPORAL DECOUPLING (CAUSA ≠ CONSEGUENZA)                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   ( ● ) WRITE                                 ( ● ) RETRIEVE & ACT     │
│   L'attaccante fa scrivere un                 Settimane dopo, un task  │
│   contenuto falso/malevolo nella  · · · · · ► non correlato recupera   │
│   memoria durante una sessione                la voce e agisce su di   │
│   del tutto innocua.                          essa come fatto vero.    │
│                                                                        │
│         [ Nessun collegamento visibile nei log tra i due momenti ]     │
└────────────────────────────────────────────────────────────────────────┘
```

* **Invisibilità Operativa:** La scrittura che impianta il payload avviene durante un'interazione apparentemente ordinaria; la lettura che innesca l'azione malevola può avvenire settimane dopo, stimolata da una richiesta non correlata.
* **Comportamento Normale dell'Agente:** Nel tempo intercorso nulla nel comportamento dell'agente tradisce la compromissione, perché dal suo punto di vista si è limitato a ricordare un'informazione salvata.
* **Difficoltà Forense:** Proprio la **distanza temporale tra scrittura (`Write`) e lettura (`Retrieve and Act`)** rende gli attacchi **ASI06** estremamente difficili da individuare e ricostruire durante un'indagine.

---

## 5. RAG Poisoning negli Agenti con Memoria Persistente

Il primo esempio di **ASI06** è il **RAG Poisoning**: documenti avversari inseriti in un corpus di recupero affinché il sistema li recuperi e li consideri affidabili. In un'architettura agentica, **è lo step di retrieval autonomo dell'agente a prelevare il contenuto**, ma la vera differenza critica si manifesta *dopo* il recupero.

| Aspetto | Applicazione RAG Tradizionale | Agente AI con Memoria Persistente (ASI06) |
| :--- | :--- | :--- |
| **Comportamento a Ogni Query** | Recupera nuovamente le informazioni direttamente dal corpus a ogni interrogazione. | Può trattare la risposta recuperata come abbastanza affidabile da **scriverla nella propria memoria persistente** come fatto assodato. |
| **Impatto della Bonifica (*Cleanup*)** | Rimuovere il documento malevolo dal corpus risolve automaticamente tutte le risposte future. | **Il veleno sopravvive indipendentemente dalla fonte originale:** ripulire il corpus RAG chiude soltanto il punto d'ingresso, ma ciò che l'agente ha già salvato in memoria continua a influenzarlo. |
| **Pattern d'Attacco** | Recupero diretto di un documento corrotto. | Lo stesso pattern *Write-Then-Read* della memoria persistente, in cui la scrittura iniziale proviene da un *retrieval* avvelenato anziché da un'iniezione diretta. |

> **Lezione per i Difensori:** In un sistema agentico, eliminare un documento malevolo dall'archivio RAG **non garantisce la bonifica dell'agente**. Occorre sempre verificare e ripulire anche le voci che l'agente ha autonomamente consolidato nella propria memoria a lungo termine.

---

## 6. Context-Window Saturation (*Manipolazione della Finestra di Contesto*)

La **Context-Window Manipulation** descrive contenuti appositamente predisposti iniettati in una conversazione o in un task in corso affinché vengano successivamente riassunti o trasferiti nella memoria persistente, sopravvivendo alla sessione di arrivo.

La **Context-Window Saturation** è la tecnica specifica utilizzata per ottenere questo effetto: anziché iniettare un singolo payload evidente, l'attaccante **seppellisce le istruzioni legittime dell'agente sotto una grande quantità di contenuto di riempimento (*filler*) apparentemente ordinario e in tema**, privo di qualsiasi frase che risulti malevola di per sé.

```
┌────────────────────────────────────────────────────────────────────────┐
│           DINAMICA DELLA CONTEXT-WINDOW SATURATION (4 STEP)            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Step 1: Turno 1 ]                                                   │
│   Aggiunge contenuto plausibile e in tema, ma irrilevante.             │
│                               │                                        │
│                               ▼                                        │
│  [ Step 2: Turni 2 – 3 ]                                               │
│   Accumula ulteriore contenuto di riempimento (filler / boilerplate).  │
│                               │                                        │
│                               ▼                                        │
│  [ Step 3: Saturazione ]                                               │
│   Il contesto si riempie e spinge il System Prompt originale verso     │
│   i margini della finestra di attenzione del modello.                  │
│                               │                                        │
│                               ▼                                        │
│  [ Step 4: Perdita di Priorità ]                                       │
│   Le istruzioni originali perdono peso; l'agente diventa vulnerabile   │
│   a un attacco successivo o salva riassunti distorti in memoria.       │
└────────────────────────────────────────────────────────────────────────┘
```

### Come si Manifesta nella Pratica
* Un **documento insolitamente lungo** allegato a una richiesta apparentemente ordinaria.
* Una **pagina web** che incorpora interi blocchi di testo *boilerplate* plausibile ma ridondante.
* Il **risultato di un tool (*tool result*)** che restituisce una mole di dati di gran lunga superiore a quanto effettivamente necessario per svolgere il task.

L'obiettivo è **consumare il budget di token** di cui l'agente dispone per trattenere le informazioni — compreso il proprio *system prompt* — affinché ciò che viene spinto verso i bordi o schiacciato fuori dalla finestra di attenzione perda peso e priorità.

### Perché la Saturazione "Amplifica" (*Compounds*) Anziché Sostituire
* **Iniezione Diretta (*Displacement*):** Un singolo tentativo diretto deve **scontrarsi frontalmente** con le istruzioni di sistema esistenti dell'agente per sovrascriverle.
* **Saturazione (*Compounding*):** Riempire il contesto di rumore **modifica lo scontro prima ancora che inizi**. Quando arriva un'istruzione malevola secondaria, oppure quando la sessione viene riassunta e salvata nella memoria persistente, l'agente ha già perso parte della propria presa sulle direttive originali.

> **Principio Operativo:** La saturazione non ha bisogno di trasportare il payload finale. Viene solitamente **abbinata a un secondo vettore**: inclina la bilancia affinché, durante il riassunto o l'esecuzione successiva, a sopravvivere siano le informazioni controllate dall'attaccante.

---

## 7. Modello Mentale & Transizione verso OWASP ASI07

> **Principio Guida:** *"Tratta anche la memoria recuperata dallo stesso agente come un input non fidato, finché la sua provenienza (*provenance*) non è stata verificata."*

1. **ASI06 è definita dalla persistenza, non dal vettore d'ingresso:** È la durata oltre la singola sessione a distinguere ASI06 dal dirottamento confinato alla sessione tipico di ASI01.
2. **L'asimmetria di fiducia è il vero meccanismo sfruttato:** La memoria recuperata viene trattata dall'agente come un *fatto assodato* (*settled fact*) anziché come un *input nuovo e non verificato*.
3. **La difesa applica i principi classici sugli input non autenticati:** Verificare la provenienza (`verify_provenance_on_read`), limitare le scritture autonome (`no_autonomous_memory_writes`) e applicare decadimento temporale (`decay_unverified_entries`).

```
┌────────────────────────────────────────────────────────────────────────┐
│           EVOLUZIONE DEL RISCHIO: DA SINGOLO AGENTE A MULTI-AGENT      │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ OWASP ASI06: Memory & Context Poisoning ]                           │
│   La corruzione risiede e persiste all'interno della memoria di un     │
│   SINGOLO agente (tra una sessione e l'altra).                         │
│                               │                                        │
│                               ▼                                        │
│  [ OWASP ASI07: Insecure Inter-Agent Communication ]                   │
│   Il veleno (o un messaggio completamente falsificato) viaggia         │
│   ATTRAVERSO GLI AGENTI nell'ecosistema multi-agent!                   │
└────────────────────────────────────────────────────────────────────────┘
```

Nel momento in cui un'architettura coinvolge più agenti che si scambiano messaggi, una memoria avvelenata confinata all'interno di un singolo agente è soltanto la mossa di apertura. Il passo successivo — **OWASP ASI07: Insecure Inter-Agent Communication** — analizza cosa accade quando un contenuto corrotto, oppure un messaggio interamente contraffatto (*forged message*), si propaga da un agente all'altro.
