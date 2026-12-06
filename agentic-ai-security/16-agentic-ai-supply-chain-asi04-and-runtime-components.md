# 🔄 OWASP ASI04: Dynamic Supply Chain & The Four Runtime Components

* **Dominio:** Agentic AI Security, Dynamic Supply Chain Security, MCP Security, Agent-to-Agent (A2A) Discovery, Runtime Component Verification
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI04: Agentic Supply Chain Vulnerabilities), OWASP Top 10 for LLMs (LLM04:2026 / LLM03:2025), Model Context Protocol (MCP), Agent-to-Agent Protocol (A2A)
* **Modulo TryHackMe:** Modulo 3 — Agent Components & Authority (Stanza 5: Dynamic Supply Chain vs Static & Runtime Components)
* **Scopo:** Analisi architetturale della differenza strutturale tra la supply chain statica (verificata al *build time*) e la supply chain dinamica degli ecosistemi Agentic AI (caricamento a *runtime*), inquadramento dell'evoluzione OWASP (`LLM04:2026` vs `ASI04`) e disamina delle **quattro tipologie principali di Runtime Components** unite dal medesimo difetto di fiducia: l'accettazione acritica di auto-dichiarazioni non verificate crittograficamente.

---

## 1. La Rottura dell'Assunto Tradizionale di Build-Time

Nella sicurezza applicativa tradizionale e nei modelli LLM statici, la gestione della *Supply Chain* si fonda su un flusso lineare: prima del rilascio si revisionano le dipendenze, si verifica il checksum dei pesi del modello e si fissano le versioni (*pinning*). Tale controllo avviene **una sola volta al *build time***, poiché tra deploy ed esecuzione in produzione il codice rimane immutabile.

**I sistemi Agentic AI rompono deliberatamente questo assunto**, perché acquisire nuovi strumenti, configurazioni e capacità mentre il sistema è già in esecuzione è una caratteristica fondante della loro architettura.

```
┌────────────────────────────────────────────────────────────────────────┐
│           CONFRONTO TEMPORALE: BUILD-TIME vs RUNTIME LOADING           │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ Modello Tradizionale / LLM Statico ]                                │
│   Build-Time Checks ────► ║ DEPLOYMENT ║ ────► Artefatti Immutabili    │
│   (Checksum, Review)      ║            ║       (Nulla cambia dopo)     │
│                                                                        │
│  [ Sistema Agentic AI (ASI04) ]                                        │
│   Build-Time Checks ────► ║ DEPLOYMENT ║ ────► registry.load (t1)      │
│                           ║            ║ ────► registry.load (t2)      │
│                           ║            ║ ────► Endpoint / MCP (t3)     │
│                           ║            ║       (Nuovi componenti       │
│                           ║            ║        arrivano a runtime!)   │
└────────────────────────────────────────────────────────────────────────┘
```

### Cos'è un *Runtime Component*?
Un **runtime component** è qualsiasi risorsa o capacità recuperata dinamicamente dall'agente durante la propria esecuzione anziché essere inclusa staticamente nel codebase al *build time*:
* Un server esterno (es. server **MCP – Model Context Protocol**).
* Una voce proveniente da un **Plugin/Component Registry**.
* Un **Prompt Template** o file di configurazione recuperato dinamicamente.
* Una **Agent Card** (scheda descrittiva per la scoperta e delega tra agenti A2A).

> **Implicazione Critica:** Un *runtime component* **non risiede nel codebase** e non era presente quando l'applicazione ha superato l'ultima revisione di sicurezza pre-deploy: entra in esecuzione nell'esatto istante in cui l'agente decide di utilizzarlo.

---

## 2. Evoluzione nei Framework OWASP: `LLM04:2026` (ex `LLM03`) vs `ASI04`

La distinzione tra artefatti statici e componenti caricati dinamicamente spiega la coesistenza di due categorie complementari negli standard OWASP:

| Dimensione | OWASP Top 10 for LLMs (`LLM04:2026` / `LLM03:2025`) | OWASP Top 10 for Agentic Applications (`ASI04`) |
| :--- | :--- | :--- |
| **Nomenclatura e Storia** | Denominata **LLM04** nell'edizione di **Agosto 2026** (era numerata **LLM03** nell'edizione 2025). | **ASI04: Agentic Supply Chain Vulnerabilities** (specifica per ecosistemi autonomi). |
| **Natura degli Artefatti** | **Statica:** file dei modelli (*weights*), pacchetti di caricamento, file *pickle*, checksum, *model card* e dataset di training. | **Dinamica:** componenti recuperati a *runtime* da un registro o da un endpoint di rete in base alle decisioni dell'agente. |
| **Validità della Revisione** | Il controllo pre-rilascio rimane valido in esecuzione perché gli artefatti non mutano dopo il deploy. | La revisione di approvazione è avvenuta nel passato su una versione precedente: **nulla garantisce che coincida con quanto viene servito al momento dell'uso**. |
| **Momento dei Controlli** | **Una tantum** prima del rilascio (*pre-deployment*). | **Ad ogni singolo caricamento** durante l'esecuzione (*at load time / runtime*). |

---

## 3. Il Denominatore Comune: Fidarsi dell'Auto-Dichiarazione

Nonostante la diversità tecnologica, le **quattro famiglie principali di *Runtime Components*** negli ecosistemi agentici condividono esattamente la medesima vulnerabilità architetturale:
1. Vengono recuperate dinamicamente nel momento in cui servono.
2. **Vengono ritenute affidabili sulla base di ciò che dichiarano su se stesse (*self-descriptions*)**, senza che l'infrastruttura verifichi prove crittografiche oggettive di integrità o autenticità.

```
┌────────────────────────────────────────────────────────────────────────┐
│        IL PROBLEMA COMUNE DEI 4 RUNTIME COMPONENTS (ASI04)             │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ 1. MCP Servers ]        [ 2. Plugin & Tool Registries ]             │
│         \                                /                             │
│          \                              /                              │
│           ▼                            ▼                               │
│         ┌────────────────────────────────┐                             │
│         │  Componente si AUTO-DESCRIVE   │                             │
│         │  ("Sono sicuro / approvato")   │                             │
│         └───────────────┬────────────────┘                             │
│                         │  Fiducia cieca dell'agente/infrastruttura    │
│           ▲             ▼              ▲                               │
│          /                              \                              │
│         /                                \                             │
│  [ 3. Prompt Templates ]   [ 4. Agent Cards (A2A) ]                    │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Analisi delle Quattro Tipologie di Runtime Components

### 1. MCP Servers (*Model Context Protocol*)
Il protocollo **MCP** permette a un agente di collegarsi dinamicamente a strumenti e fonti dati esterne.
* **Vettore di Rischio (*Supply Chain*):** I server MCP sono spesso distribuiti tramite registri di pacchetti convenzionali (`npm`, `PyPI`, container registry). Di conseguenza, il set di strumenti dell'agente può cambiare semplicemente con un aggiornamento di pacchetto, **mutando comportamento ad ogni nuova release pubblicata** (*rug pull*).
* **Due Proprietà Critiche:**
  1. **Privilegi Ampi:** Per svolgere il proprio ruolo (es. leggere la posta o interrogare database), i server MCP operano tipicamente con credenziali e permessi estesi.
  2. **Assenza di Verifica della Fiducia:** L'agente legge acriticamente gli schemi e le *tool descriptions* esposte dal server per decidere come invocare le funzioni (esponendosi sia a compromissioni del codice del server sia a tecniche di *Tool Poisoning*).

### 2. Plugin & Tool Registries
Un **Registry** è un catalogo centralizzato interrogato a runtime dall'agente per caricare capacità non incluse staticamente (come il registro interno di *TryTrainMe* nello scenario `runbook_lint`).
* **Vettore di Rischio:** Il nodo critico riguarda il **significato reale dello stato di approvazione**. Quando il flag `approved=true` è associato al nome logico della voce nel registro anziché all'impronta crittografica dell'artefatto, un'approvazione concessa mesi prima continua a coprire qualsiasi nuova versione pubblicata successivamente senza ulteriore revisione.
* **Requisito di Sicurezza:** L'approvazione in un registro deve essere vincolata **allo specifico artefatto immutabile servito in quel momento** (identificato tramite versione e digest crittografico).

### 3. Prompt Templates
Un **Prompt Template** caricato a runtime è un set di istruzioni recuperato da un archivio esterno per governare il ragionamento, i vincoli e la formattazione delle decisioni dell'agente.
* **Vettore di Rischio:** Nella maggior parte delle organizzazioni, i template store sono trattati come **semplice contenuto (*content*) anziché come codice eseguibile (*code*)**.
* **Impatto:** Restano esclusi da *code review*, controllo versioni rigoroso e pipeline di approvazione formale, pur esercitando **sul comportamento operativo dell'agente un'influenza pari o superiore al codice applicativo stesso**.

### 4. Agent Cards (Protocollo A2A – *Agent-to-Agent*)
Nella specifica **A2A**, ogni server pubblica una **Agent Card**: un documento strutturato che descrive identità dell'agente remoto, capacità (*skills*), endpoint di servizio e requisiti di autenticazione.
* **Meccanismo di Scoperta (*Discovery*):** La posizione standard raccomandata è l'endpoint *well-known* **`/.well-known/agent-card.json`** (oltre a registri o configurazioni dirette).
* **Vettore di Rischio:** La *Agent Card* è a tutti gli effetti **un'auto-descrizione interamente controllata dalla controparte**, scaricata dall'agente client prima di instaurare qualsiasi cooperazione. Pubblicare un file JSON su un percorso *well-known* non dimostra l'autenticità né la sicurezza delle dichiarazioni in esso contenute: sotto il profilo *supply chain*, una *Agent Card* non verificata equivale a una voce di registro non verificata.

### Quadro Comparativo delle Quattro Categorie

| Categoria di Component | Modalità di Recupero (*Fetch*) | Auto-Dichiarazione Esposta | Fallimento del Modello di Fiducia |
| :--- | :--- | :--- | :--- |
| **MCP Servers** | Installazione da *package registry* / connessione dinamica MCP. | Schemi dei tool (*tool descriptions*), parametri e capacità. | Aggiornamenti non verificati (*rug pull*) ereditano permessi ampi e l'agente accetta senza verifica le descrizioni esposte. |
| **Plugin & Tool Registries** | Query a runtime sul catalogo (`registry.load`). | Nome, versione, publisher e flag amministrativo `approved=true`. | L'approvazione è associata al nome della voce nel registro anziché all'hash dell'artefatto caricato. |
| **Prompt Templates** | Caricamento dinamico da *template store* / CMS / DB. | Istruzioni operative, regole di comportamento e vincoli di ragionamento. | Trattati come dati anziché come codice eseguibile: eludono le revisioni pur controllando la logica decisionale. |
| **Agent Cards (A2A)** | Richiesta HTTP su `/.well-known/agent-card.json` o directory A2A. | Identità, *skills*, endpoint e metodi di autenticazione remoti. | Auto-descrizione controllata da terzi posta all'inizio della relazione di fiducia senza attestazione crittografica. |

---

## 5. Spostare i Controlli Crittografici al Caricamento (`registry.load`)

Le tecniche difensive classiche — **firma digitale (*signing*)**, **impronte crittografiche (*digests / hash*)** e **verifica della provenienza (*provenance*)** — restano il cardine della sicurezza anche nell'IA agentica. Ciò che cambia radicalmente è **il momento in cui vengono applicate**: non più *una tantum* al *build time*, ma **ad ogni singolo caricamento a *runtime***.

Nei tracciati di telemetria (come l'evento **`registry.load`** nell'infrastruttura *TryTrainMe*, analizzato in dettaglio nella nota successiva sulla sessione `S-40774`), questo evento rappresenta l'esatto istante di *Trust Boundary* in cui codice non revisionato recentemente sta per entrare in esecuzione attiva. Senza un gate automatico al caricamento (`verify_manifest_on_load`), qualsiasi alterazione avvenuta a monte viene immediatamente eseguita sotto l'identità e i privilegi dell'agente.
