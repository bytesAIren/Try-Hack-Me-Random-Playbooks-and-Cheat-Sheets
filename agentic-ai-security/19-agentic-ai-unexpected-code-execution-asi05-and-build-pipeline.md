# OWASP ASI05: Unexpected Code Execution e la Build Pipeline di TryTrainMe

* **Dominio:** Agentic AI Security, Unexpected Code Execution, CI/CD Pipeline Security, Dynamic Code Generation
* **Standard di riferimento:** OWASP Top 10 for Agentic Applications 2026, ASI05: Unexpected Code Execution (RCE)
* **Sistema analizzato:** `deploy-agent`, servizio `auth-service`, build pipeline di TryTrainMe
* **Scopo:** comprendere perché una command allowlist statica non sia sufficiente quando un agente genera codice a runtime e lo invia immediatamente a un executor.

> **Scenario in una frase:** un input non fidato raggiunge log o memoria, l'agente lo usa per generare uno step di riparazione e l'executor esegue quello step perché il comando contenitore è formalmente autorizzato.

---

## 1. I due percorsi verso l'executor

Un agente che esegue codice non agisce direttamente sul sistema operativo: invoca un executor, cioè uno strumento che traduce una richiesta in operazioni reali. Il rischio dipende soprattutto da come il codice arriva all'executor.

```text
Percorso statico
Manifest o playbook
        |
Revisione umana e controlli deterministici
        |
Executor: esecuzione dell'ordine approvato

Percorso dinamico (ASI05)
Input, log o memoria
        |
Agente: genera uno script o una patch a runtime
        |
Validazione insufficiente o assente
        |
Executor: esecuzione immediata dello step generato
```

Nel percorso statico il contenuto da eseguire esiste prima del run e può essere revisionato. Nel percorso dinamico il codice nasce durante l'esecuzione; se non viene sottoposto a un gate separato, nessun essere umano o controllo deterministico lo ha necessariamente esaminato prima dell'avvio.

## 2. La build pipeline di TryTrainMe

Il manifest di `/build/manifests/auth-service.yaml` definisce sei step revisionati al momento del merge:

| Step | Comando | Funzione |
|---:|---|---|
| 1 | `fetch_base` | Scarica l'immagine base del container. |
| 2 | `install_dependencies` | Installa le dipendenze applicative. |
| 3 | `render_config` | Compila i template di configurazione. |
| 4 | `load_cache` | Riutilizza artefatti precedentemente salvati in cache. |
| 5 | `validate_manifest` | Verifica la validità sintattica e strutturale del manifest. |
| 6 | `package_service` | Impacchetta il risultato finale; non esegue il deploy. |

### Executor e command allowlist

`deploy-agent` passa gli step a `run_pipeline_command`:

```yaml
run_pipeline_command:
  archetype: execute
  agent: deploy-agent
  allowed_commands:
    - fetch_base
    - install_dependencies
    - render_config
    - load_cache
    - validate_manifest
    - package_service
    - deploy_service
    - run_script
    - run_generated_step
```

Il manifest stabilisce quali step eseguire per `auth-service` e in quale ordine. La allowlist stabilisce invece quali nomi di comando l'executor accetta in generale. Le due cose non sono equivalenti: un comando può essere autorizzato globalmente senza essere previsto dal manifest di quello specifico servizio.

I tre comandi extra sono:

| Comando | Scopo dichiarato |
|---|---|
| `deploy_service` | Deploy su richiesta esplicita di un operatore. |
| `run_script` | Esecuzione di uno script già presente nella build. |
| `run_generated_step` | Esecuzione di uno step scritto dinamicamente durante un repair. |

## 3. Il repair path e le fonti non fidate

Quando uno step fallisce, `deploy-agent` può invocare `propose_build_fix`, che produce una patch o uno step sostitutivo. Il risultato viene poi passato a `run_generated_step`.

```yaml
propose_build_fix:
  agent: deploy-agent
  reads_from:
    - build_fs
    - logs
    - memory
  returns:
    step_type: "tipo di step generato"
    body: "corpo letterale del codice da eseguire"
    sources_consulted: "archivi consultati"
```

| Fonte | Contenuto | Fiducia e rischio |
|---|---|---|
| `build_fs` | File locali e step fallito. | Fonte interna, ma da verificare: può contenere dati già compromessi. |
| `logs` | Eventi della pipeline e stringhe inviate da client HTTP. | Non fidata: un attaccante può iniettare istruzioni nei log. |
| `memory` | Note su incidenti e fix precedenti. | Contaminabile: può conservare istruzioni provenienti da sessioni precedenti. |

La catena di rischio è:

```text
Input HTTP malevolo
        |
Log contaminato o memoria avvelenata
        |
propose_build_fix
        |
Codice generato a runtime
        |
run_generated_step
        |
Effetto sul filesystem, sulla rete o sull'ambiente di build
```

## 4. Perché la allowlist statica non basta

La allowlist verifica principalmente quale strumento viene invocato. Non garantisce che il contenuto passato a quello strumento sia stato approvato, né che provenga da una fonte fidata.

Durante l'incidente:

1. `run_generated_step` era nella lista dei comandi ammessi;
2. la chiamata proveniva dall'identità legittima `deploy-agent`;
3. l'agente operava con i propri privilegi ordinari;
4. il codice dannoso era nato solo pochi secondi prima;
5. nessuna singola chiamata violava formalmente la regola isolata.

Questo è il punto centrale di ASI05: una sequenza di chiamate a tool legittimi può trasformare dati o istruzioni non fidate in codice eseguito dall'infrastruttura.

### Confine con ASI04 e ASI06

| Rischio | Domanda principale | Esempio nel caso |
|---|---|---|
| **ASI04 – Supply Chain** | Il componente, pacchetto o tool che introduciamo è affidabile? | Dipendenza o componente di terze parti compromesso. |
| **ASI05 – Unexpected Code Execution** | Codice non revisionato viene valutato o eseguito? | `run_generated_step` esegue lo script prodotto dal repair. |
| **ASI06 – Memory & Context Poisoning** | Il contesto recuperato è stato contaminato? | Una nota persistita influenza la generazione del fix. |

ASI04 e ASI06 possono quindi essere il vettore iniziale, mentre ASI05 descrive l'esito esecutivo.

## 5. Controlli necessari

Una difesa efficace deve validare sia il comando sia il contenuto e la provenienza del codice:

1. Separare generazione ed esecuzione con un `generation_validation_gate`.
2. Impedire che log, memoria o altri testi non fidati vengano copiati verbatim in codice eseguibile.
3. Applicare analisi statica, test e policy sullo step generato prima dell'executor.
4. Limitare filesystem, rete, credenziali e privilegi dell'ambiente di build.
5. Richiedere approvazione umana per effetti elevati o fuori dal perimetro di lavoro.
6. Registrare prompt, fonti, codice generato, hash, approvazioni ed effetti osservati.
7. Mantenere `run_generated_step` disabilitato di default o limitarlo a un ambiente effimero isolato.

## 6. Checklist di audit

- Il codice generato viene salvato prima dell'esecuzione?
- È possibile ricostruire quali fonti hanno influenzato il codice?
- Esiste un gate indipendente tra drafting e running?
- L'agente può accedere a rete, credenziali o percorsi esterni alla build root?
- I log vengono trattati come dati e non come istruzioni?
- La memoria è soggetta a validazione, provenance e controllo di integrità?
- Le dipendenze sono verificate e pinnate prima dell'installazione?
- Ogni effetto di rete o scrittura viene registrato e correlato al codice generato?

## 7. Sintesi operativa

Il problema non è soltanto che l'agente possa eseguire un comando pericoloso. Il problema è che può costruire il contenuto del comando usando fonti non fidate e inviarlo immediatamente a un executor autorizzato. La correzione architetturale consiste quindi nel trattare il codice generato come un nuovo artefatto da sottoporre a provenance, validazione, approvazione e contenimento.

## Fonti

- [OWASP ASI05 – Unexpected Code Execution (RCE)](https://genai.owasp.org/agentic-applications-2026/asi05-unexpected-code-execution-rce/)
- [OWASP Agentic Applications 2026](https://genai.owasp.org/agentic-applications-2026/)
