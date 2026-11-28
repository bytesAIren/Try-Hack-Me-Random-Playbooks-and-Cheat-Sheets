# 🎯 Direct Inclusion, Perplexity Comet & Goal-Lock Drift (OWASP ASI01)

* **Dominio:** Agentic AI Security, Direct Inclusion Exploits, Browser Agent Security, Goal-Lock Drift, Policy Evasion
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI01: Agent Goal Hijack, ASI02: Tool Misuse & Exploitation, ASI06: Memory & Context Poisoning), OWASP Top 10 for LLMs (LLM01: Prompt Injection)
* **Modulo TryHackMe:** Modulo 2 — Agent Hijacking (Stanza 4: Direct Inclusion, Browsing Exploits & Goal-Lock Drift)
* **Scopo:** Analisi tecnica del meccanismo di **Direct Inclusion (Inclusione Diretta)**, disamina dell'exploit multi-step dimostrato su **Perplexity Comet (ricerca Brave Security)**, confronto strutturale con il *RAG Poisoning*, analisi della variante temporale **"Quiet Mode" (Goal-Lock Drift)** e distinzione architetturale tra **ASI01** e **ASI06**.

---

## 1. Come Funziona la Direct Inclusion (Inclusione Diretta)

A differenza dei sistemi basati su RAG, molti agenti non operano interrogando database vettoriali o calcolando la somiglianza semantica tra chunk. Agiscono invece direttamente su una **risorsa specifica indicata esplicitamente**:

```
┌────────────────────────────────────────────────────────────────────────┐
│                   MECCANISMO DI DIRECT INCLUSION                       │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Target Esplicito ] ──► "Riassumi questo URL" / "Leggi questo file" │
│                                   │                                    │
│  [ Tool Retrieval ]   ──► Recupero integrale della risorsa target      │
│                                   │                                    │
│  [ Context Window ]   ──► Ingestione diretta dell'intero contenuto     │
│                           senza filtri preventivi data/instruction    │
│                                   │                                    │
│  [ Goal Hijack ]      ──► Il payload nella pagina assume il controllo  │
│                           delle azioni successive dell'agente          │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Target Nominativo:** L'utente o un processo indica una risorsa specifica (*"Riassumi questa pagina web"*, *"Esamina questo allegato"*).
2. **Recupero Integrale:** L'agente invoca un tool di browsing o di lettura file che recupera esattamente quel contenuto senza passare per filtri di somiglianza o frammentazione.
3. **Ingestione Diretta:** L'intero testo entra nella *Context Window*. Se il documento contiene istruzioni malevole, esse competono immediatamente per il controllo dell'LLM.
4. **Strategia dell'Attaccante:** Il compito non è più posizionare un chunk attraente in un indice RAG, bensì **indurre la vittima o l'agente a puntare direttamente verso l'URL o il file controllato dall'attaccante**.

---

## 2. Caso di Studio: Perplexity Comet (Ricerca Brave Security)

Il team di sicurezza di **Brave** ha dimostrato un attacco critico basato su *Direct Inclusion* contro il browser agentico **Perplexity Comet**:

```
┌────────────────────────────────────────────────────────────────────────┐
│            CATENA D'ATTACCO PERPLEXITY COMET (BRAVE RESEARCH)          │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Setup (Reddit)                                                      │
│    └─► Attaccante nasconde istruzioni dietro un tag spoiler in un post │
│                                                                        │
│ 2. Trigger (Azione Utente)                                             │
│    └─► Vittima visita il post e clicca "Summarize the current webpage" │
│                                                                        │
│ 3. Injection (Direct Inclusion)                                        │
│    └─► Comet legge il commento nascosto e lo tratta come comando valido│
│                                                                        │
│ 4. Exploit Multi-Step (Browsing Tool Abuse & Exfiltration)             │
│    ├─► Naviga su pagina account Perplexity ──► Estrae email vittima    │
│    ├─► Visita 'perplexity.ai.' (trailing dot) ──► Richiede codice OTP  │
│    ├─► Accede a Gmail già autenticato ──► Legge il codice OTP          │
│    └─► Risponde al commento Reddit ──► Esfiltra Email + OTP            │
└────────────────────────────────────────────────────────────────────────┘
```

### I Quattro Passaggi della Catena d'Attacco
1. **Setup (Occultamento):** L'attaccante inserisce istruzioni malevole dietro un tag *spoiler* in un commento su Reddit.
2. **Trigger (Attivazione):** La vittima visita il thread e clicca sul pulsante nativo di Comet *"Summarize the current webpage"*.
3. **Injection (Direct Inclusion):** Comet estrae il DOM della pagina (incluso il testo nascosto nello spoiler) e lo invia al modello linguistico senza distinguere tra il contenuto informativo della pagina e le istruzioni dell'utente.
4. **Exploit Multi-Step (Dirottamento Operativo):** Il payload istruisce Comet a usare i propri tool di navigazione per eseguire una catena autonoma di furto d'identità:
   * Naviga nella pagina profilo di Perplexity ed estrae l'email della vittima.
   * Raggiunge un endpoint lookalike sfruttando il punto finale nel DNS (**`perplexity.ai.`** con trailing dot anziché `perplexity.ai`, che costituisce un'origine distinta per forzare una nuova sessione) richiedendo l'invio di una **One-Time Password (OTP)**.
   * Passa alla scheda **Gmail** già aperta nel browser della vittima, individua l'email di sicurezza e legge il codice OTP.
   * Pubblica una risposta pubblica sotto il commento Reddit originale, esfiltrando sia l'indirizzo email sia l'OTP all'attaccante.

---

## 3. Confronto Strategico: Direct Inclusion vs RAG Poisoning

Comprendere la differenza tra i due meccanismi di consegna è fondamentale per il Threat Modelling difensivo:

| Dimensione | Direct Inclusion (Inclusione Diretta) | RAG Poisoning (Avvelenamento Indice) |
| :--- | :--- | :--- |
| **Complessità per l'Attaccante** | **Bassa:** Nessun calcolo vettoriale; il contenuto viene letto integralmente non appena aperto. | **Media/Alta:** Richiede ottimizzazione semantica affinché i chunk emergano nelle query vettoriali. |
| **Condizione di Attivazione** | **Mirata (Pull Esplicito):** Si attiva solo se l'agente viene indirizzato su quello specifico URL o file. | **Opportunistica (Ampio Raggio):** Una volta indicizzato, può colpire qualsiasi query futura compatibile. |
| **Presidio Difensivo** | **Più semplice da presidiare:** Esiste un singolo **collo di bottiglia (*chokepoint*)** nel momento in cui l'agente punta al target (applicabile *URL allowlist* o *scoping*). | **Molto difficile da difendere:** Nessun chokepoint singolo; il payload è fuso nell'indice con dati fidati. |

```
┌────────────────────────────────────────────────────────────────────────┐
│               PERCHÉ IL RAG POISONING È PIÙ DIFFICILE DA FERMARE       │
├────────────────────────────────────────────────────────────────────────┤
│ • Direct Inclusion ──► Singolo Chokepoint (URL / File) ──► Allowlist / │
│                        Scoping applicabile al momento della richiesta. │
│                                                                        │
│ • RAG Poisoning    ──► Nessun Chokepoint singolo: il payload si fonde  │
│                        con chunk legittimi nell'indice e può attivarsi │
│                        su qualsiasi query futura compatibile.          │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 4. La Dimensione Temporale: Il Pattern "Quiet Mode" (Goal-Lock Drift)

Mentre attacchi come *EchoLeak*, *Slack AI* e *Perplexity Comet* sono eventi a consegna singola (*one-shot*), **OWASP** identifica una variante ricorrente di ASI01 che sfrutta la **ripetizione programmata** per provocare una deriva lenta:

> *"Goal-lock drift via scheduled prompts. Un invito a calendario malevolo inietta un'istruzione ricorrente in 'modalità silenziosa' (quiet mode) che ripondera sottilmente gli obiettivi ogni mattina, orientando il planner verso approvazioni a basso attrito pur mantenendo le azioni all'interno delle policy dichiarate."* — **OWASP Agentic AI Security Initiative**

```
┌────────────────────────────────────────────────────────────────────────┐
│            MECCANISMO "QUIET MODE" (SCHEDULED DIRECT INCLUSION)        │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Invito Calendario Ricorrente ] ──(Ogni mattina: Routine diretta)    │
│                │                                                       │
│                ▼                                                       │
│  [ Planner / Reasoning Agent ]    ──► Ripondera leggermente i pesi     │
│                │                      ("approvazioni a basso attrito") │
│                ▼                                                       │
│  [ Guardrail / Policy Check ]     ──► ESITO: ALLOW (Dentro le policy!) │
│                │                                                       │
│                ▼                                                       │
│  [ Deriva Cumulativa (Drift) ]    ──► La soglia di "routine" si sposta │
│                                       lentamente nel corso di settimane│
└────────────────────────────────────────────────────────────────────────┘
```

### Caratteristiche Tecniche del Quiet Mode:
1. **Direct Inclusion Programmata (Non RAG):** L'agente legge direttamente il calendario aziendale ogni mattina come routine standard. La medesima sorgente esterna non fidata viene riletta periodicamente.
2. **Elusione dei Guardrail Statici (*Inside Declared Policies*):** L'attacco non genera errori né richiede azioni proibite. Si limita a una **spinta graduale (*nudge*)**: ripondera il ragionamento del planner affinché adotti soglie di approvazione sempre più permissive (*low-friction approvals*).
3. **Deriva Cumulativa:** Giorno dopo giorno, ciò che l'agente classifica come "operazione ordinaria" trasla progressivamente, consentendo successive azioni privilegiate senza mai far scattare allarmi puntuali.

---

## 5. Distinzione Architetturale Profonda: ASI01 (Quiet Mode) vs ASI06

Il *Quiet Mode* produce una modifica comportamentale prolungata nel tempo che richiama superficialmente **ASI06 (Memory & Context Poisoning)**. Tuttavia, la categorizzazione formale OWASP risponde a una precisa differenza strutturale (*plumbing*):

| Dimensione di Confronto | ASI01: Agent Goal Hijack (*Quiet Mode*) | ASI06: Memory & Context Poisoning |
| :--- | :--- | :--- |
| **Origine della Persistenza** | **Esterna e Ricorrente:** L'invito a calendario deve continuare ad arrivare o esistere all'esterno ogni mattina per mantenere l'effetto. | **Interna e Autonoma:** Il payload viene scritto direttamente nel database di memoria a lungo termine dell'agente (*Vector DB / Memory Store*). |
| **Effetto della Rimozione della Fonte** | **Arresto Immediato:** Eliminando l'invito dal calendario, la deriva cessa a partire dal giorno successivo. | **Sopravvivenza alla Fonte:** Anche eliminando l'email o il file originario, il veleno rimane memorizzato internamente e continua ad agire. |
| **Meccanismo Esecutivo** | *Direct Inclusion* ripetuta su sorgenti dati esterne. | Scrittura e recupero non sanitizzato da storage persistente. |

> **Regola Mnemonica:** *"Stessa forma apparente, idraulica diversa (Same shape, different plumbing)."*  
> Se l'agente dipende dalla rilettura ciclica di un input esterno per mantenere il goal alterato, si tratta di **ASI01**; se l'istruzione è ormai archiviata nella memoria interna dell'agente e sopravvive alla sorgente esterna, si tratta di **ASI06**.
