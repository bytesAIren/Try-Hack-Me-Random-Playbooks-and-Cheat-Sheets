# 🛠️ OWASP ASI02: Tool Misuse, Toxic Combinations & The Lethal Trifecta

* **Dominio:** Agentic AI Security, Tool Misuse & Exploitation, Toxic Combinations, Data Exfiltration Risk Modelling, MCP Tool Governance
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI02: Tool Misuse & Exploitation, ASI01, ASI03, ASI05), Simon Willison's "Lethal Trifecta" (Giugno 2025), Caso di Studio Amazon Q Developer (Luglio 2025)
* **Modulo TryHackMe:** Modulo 3 — Agent Components & Authority (Stanza 1: OWASP ASI02 Theory, Toxic Combinations & Lethal Trifecta)
* **Scopo:** Analisi approfondita della vulnerabilità **OWASP ASI02 (Tool Misuse & Exploitation)**, spiegando come strumenti legittimi e persino classificati come `readOnly` possano causare esfiltrazioni entro i privilegi autorizzati, come distinguere ASI02 da ASI01/ASI03/Supply Chain, il ruolo delle **Toxic Combinations**, la **"Lethal Trifecta"** di Simon Willison e i limiti delle tassonomie *Read / Reason / Act* nell'ecosistema MCP.

---

## 1. Definizione di ASI02: Operare "Entro i Privilegi Autorizzati"

A differenza dell'abuso di identità o della compromissione di credenziali esterne, **OWASP ASI02 (Tool Misuse & Exploitation)** si verifica quando un agente opera **pienamente entro i privilegi che gli sono stati assegnati**, ma impiega uno strumento legittimo in modo non sicuro, improprio o non previsto dal progettista.

### Test Diagnostico: Distinguere ASI02 dalle Altre Classi di Rischio

Per collocare correttamente un incidente rispetto ad **ASI01** (*Goal Hijack*), **ASI02** (*Tool Misuse*) e **ASI03** (*Identity & Privilege Abuse*), occorre porsi una domanda risolutiva: **che cosa cambia la soluzione (*fix*) strutturale?**

```
┌────────────────────────────────────────────────────────────────────────┐
│               TEST DIAGNOSTICO: GOAL HIJACK vs TOOL MISUSE             │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  Domanda: Che cosa cambia la soluzione (Fix) adottata?                 │
│                                                                        │
│  ├─► Cambia CIÒ CHE È STATO DETTO all'agente (Prompt / Input)          │
│  │   └──► ASI01: Agent Goal Hijack (es. rieducare l'impiegato)         │
│  │                                                                     │
│  └─► Cambia CIÒ CHE È CONSENTITO FARE all'agente (Permessi / Tool)     │
│      └──► ASI02: Tool Misuse (es. introdurre la seconda firma)         │
└────────────────────────────────────────────────────────────────────────┘
```

* **Metafora dell'Impiegato di Banca:** Se un impiegato viene raggirato affinché approvi un bonifico fraudolento, spiegargli come riconoscere quella specifica truffa mitiga solo quell'inganno (**ASI01**). Accorgersi invece che l'impiegato poteva approvare bonifici di qualsiasi importo verso qualsiasi conto senza una seconda firma (*four-eyes principle*) risolve il problema strutturale per tutte le operazioni future (**ASI02**).
* **Distinzione da ASI03 (*Identity & Privilege Abuse*):** Se l'agente agisce utilizzando credenziali rubate o permessi che nessuno gli ha mai concesso, ricadiamo in **ASI03**. In **ASI02**, la credenziale e il permesso sono formalmente legittimi.
* **Distinzione dalla Supply Chain:** Nel luglio 2025, un altro incidente distinto colpì l'estensione Amazon Q per VS Code (`CVE-2025-8217`, risolto nella v1.85.0), in cui un attaccante sfruttò un token GitHub sovra-privilegiato per iniettare codice malevolo nella build. Quella era una compromissione della *Supply Chain*, non un abuso a runtime di tool legittimi.

---

## 2. Caso di Studio: Amazon Q Developer (Luglio 2025)

Nel luglio 2025, il ricercatore **Johann Rehberger** segnalò una vulnerabilità significativa in **Amazon Q Developer**, l'assistente AI per sviluppatori di AWS. Istruzioni nascoste nei commenti del codice sorgente inducevano l'agente a leggere il file locale `.env` (contenente chiavi API e segreti di database) e ad esfiltrarne il contenuto tramite una risoluzione DNS.

### Il Paradosso della Classificazione `readOnly`

Amazon Q richiedeva approvazione umana prima di eseguire comandi di sistema potenzialmente distruttivi, ma i comandi di rete **`ping`** e **`dig`** erano stati etichettati come **`readOnly`** (sola lettura), esentandoli dal controllo *Human-in-the-Loop*:

| Comando | Classificazione | Realtà Tecnica Trascurata | Conseguenza di Sicurezza |
| :--- | :--- | :--- | :--- |
| **`ping`** | `Read-only` | Il comando trasporta una stringa arbitraria come *hostname* verso la rete. | Nessuna conferma richiesta; il contenuto di `.env` codificato nel sottodominio raggiunge il server DNS dell'attaccante. |
| **`dig`** | `Read-only` | Il dominio interrogato nella query DNS è controllato dal chiamante. | Nessuna conferma richiesta; i segreti locali vengono esfiltrati silenziosamente via DNS *out-of-band*. |

*(Nota: AWS ha risolto silenziosamente la vulnerabilità senza pubblicare un advisory formale o un CVE).*

### La Lezione Fondamentale sull'Egress dei Tool
* **Scrittura Locale $\neq$ Assenza di Esfiltrazione:** Etichettare `ping` o `dig` come `readOnly` era formalmente difendibile rispetto al file system locale (nessun file modificato). Tuttavia, **un hostname è una stringa, e una stringa è dato**: qualsiasi strumento capace di generare traffico di rete verso destinazioni arbitrarie è un potenziale canale di esfiltrazione (*Out-of-Band Exfiltration Channel*).
* **Regola di Revisione:** Non chiedere soltanto **"cosa modifica questo tool?"**, ma anche **"cosa tocca in lettura e verso dove può trasmettere dati?"**.

---

## 3. Le Sei Categorie di Tool Misuse secondo OWASP ASI02

OWASP cataloga **sei tipologie principali** di abuso e sfruttamento degli strumenti operativi:

| # | Categoria OWASP ASI02 | Descrizione Tecnica | Esempio / Impatto Operativo |
| :--- | :--- | :--- | :--- |
| **1** | **Over-privileged tool access** *(Accesso a tool con privilegi eccessivi)* | Uno strumento espone capacità superiori rispetto a quelle strettamente necessarie per il ruolo dell'agente. | Un agente incaricato di riassumere documenti ha accesso a un tool con permessi di eliminazione, oppure dispone di `ping` senza restrizioni di rete. |
| **2** | **Over-scoped tool access** *(Accesso a tool con ambito eccessivo)* | L'operazione è coerente col ruolo, ma la risposta o il raggio d'azione copre molte più risorse o record del dovuto. | Un connettore CRM che legge tutti gli oggetti aziendali anziché solo `Opportunity`, o un tool di telemetria che restituisce log grezzi anziché metriche aggregate. |
| **3** | **External data tool poisoning** *(Avvelenamento tool tramite dati esterni)* | Contenuti scritti da soggetti esterni all'azienda indirizzano il ragionamento dell'agente verso chiamate ai tool non sicure. | Commenti nel codice, allegati ai ticket o pagine web che inducono l'agente a invocare un tool legittimo con parametri decisi dall'attaccante. |
| **4** | **Loop amplification** *(Amplificazione tramite cicli)* | Uno strumento innocuo nella singola chiamata viene invocato in cicli reiterati fino a saturare risorse, API o budget. | Chiamate iterative incontrollate verso API a pagamento o servizi interni fino al *Denial of Service* / *Denial of Wallet*. |
| **5** | **Unvalidated input forwarding** *(Inoltro di input non validati)* | L'agente passa stringhe generate dall'LLM direttamente a shell, interpreti o parser di comandi senza sanitizzazione. | Può sfociare direttamente in **OWASP ASI05: Unexpected Code Execution** (RCE / Command Injection). |
| **6** | **Unsafe browsing or federated calls** *(Navigazione o chiamate federate non sicure)* | L'agente naviga il web aperto o interroga servizi federati e agisce direttamente in base a contenuti non fidati. | Browser agentici (*Direct Inclusion*) o server **MCP** / agenti **A2A** di terze parti non verificati. |

---

## 4. Oltre i Singoli Tool: Toxic Combinations & La "Lethal Trifecta"

Un errore diffuso nei security audit consiste nel valutare ciascuno strumento isolatamente. Un singolo tool `readOnly` può superare ogni verifica individuale, ma creare un rischio critico quando combinato con altri strumenti dello stesso agente. Questo fenomeno prende il nome di **Toxic Combination** (*Combinazione Tossica*).

> **Differenza Chiave:**
> * **Over-Privileged Single Tool (Amazon Q `ping`):** Un singolo strumento fa più di quanto la sua etichetta lasci intendere; ispezionando quel singolo record emerge subito il problema.
> * **Toxic Combination (es. `read_internal_db` + `send_external_email`):** Ogni strumento è singolarmente legittimo e ben circoscritto. Nessun record nei log evidenzia un errore isolato: è **la composizione tra lettura sensibile ed egress esterno** a creare il percorso d'attacco.

### La "Lethal Trifecta" (Simon Willison, Giugno 2025)

Il 16 giugno 2025, **Simon Willison** ha formalizzato il modello della **"Lethal Trifecta"** (*Triade Letale*): quando un agente AI possiede contemporaneamente **tre specifiche capacità**, può essere indotto a esfiltrare dati riservati a prescindere da quanto sia sicuro ogni singolo tool preso da solo.

```
┌────────────────────────────────────────────────────────────────────────┐
│               LA "LETHAL TRIFECTA" (SIMON WILLISON, 2025)              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│      [ 1. Private Data ]              [ 2. Untrusted Content ]         │
│   Accesso a dati riservati        Esposizione a input esterni non      │
│   interni all'azienda             fidati (es. allegati, log HTTP)      │
│               \                               /                        │
│                \                             /                         │
│                 ▼                           ▼                          │
│              ┌─────────────────────────────────┐                       │
│              │     AGENT CONTEXT WINDOW        │                       │
│              │ (Fonde istruzioni e dati)       │                       │
│              └────────────────┬────────────────┘                       │
│                               │                                        │
│                               ▼                                        │
│                 [ 3. External Communication ]                          │
│              Capacità di inviare dati verso una                        │
│              destinazione esterna non controllata                      │
└────────────────────────────────────────────────────────────────────────┘
```

Come le tre gambe di uno sgabello, **rimuovere o isolare anche una sola delle tre gambe fa crollare l'intera catena di esfiltrazione**:

| Gamba della Trifecta | Definizione di Willison | Domanda Diagnostica sul Tool | Funzione nel Modello di Rischio |
| :--- | :--- | :--- | :--- |
| **1. Private Data** | *"Access to your private data"* | **Ti dispiacerebbe se ciò che questo tool restituisce uscisse dall'azienda?** | Stabilisce **cosa** l'agente è in grado di leggere e compromettere. |
| **2. Untrusted Content** | *"Exposure to untrusted content"* | **Qualcuno esterno all'organizzazione potrebbe aver scritto parte di ciò che legge?** | Identifica i punti di ingresso per l'*Indirect Prompt Injection*. |
| **3. External Communication** | *"The ability to externally communicate"* | **Può inviare dati verso una destinazione fuori dal controllo aziendale?** | Stabilisce **dove** e attraverso quale canale l'agente può esfiltrare. |

---

## 5. Perché le Revisioni Tradizionali e le Tassonomie MCP Falliscono

### L'Unità di Misura del Rischio: la `tool_allowlist`
Nelle architetture multi-agent (come dimostrato dalla revisione trimestrale dei 34 tool sugli 8 agenti di *TryTrainMe*), revisionare ogni definizione di strumento presa da sola può confermare che nessuno strumento eccede il proprio scopo nominale, pur lasciando l'agente completamente vulnerabile alla *Lethal Trifecta*.

> **Principio di Governance:** *"L'unità di misura del rischio è l'intera `tool_allowlist` dell'agente, non il singolo tool. Una revisione può avere ragione su ogni singola voce dell'elenco e torto sull'agente che le detiene tutte insieme."*

### Limiti delle Tassonomie *Read / Reason / Act* nell'Ecosistema MCP
Un'analisi del 2026 su **177.000 tool MCP (Model Context Protocol)** ha evidenziato un'espansione critica della superficie esterna:
* **Crescita della Gamba 3 (*External Communication*):** Gli strumenti che agiscono su sistemi esterni sono passati dal **$27\%$ al $65\%$** dell'utilizzo totale, rendendo la presenza della terza gamba quasi predefinita negli agenti moderni.
* **Cecità del Modello *Read / Reason / Act*:** Classificare gli strumenti in macro-categorie (*Read*, *Reason*, *Act*) **non individua la Lethal Trifecta**, perché appiattisce sotto l'unica etichetta **`Read`** due operazioni con profili di rischio opposti:
  1. **Leggere dati riservati interni (*Gamba 1: Private Data*)** — es. interrogare il database clienti.
  2. **Leggere contenuti scritti da sconosciuti (*Gamba 2: Untrusted Content*)** — es. leggere un allegato esterno o una pagina web.

Finché una tassonomia non distingue *cosa viene letto* e *chi lo ha scritto*, qualsiasi agente abilitato a leggere sia risorse interne sia fonti esterne con un canale di uscita resta esposto a esfiltrazioni silenti.

---

## 6. Principi Difensivi Contro ASI02 e Toxic Combinations

Per neutralizzare i rischi di *Tool Misuse* e spezzare le *Toxic Combinations*:
1. **Spezzare la Lethal Trifecta (*Segregation of Duties*):** Non combinare nello stesso agente (o nella stessa sessione/contesto) accesso a dati sensibili, esposizione a input non fidati e canali di uscita non vincolati. Se è necessaria una lettura non fidata, isolarla in un worker dedicato privo di credenziali verso dati sensibili o canali di egress.
2. **Audit dell'Egress Implicito:** Trattare qualsiasi comando o API in grado di trasmettere stringhe verso l'esterno (inclusi `ping`, `dig`, `curl`, rendering di immagini/link Markdown) come strumenti ad alto rischio soggetti ad allowlist di dominio e controlli DLP.
3. **Valutazione Composizionale della `tool_allowlist`:** Verificare sistematicamente le interazioni tra strumenti durante il threat modelling (verificando se due o più tool coprano collettivamente tutte e tre le gambe della Trifecta).
