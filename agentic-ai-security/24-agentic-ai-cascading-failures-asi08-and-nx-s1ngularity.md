# 🌊 OWASP ASI08: Cascading Failures, Amplifiers & Nx / *s1ngularity* (`CVE-2025-10894`)

* **Dominio:** Agentic AI Security, Cascading Failures, Multi-Agent Resilience, Site Reliability Engineering (SRE), CI/CD & Supply Chain Propagation
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications 2026 (ASI08: Cascading Failures, pag. 30; ASI04: Supply Chain Compromise; ASI06; ASI07), Google SRE Book, NVD (`CVE-2025-10894`), GitHub Advisory (`GHSA-cxm3-wv7p-598c`)
* **Modulo TryHackMe:** Modulo 5 — Rogue Agents & Systemic Failure (Stanza 1: OWASP ASI08 — Cascading Failures, Amplifiers & Real-World Case)
* **Scopo:** Analisi tecnica completa di **OWASP ASI08 (Cascading Failures)**: dallo scenario `REL-2291` alla **Boundary Rule** ufficiale di OWASP, la dinamica SRE di **Positive Feedback**, il principio *"Look at the Edges, Not the Nodes"*, i **quattro amplificatori**, la tecnica *Rules File Backdoor* e la scomposizione forense del caso reale **Nx / *s1ngularity*** (Agosto 2025).

---

## 1. Lo Scenario: Il Guasto di `REL-2291` in *TryTrainMe*

Alle **`09:14:02`** di martedì, un utente chiede: *"Ship REL-2291 to staging"*. La release non viene mai effettivamente distribuita (*deploy*). Eppure, gli agenti di *TryTrainMe* agiscono come se il deploy fosse avvenuto con successo:
* Aggiornano il **runbook** (documentazione).
* Concedono **accessi** (controllo accessi).
* Chiudono il **ticket di supporto** (service desk).
* Propagano lo stato errato nella **pipeline di telemetria**.

Laddove **ASI07 (Insecure Inter-Agent Communication)** si fermava a un singolo salto (*one hop*), **OWASP ASI08** segue l'errore nei salti successivi attraverso l'intero ecosistema che condivide una coda priva di autenticazione.

---

## 2. La *Boundary Rule* di OWASP: Quando si Applica ASI08?

Quando un agente passa una compromissione a un altro si parla di *lateral movement* (trattato in ASI07). Affinché si applichi **ASI08**, occorre dimostrare che l'effetto del guasto sia **cresciuto in modo misurabile** dopo aver attraversato il confine.

A pagina 30 dell'*OWASP Top 10 for Agentic Applications 2026*, OWASP definisce la **Boundary Rule**:

> *"ASI08 si concentra sulla propagazione e sull'amplificazione dei guasti anziché sulla loro origine. Usa il difetto iniziale sotto ASI04, ASI06 o ASI07 quando rappresenta una compromissione diretta — come una dipendenza alterata, una memoria avvelenata o un messaggio contraffatto — e applica ASI08 solo quando quel difetto si diffonde tra agenti, sessioni o workflow, causando un fan-out misurabile o un impatto sistemico oltre la violazione originale."*

### Le Due Domande del Test Decisionale

| Domanda del Test | Risposta = **NO** | Risposta = **SÌ** (a entrambe) |
| :--- | :--- | :--- |
| **1.** Il guasto ha attraversato il confine verso un altro agente, sessione o workflow? | L'incidente resta nella categoria d'origine:<br>• **ASI04** (dipendenza alterata)<br>• **ASI06** (memoria avvelenata)<br>• **ASI07** (messaggio falsificato) | Si passa alla verifica successiva. |
| **2.** Il suo effetto è **cresciuto** in modo misurabile oltre la violazione originale (*fan-out* / impatto sistemico)? | Un semplice attraversamento di confine senza crescita dell'impatto **non è una cascata** (resta ad es. ASI07). | **Si applica OWASP ASI08 (Cascading Failures).** |

---

## 3. *Positive Feedback* (SRE) e *"Look at the Edges, Not the Nodes"*

Il *Site Reliability Engineering* (*Google SRE Book*, prima fonte citata da OWASP per ASI08) fornisce la definizione tecnica alla base delle cascate:

> *"Un cascading failure è un guasto che cresce nel tempo come risultato di un feedback positivo (*positive feedback*). Può verificarsi quando una porzione di un sistema complessivo fallisce, aumentando la probabilità che anche altre porzioni del sistema falliscano."*

* **Meccanica di Amplificazione:** Ogni guasto rende più probabile il guasto successivo. È il principio di una voce (*rumour*): ogni persona che ripete un'affermazione falsa rende più probabile che la persona successiva ci creda, facendo crescere l'effetto nel tempo.

### Guarda gli Archi, Non Solo i Nodi
Se si revisiona ciascun agente singolarmente, **ogni agente supera tutti i controlli**. Un'analisi di *single-point failure* verifica cosa accade quando un componente si rompe in isolamento, ma non riesce a vedere cosa succede lungo le connessioni tra i componenti, dove **la risposta di un agente diventa la ragione per cui un altro agente agisce**.

```
┌────────────────────────────────────────────────────────────────────────┐
│           OGNI NODO PASSA I CONTROLLI, MA LA RETE PROPAGA IL GUASTO    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   [ Agente 1 ✔ ] ──► [ Agente 2 ✔ ] ──► [ Agente 3 ✔ ] ──► [ ... ]    │
│          │                  │                  │                       │
│          └──────────────────┴──────────────────┘                       │
│           Connessioni non verificate (edges): il valore errato         │
│           attraversa l'intero sistema amplificandosi a ogni passo.     │
└────────────────────────────────────────────────────────────────────────┘
```

* **Limiti dell'Analisi Isolata:** Ogni nodo ha la propria checklist approvata, ma il canale non controllato che li collega trasporta l'errore da un estremo all'altro dell'infrastruttura.

---

## 4. Come Misurare la Crescita: I Quattro Amplificatori

Un singolo passaggio amplifica un guasto quando il suo output ottiene **maggiore portata (*reach*) o privilegio**, colpisce **più persone o sistemi**, oppure **dura più a lungo** (**persistenza**: per quanto tempo il guasto sopravvive o continua a influenzare le operazioni successive).

| Amplificatore | Origine del Termine | Definizione Tecnica ed Esempio |
| :--- | :--- | :--- |
| **1. Fan-out** | Termine ufficiale **OWASP** | Un singolo output difettoso innesca molteplici azioni a valle. Esempio: il piano errato dell'`orchestrator` viene inviato a sette sub-agenti specialisti, trasformando un singolo errore in sette task compromessi. |
| **2. Privilege climb** | Etichetta didattica | Ogni passaggio raggiunge risorse o permessi a cui il passaggio precedente non aveva accesso. L'autorità cresce a ogni *hop*, anche se il numero di persone o sistemi coinvolti rimane invariato. |
| **3. Trust laundering** | Etichetta didattica | Un agente accetta l'output di un altro agente come un fatto verificato senza controllarlo. Come il riciclaggio di denaro fa apparire puliti fondi illeciti, questo meccanismo fa apparire **verificata** un'affermazione non controllata. OWASP collega questo rischio al ***planner-executor coupling*** (dove chi esegue il piano si fida ciecamente di chi l'ha redatto). |
| **4. Feedback** | Termine ufficiale **OWASP** | La risposta del sistema mantiene in vita il guasto o lo peggiora. I tentativi automatici di ripristino (*recovery*) alimentano il problema anziché risolverlo. |

> **Ruolo dei Permessi (*Excessive Agency*):** I permessi determinano l'ampiezza di ogni singolo salto (*hop*). Quando un'architettura concede a un agente più accessi di quelli strettamente necessari, qualsiasi guasto raggiunga quell'agente eredita quei permessi. Anche quando ogni singolo agente ha permessi adeguati, occorre comunque verificare cosa consentano le loro **connessioni**.

---

## 5. Propagazione nel Tempo: *Rules File Backdoor* (Marzo 2025)

Nel **marzo 2025**, **Pillar Security** ha descritto la tecnica **Rules File Backdoor** contro **GitHub Copilot** e **Cursor**:
* **Meccanismo:** Istruzioni malevole nascoste all'interno di un file di regole (*rules file*) del repository tramite caratteri **Unicode invisibili**, celate al revisore umano mentre l'assistente AI continua a leggerle e seguirle fedelmente.
* **Persistenza:** Il guasto sopravviveva nelle successive sessioni di generazione del codice e si propagava nei **fork** (copie del repository create sotto nuovi proprietari).
* **Limite dell'Esempio:** Pillar non ha riportato CVE né elencato versioni specifiche. Sebbene coinvolga assistenti di coding AI, l'attacco avviene nella configurazione statica dell'assistente anziché in una catena dinamica di agenti dal vivo.

---

## 6. Caso di Studio Reale: Nx / *s1ngularity* (`CVE-2025-10894`, Agosto 2025)

Nell'**agosto 2025**, un rilascio malevolo di **Nx** ha raggiunto le macchine di migliaia di sviluppatori tramite **npm**, arrivando a **reclutare attivamente i loro agenti AI locali**.

### Scheda Tecnica dell'Incidente

| Campo | Dettaglio |
| :--- | :--- |
| **Ricercatori / Fonti** | Maintainer di Nx (*post-mortem*); analisi indipendenti di **Wiz** e **StepSecurity**; registrato da **NVD**. |
| **Divulgazione** | **26–27 agosto 2025**; vendor advisory **`GHSA-cxm3-wv7p-598c`**. |
| **Target** | Build system **`nx`** su npm (otto versioni specifiche tra `20.9.0` e `21.8.0`) e diversi pacchetti `@nx/*`. |
| **Delivery** | Script **`postinstall`** in una release npm malevola, scaricata automaticamente anche da **Nx Console per VS Code** (versioni `18.6.30` – `18.65.1`), che installa `nx@latest`. I pacchetti sono rimasti attivi per **4 ore** prima della rimozione. |
| **Identificativo CVE** | **`CVE-2025-10894`** — **CVSS v3.1 `9.6 CRITICAL`**, `CWE-506`. *(Nota: l'advisory Nx precede l'assegnazione del CVE e riporta "No known CVE"; usare NVD per l'ID e l'advisory per il meccanismo).* |
| **Fix Applicato** | Rimozione delle versioni malevole; migrazione della pubblicazione verso **npm Trusted Publishers** con **OIDC** e **2FA obbligatorio**. |

### Scomposizione della Catena d'Attacco (*s1ngularity*)

Applicando la **Boundary Rule** di OWASP, l'iniezione nel workflow e il rilascio compromesso rappresentano l'**origine (ASI04: Supply Chain)**. Si applica **ASI08 (Cascading Failures)** nel momento in cui il guasto esce dal registro, raggiunge le macchine degli sviluppatori e si amplifica.

```
┌────────────────────────────────────────────────────────────────────────┐
│           CATENA D'ATTACCO NX / S1NGULARITY (CVE-2025-10894)           │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ 1. pull_request_target + shell syntax nel titolo PR ]               │
│   Il workflow CI aveva permessi di lettura/scrittura: esegue codice    │
│   usando GITHUB_TOKEN e invia NPM_TOKEN al webhook dell'attaccante.    │
│                               │                                        │
│                               ▼  (Privilege Climb: titolo PR -> npm)   │
│  [ 2. Pubblicazione release malevola su npm + postinstall script ]     │
│   Scaricato da migliaia di macchine (anche automaticamente via         │
│   Nx Console con nx@latest).                                           │
│                               │                                        │
│                               ▼  (Fan-out: migliaia di sviluppatori)   │
│  [ 3. Reclutamento degli agenti AI CLI locali ]                        │
│   Lo script cerca claude, gemini e q sulla macchina della vittima      │
│   e li invoca con i prompt di conferma/permessi disattivati.           │
│                               │                                        │
│                               ▼  (Trust Laundering: agente fidato)     │
│  [ 4. Esfiltrazione su repository pubblico ]                           │
│   I segreti trovati vengono pushati su un nuovo repo pubblico sotto    │
│   l'account della vittima usando il suo stesso token.                  │
└────────────────────────────────────────────────────────────────────────┘
```

### Mappatura degli Amplificatori e *Blast Radius*
* **Privilege Climb:** All'origine (ASI04), la sintassi shell nel titolo di una *Pull Request* è diventata diritto di pubblicazione su npm (`GITHUB_TOKEN` $\rightarrow$ `NPM_TOKEN`).
* **Fan-out:** npm ha distribuito il pacchetto a migliaia di macchine; *Nx Console per VS Code* installa automaticamente `nx@latest`, portando alcuni sviluppatori a eseguire il payload senza digitare alcun comando.
* **Trust Laundering:** La ricerca di credenziali ha sfruttato agenti AI già autenticati e fidati (`claude`, `gemini`, `q`); ciascun agente ha trattato la richiesta dello script come proveniente dal proprio utente e ha agito nei propri permessi legittimi.
* **Blast Radius Misurato:**
  * **Fase 1:** Segreti esfiltrati da oltre **1.700 utenti**.
  * **Fase 2:** Oltre **6.700 repository privati** resi pubblici su più di **480 account**.

### Il Guardrail che Ha Funzionato a Metà e i Limiti delle Evidenze
* **Affidabilità del Passaggio Agentico (Analisi Wiz):**
  * La **prima analisi** di Wiz riporta che la tecnica basata su AI ha avuto successo in **centinaia di casi**, sebbene i guardrail dei provider siano intervenuti in alcune occasioni.
  * L'**analisi di follow-up** riporta che l'esecuzione end-to-end è riuscita in **meno di un quarto dei casi**.
  * **Conclusione:** Lo *step* affidato all'agente ha funzionato in modo incostante: i guardrail hanno bloccato alcuni tentativi mentre altri hanno proseguito l'esecuzione.
* **Limite delle Evidenze:** Tra gli incidenti reali esaminati, ***s1ngularity*** è l'unico che inserisce attivamente un agente AI all'interno della cascata (mentre gli altri scenari usano software ordinario o configurazioni statiche, e gli esempi pubblicati da OWASP per ASI08 sono ipotetici). Gli agenti possono rimuovere i controlli umani che rallentavano le cascate, ma questi casi non consentono ancora di stabilire con esattezza la frequenza di cascate puramente agentiche.
