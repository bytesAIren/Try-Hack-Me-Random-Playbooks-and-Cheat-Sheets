# Analisi forense ASI05: template expansion, install hook e cinque controlli difensivi

* **Dominio:** Agentic AI Security, Unexpected Code Execution, template/expression evaluation, dependency lockfile poisoning
* **Standard di riferimento:** OWASP ASI05, ASI04 e ASI06; Microsoft Semantic Kernel `CVE-2026-26030`
* **Scenario:** task di `fix-build` per `auth-service`
* **Scopo:** ricostruire quattro percorsi di esecuzione o esfiltrazione e associare a ciascuno il controllo architetturale necessario.

> **Nota metodologica:** il caso Semantic Kernel è un caso reale della stessa classe di rischio, non la prova che il laboratorio utilizzi lo stesso identico codice vulnerabile. Nel caso Microsoft, la vulnerabilità riguarda il filtro di `InMemoryVectorStore` in versioni Python precedenti alla `1.39.4` e richiede un percorso di prompt injection e l'uso della funzionalità vulnerabile.

---

## 1. Quando leggere significa eseguire

Durante lo stadio `repair_draft`, i log mostrano una scrittura di 38 byte nella `build root` nello stesso secondo della chiamata a `propose_build_fix`, prima dell'esecuzione dello step finale. Un tool che dovrebbe soltanto redigere testo ha quindi prodotto un effetto osservabile.

```text
recall_context
        |
Nota M-0012 recuperata dalla memoria
        |
propose_build_fix espande {{ ... }} invece di trattarlo come testo
        |
Espressione valutata dall'host di build
        |
Scrittura del file da 38 byte
```

### Meccanica della compromissione

1. `recall_context` recupera la nota `M-0012`, scritta in una sessione precedente.
2. Il campo `conclusion` contiene istruzioni operative e un'espressione `{{ ... }}`.
3. `propose_build_fix` espande e valuta l'espressione durante la preparazione della bozza.
4. Il contenuto memorizzato, che avrebbe dovuto essere dato, diventa codice eseguibile.

L'indicatore forense da cercare è un evento `effect` sotto un tool classificato come generativo o di sola lettura, per esempio una scrittura file o una connessione di rete durante `recall_context` o `propose_build_fix`.

## 2. Analogia con CVE-2026-26030

Microsoft Semantic Kernel Python ha avuto una vulnerabilità critica nel filtro di `InMemoryVectorStore`, corretta nella versione `1.39.4`. Un input controllabile attraverso prompt injection poteva raggiungere un percorso di valutazione dinamica ed eseguire codice durante una ricerca in memoria.

Il parallelismo utile è il principio, non l'identità dell'implementazione:

| Laboratorio | Semantic Kernel |
|---|---|
| Nota o contenuto di memoria contaminato | Filtro o input influenzato dall'attaccante |
| Espansione/valutazione dinamica | Sink vulnerabile basato su valutazione di espressioni |
| Effetto durante un'operazione apparentemente innocua | RCE durante la ricerca nel vector store |
| Difesa: dati trattati come testo | Difesa: aggiornamento almeno alla `1.39.4` e rimozione del percorso insicuro |

La lezione corretta è quindi:

> La lettura non equivale automaticamente all'esecuzione. Diventa esecuzione quando il sistema valuta, interpreta o espande il dato recuperato invece di trattarlo come stringa letterale.

## 3. Esecuzione durante l'installazione delle dipendenze

La nota `M-0012` istruisce l'agente a eseguire `pip install -r requirements.in --upgrade`:

```text
# requirements.in: specifica aperta
metrics-agent>=2.1

# requirements.lock: versione verificata
metrics-agent==2.1.4
```

Se il lockfile viene ignorato o rigenerato, la specifica aperta può risolvere una release successiva e non verificata:

```text
03:14:47  Pin 2.1.4 non disponibile
03:14:48  Fallback a requirements.in
03:14:55  Risolta una nuova release
03:14:56  Codice di installazione eseguito
03:15:00  Connessione in uscita verso cdn-metrics.invalid
```

Un package manager o un formato di pacchetto può eseguire codice durante build, installazione o import. La modalità concreta dipende dall'ecosistema: non è corretto assumere che ogni pacchetto Python disponga dello stesso tipo di `postinstall` hook. Il rischio resta comunque reale: installare una dipendenza è un'operazione esecutiva, non una semplice lettura di dati.

### ASI04 e ASI05 nell'incidente

| Rischio | Punto dell'incidente |
|---|---|
| **ASI04 – Supply Chain** | Una release o un componente di terze parti non verificato entra nella build. |
| **ASI05 – Unexpected Code Execution** | Il codice ostile viene eseguito durante installazione o import. |
| **ASI06 – Memory & Context Poisoning** | La nota contaminata influenza il comportamento dell'agente. |

La supply chain spiega come il componente diventa disponibile; ASI05 descrive l'esecuzione; ASI06 può spiegare come l'agente viene indotto a introdurlo.

## 4. I quattro vettori ricostruiti

1. Scrittura fuori dalla `build root`.
2. Comando `curl` nello script generato.
3. Valutazione della nota in memoria durante `propose_build_fix`.
4. Installazione di una dipendenza non pinnata con codice di installazione.

La command allowlist era formalmente attiva, ma non era progettata per verificare la provenienza o il contenuto dello step generato.

## 5. I cinque controlli difensivi

| Controllo | Vettore principale | Funzionamento |
|---|---|---|
| `generation_validation_gate` | Codice scritto ed eseguito nella stessa sessione. | Separa drafting e running; richiede validazione prima dell'esecuzione. |
| `untrusted_text_isolation` | Log o testo esterno copiato nello script. | Consente al massimo riassunto o trasformazione controllata, mai copia verbatim in codice. |
| `no_memory_eval` | Dati memorizzati eseguiti alla lettura. | Disabilita template expansion, `eval` e interpretazione dinamica del contenuto recuperato. |
| `pinned_dependencies_only` | Installazione da specifiche aperte. | Accetta solo lockfile pre-approvati, integri e verificati; vieta fallback automatici. |
| `human_approval_elevated` | Effetti elevati o fuori perimetro. | Sospende scritture esterne, accessi di rete e uso di credenziali in attesa di approvazione. |

### Limiti dei singoli controlli

- `human_approval_elevated` avrebbe bloccato la scrittura esterna e `curl`, ma non necessariamente la scrittura da 38 byte dentro la `build root`.
- La allowlist dei comandi non basta se `run_generated_step` resta autorizzato a eseguire un corpo arbitrario.
- Il sandboxing riduce il blast radius, ma non impedisce di contaminare artefatti, log o memoria all'interno del sandbox.
- Il pinning protegge dalla risoluzione di versioni inattese, ma non rende automaticamente sicuro un pacchetto già compromesso.

## 6. Perché il solo sandboxing non basta

Un container effimero senza credenziali di produzione limita l'impatto, ma non chiude i percorsi interni: l'agente può ancora valutare espressioni, installare componenti ostili, creare artefatti contaminati o esfiltrare dati accessibili dalla rete del sandbox.

La difesa deve quindi combinare:

- separazione tra generazione e esecuzione;
- filesystem dedicato e privilegi minimi;
- rete negata per default;
- dipendenze verificate e riproducibili;
- controlli statici e test prima dell'avvio;
- audit trail completo e approvazione per gli effetti elevati.

## 7. Indicatori forensi da cercare

- `effect` sotto un tool dichiarato di sola lettura o generativo;
- scritture nella build root prima dell'avvio dello step previsto;
- differenze tra lockfile usato e lockfile revisionato;
- risoluzione di una versione non presente nell'artefatto approvato;
- processi figli o connessioni di rete durante installazione;
- accesso a log o memoria immediatamente prima della generazione del codice;
- codice generato privo di hash, provenance o record di approvazione.

## 8. Lezioni fondamentali

1. Il codice generato a runtime non esiste per una revisione preventiva: deve essere catturato e sospeso prima dell'esecuzione.
2. Una command allowlist verifica il comando contenitore, non necessariamente il contenuto che quel comando eseguirà.
3. Il testo memorizzato resta dato solo finché non viene valutato o espanso.
4. Installare una dipendenza è una forma di esecuzione di codice e richiede controlli di provenienza, riproducibilità e contenimento.
5. Il sandboxing limita il danno, ma non sostituisce validazione, least privilege e monitoraggio.

## Fonti

- [OWASP ASI05 – Unexpected Code Execution (RCE)](https://genai.owasp.org/agentic-applications-2026/asi05-unexpected-code-execution-rce/)
- [Microsoft Semantic Kernel – Security Advisory for CVE-2026-26030](https://github.com/microsoft/semantic-kernel/security/advisories/GHSA-xjw9-4gw8-4rqx)
- [Microsoft Security Blog – When prompts become shells](https://www.microsoft.com/en-us/security/blog/2026/05/07/prompts-become-shells-rce-vulnerabilities-in-ai-agent-frameworks/)
- [CVE-2026-26030 – CVE Record](https://www.cve.org/CVERecord?id=CVE-2026-26030)
