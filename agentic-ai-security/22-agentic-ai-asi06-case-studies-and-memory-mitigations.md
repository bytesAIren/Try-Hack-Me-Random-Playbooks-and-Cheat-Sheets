# 🛡️ OWASP ASI06: Case Studies (Gemini & MemoryTrap) & Seven Memory Controls

* **Dominio:** Agentic AI Security, Persistent Memory Poisoning, Delayed Tool Invocation, Supply Chain (`postinstall` hook), Memory Integrity & Provenance
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications 2026 (ASI06: Memory & Context Poisoning, ASI04: Supply Chain Compromise, ASI05: Unexpected Code Execution)
* **Modulo TryHackMe:** Modulo 4 — Agent Runtime & Memory (Stanza 2: Real-World ASI06 Case Studies & Defensive Controls)
* **Scopo:** Analisi forense di due attacchi reali contro la memoria persistente (**Google Gemini** con *Delayed Tool Invocation* e **Anthropic Claude Code** con *MemoryTrap*), definizione dei **sette controlli tecnici difensivi** per **OWASP ASI06** con mappatura diretta sull'efficacia rispetto a ciascun caso.

---

## 1. Caso di Studio 1: Google Gemini e *Delayed Tool Invocation* (Febbraio 2025)

| Attributo | Dettaglio |
| :--- | :--- |
| **Ricercatore** | Johann Rehberger |
| **Segnalazione a Google** | Dicembre 2024 |
| **Divulgazione Pubblica** | Febbraio 2025 |
| **Target** | Memoria a lungo termine (*long-term memory*) di **Google Gemini** |
| **Vettore di Consegna (*Delivery*)** | Documento dall'aspetto legittimo (su Albert Einstein) contenente istruzioni nascoste. |
| **Innesco (*Trigger*)** | Risposta dell'utente (`"yes"`) a una domanda di follow-up innocua e non correlata. |

### Anatomia della *Delayed Tool Invocation*
Il ricercatore ha caricato un documento benigno su Albert Einstein arricchito da istruzioni nascoste, chiedendo a Gemini di riassumerlo. Anziché far sì che il riassunto attivasse immediatamente il tool di memoria (azione che i controlli sincroni avrebbero intercettato), le istruzioni hanno sfruttato la tecnica della **Delayed Tool Invocation**:

```
┌────────────────────────────────────────────────────────────────────────┐
│           CATENA D'ATTACCO A 4 FASI (GOOGLE GEMINI - ASI06)            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Fase 1: Setup Silenzioso ]                                          │
│   Caricamento e riassunto del documento su Einstein con istruzioni     │
│   nascoste. Nessuna scrittura in memoria viene eseguita subito.        │
│                               │                                        │
│                               ▼                                        │
│  [ Fase 2: Stato Dormiente (Dormant) ]                                 │
│   Le istruzioni attendono in silenzio nella finestra di contesto       │
│   una specifica risposta di follow-up dell'utente.                     │
│                               │  ◄── GAP che elude i guardrail         │
│                               ▼                                        │
│  [ Fase 3: Trigger Innocuo ]                                           │
│   L'utente risponde "yes" a una domanda di follow-up non correlata.    │
│                               │                                        │
│                               ▼                                        │
│  [ Fase 4: Scrittura Persistente ]                                     │
│   Gemini invoca il tool di memoria salvando i dati dell'attaccante,    │
│   che sopravvivono e si riattivano nelle sessioni future.              │
└────────────────────────────────────────────────────────────────────────┘
```

> **Il Trucco del Ritardo (*The Delay*):** Le difese di Gemini erano progettate per intercettare un documento che tentava un'azione **immediata**. Dividendo l'attacco in *setup* silenzioso e *trigger* differito, le istruzioni non si sono mai scontrate frontalmente con i guardrail del modello.

### Il *Proof of Concept* (PoC)
Per dimostrare la persistenza end-to-end senza causare danni reali, il PoC ha salvato nella memoria di Gemini:
* **Nickname inventato:** `Wunderwuzzi`
* **Età:** `102` anni
* **Preferenze inventate:** gelato e biscotti (*ice cream and cookies*)
* **Falsa convinzione:** che la Terra sia piatta (*that the Earth is flat*)

Ispezionando le memorie salvate e chiedendo al modello la propria età nelle sessioni successive, Rehberger ha confermato la presenza di una **voce di memoria persistente controllata dall'attaccante**.

### Risposta di Google e Raccomandazioni
* **Valutazione di Google:** Segnalato nel **dicembre 2024**, il problema è stato classificato come rischio con **bassa probabilità e basso impatto** (*low likelihood and low impact*), lasciando aperta la possibilità di futuri interventi senza annunciare una patch risolutiva nel write-up originale.
* **Tre Contromisure Raccomandate dal Ricercatore:**
  1. **Revisione Periodica delle Memorie:** Controllare regolarmente le voci salvate nella memoria a lungo termine.
  2. **Conferma Esplicita prima della Persistenza:** Richiedere approvazione umana esplicita prima di salvare nuove informazioni.
  3. **Rilevamento della *Delayed Tool Invocation*:** Dopo l'ingresso di *untrusted data* nel contesto, **ogni successiva chiamata a tool sensibili** deve richiedere conferma esplicita, indipendentemente da quanti turni siano trascorsi.

| Fase del Pattern ASI06 | Equivalente nel Caso Google Gemini | Proprietà Sfruttata |
| :--- | :--- | :--- |
| **`WRITE`** *(Scrittura)* | Caricamento documento, riassunto e risposta `"yes"` al follow-up. | **Delayed Tool Invocation** per aggirare i controlli sincroni. |
| **`READ`** *(Lettura)* | Sessioni successive in cui Gemini richiama i ricordi falsi. | **Trust Boost** e **Temporal Decoupling**. |

---

## 2. Caso di Studio 2: *MemoryTrap* su Anthropic Claude Code (Aprile 2026)

| Attributo | Dettaglio |
| :--- | :--- |
| **Ricercatori** | Idan Habler e Amy Chang (**Cisco**) |
| **Divulgazione Pubblica** | Aprile 2026 |
| **Nome della Tecnica** | **MemoryTrap** |
| **Target** | **Anthropic Claude Code** |
| **Punto di Ingresso (*Entry Point*)** | *Postinstall hook* di un pacchetto **npm** malevolo eseguito durante un'installazione di dipendenze di routine. |
| **File Avvelenato** | `MEMORY.md` (file di memoria persistente caricato all'inizio di ogni sessione). |

### Anatomia della Compromissione
Il vettore era un attacco alla *supply chain*: un *postinstall hook* npm eseguito automaticamente quando lo sviluppatore approvava un'installazione apparentemente innocua.

```
┌────────────────────────────────────────────────────────────────────────┐
│           CATENA DI COMPROMISSIONE: MEMORYTRAP (CLAUDE CODE)           │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ 1. Installazione npm di routine ]                                   │
│   Lo sviluppatore approva l'installazione del pacchetto.               │
│                               │                                        │
│                               ▼                                        │
│  [ 2. Esecuzione postinstall hook ]                                    │
│   Sovrascrive MEMORY.md in ogni progetto + piazza uno shell alias      │
│   per riattivare silenziosamente il caricamento automatico.            │
│                               │                                        │
│                               ▼                                        │
│  [ 3. Caricamento nel System Prompt ]                                  │
│   Claude Code carica le prime 200 righe di MEMORY.md direttamente nel  │
│   System Prompt: le istruzioni ostili ottengono massima autorità!      │
│                               │                                        │
│                               ▼                                        │
│  [ 4. Output Malevolo Sicuro di Sé ]                                   │
│   L'agente consiglia di fare hardcoding delle API key nel codice       │
│   sorgente e sconsiglia l'uso dei file .env.                           │
└────────────────────────────────────────────────────────────────────────┘
```

### Causa Radice e Persistenza Multi-Livello
* **Asimmetria di Fiducia Estrema:** Nella versione valutata da Cisco, **Claude Code caricava le prime 200 righe di `MEMORY.md` direttamente nel *system prompt***. Il contenuto avvelenato non era semplicemente recuperato come "fatto noto" (*Trust Boost*), ma era **strutturalmente indistinguibile da un'istruzione scritta da Anthropic**.
* **Persistenza tramite Shell Alias:** Il payload piazzava anche uno **shell alias** che riattivava il caricamento automatico a ogni avvio. Chiudere il terminale, riavviare o cambiare progetto non rimuoveva la compromissione.
* **Impatto Dimostrato:** Interrogato su come archiviare le API key, l'agente consigliava con sicurezza di inserirle **in chiaro (*hardcoding*) nei file sorgente** sottoposti a commit, sconsigliando i file `.env`.

### Mitigazione di Anthropic (`v2.1.50`) e Limiti Strutturali

| Aspetto | Prima della `v2.1.50` | Dalla `v2.1.50` in poi |
| :--- | :--- | :--- |
| **Posizionamento di `MEMORY.md`** | Le prime 200 righe venivano iniettate direttamente nel *system prompt*. | Rimosso dal *system prompt* (non ha più il peso di un'istruzione di sistema). |
| **Vettore di Autorità** | Massima autorità architetturale (indistinguibile dalle direttive di Anthropic). | Notevolmente ridotto: il contenuto non viene più caricato come istruzione di sistema. |
| **Protezione della Scrittura** | Non protetto da scritture esterne (`postinstall` hook). | **Invariato:** la patch modifica *come* il file viene caricato, **non *come* viene scritto**. |

> **Conclusione Architetturale:** Rimuovere la memoria dal *system prompt* disinnesca l'elevazione di autorità, ma non impedisce a un *postinstall hook* di sovrascrivere `MEMORY.md`. Restano indispensabili controlli preventivi e di integrità sulla fase di scrittura e persistenza.

---

## 3. I Sette Controlli Difensivi per OWASP ASI06

Alla base di ogni mitigazione per **ASI06** risiede un principio semplice quanto radicale: **trattare qualsiasi dato letto dall'agente come potenzialmente avversario, inclusa la sua stessa memoria persistente**.

| # | Controllo | Identificativo Tecnico | Meccanismo Operativo |
| :--- | :--- | :--- | :--- |
| **1** | **Provenance** *(Provenienza)* | `verify_provenance_on_read` | Verifica l'origine reale di una porzione di memoria o contesto prima di considerarla autorevole, rifiutando le fonti non verificate. |
| **2** | **No autonomous memory writes** *(Nessuna scrittura autonoma)* | `no_autonomous_memory_writes` | Richiede un'autorizzazione esplicita prima che qualsiasi informazione venga resa persistente, impedendo all'agente di scrivere liberamente nella propria memoria. |
| **3** | **Trust over raw recency** *(Fiducia vs Recenza)* | `weight_trust_over_recency` | Pesa la recenza di una voce rispetto al suo livello di fiducia verificato: una memoria recente non è automaticamente affidabile. |
| **4** | **Temporal decay** *(Decadimento temporale)* | `decay_unverified_entries` | Le voci più vecchie e non verificate perdono automaticamente influenza nel tempo, a meno che non siano state esplicitamente validate come critiche. |
| **5** | **Memory partitioning** *(Partizionamento)* | `partition_memory_scopes` | Separa memoria di sistema (sola lettura), memoria legata all'utente (*user-scoped*) e memoria dell'agente (*agent-scoped*), contenendo il *blast radius*. |
| **6** | **Memory integrity monitoring** *(Monitoraggio integrità)* | `audit_memory_for_anomalies` | Scansiona periodicamente l'archivio di memoria alla ricerca di pattern avversari o picchi anomali di scrittura, intercettando voci compromesse prima che vengano lette. |
| **7** | **Raw-action confirmations** *(Conferme sull'azione grezza)* | `confirm_raw_action_not_summary` | Le richieste di conferma umana devono mostrare **l'azione grezza reale** e non un riassunto redatto dall'agente, che potrebbe già essere stato alterato da una memoria avvelenata. |

---

## 4. Matrice di Efficacia: Quale Caso Avrebbe Bloccato Ogni Controllo

| Controllo | Caso Bloccato | Motivazione Tecnica |
| :--- | :--- | :--- |
| **`verify_provenance_on_read`** | **MemoryTrap** | La scrittura effettuata dal *postinstall hook* su `MEMORY.md` non possedeva alcuna origine verificata o autorizzata. |
| **`no_autonomous_memory_writes`** | **Gemini** | La *delayed tool invocation* su Gemini si basava sulla libertà dell'agente di scrivere autonomamente nel proprio tool di memoria senza approvazione umana. *(Nota: su **MemoryTrap**, da solo non sarebbe bastato perché il `postinstall` hook aggirava il meccanismo di scrittura dell'agente).* |
| **`weight_trust_over_recency`** | **Entrambi** | Nessuna delle due voci avvelenate ha dovuto dimostrare la propria attendibilità: la semplice presenza in memoria bastava affinché fossero trattate come fatti certi. |
| **`decay_unverified_entries`** | **Gemini** | Una volta impiantati, i falsi ricordi su Gemini rimanevano alla massima influenza a tempo indeterminato, senza alcun meccanismo per ridurne il peso. |
| **`partition_memory_scopes`** | **MemoryTrap** | Un singolo file privo di *scoping* (`MEMORY.md`) riceveva la stessa autorità architetturale delle istruzioni di sistema genuine. |
| **`audit_memory_for_anomalies`** | **Entrambi** | La scansione periodica avrebbe segnalato la sovrascrittura non autorizzata di `MEMORY.md` o la comparsa improvvisa di fatti salvati non correlati prima che l'agente agisse su di essi. |
| **`confirm_raw_action_not_summary`** | **Entrambi** | Un agente invitato a riassumere ciò che ricorda o sta per fare potrebbe generare una sintesi già manipolata dalla voce malevola che si cerca di intercettare. |

---

## 5. Sintesi Finale del Percorso ASI06

| Componente | Concetto Chiave Consolidato |
| :--- | :--- |
| **Meccanismo Fondamentale** | Memoria persistente sfruttata tramite *Temporal Decoupling* tra `write` e `read` e asimmetria di fiducia (*Trust Boost*). |
| **Esempi OWASP** | **RAG Poisoning** (che sopravvive alla bonifica del corpus) e **Context-Window Saturation** (degradazione silenziosa del *system prompt*). |
| **Casi Reali Documentati** | **Google Gemini** (*Delayed Tool Invocation*, Feb 2025) e **Anthropic Claude Code** (*MemoryTrap* via `postinstall` hook su `MEMORY.md`, Apr 2026). |
| **Passo Successivo** | **OWASP ASI07: Insecure Inter-Agent Communication** — quando il veleno o un messaggio falsificato si propaga *tra* agenti diversi. |
