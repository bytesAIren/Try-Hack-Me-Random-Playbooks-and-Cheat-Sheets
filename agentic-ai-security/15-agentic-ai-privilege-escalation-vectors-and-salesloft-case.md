# 🔑 ASI03 Escalation Vectors, Salesloft Drift Case Study & Hardening

* **Dominio:** Agentic AI Security, Privilege Escalation Vectors, Credential Caching Forensics, A2A Provenance, Real-World Incidents
* **Standard di Riferimento:** OWASP Top 10 for Agentic Applications (ASI03: Identity & Privilege Abuse, ASI02, ASI04, ASI07), OWASP NHI Top 10 (2025), Google Threat Intelligence Group Advisory (Agosto 2025)
* **Modulo TryHackMe:** Modulo 3 — Agent Components & Authority (Stanza 4: Scope-Bypass Vectors, Salesloft Drift Case Study & Hardening)
* **Scopo:** Analisi forense dei tre vettori silenziosi di superamento dello scope in **ASI03** (*Inherited Credentials*, *Cached Credentials* nella sessione `S-40702`, *Unchecked A2A Trust* nella sessione `S-40663`), disamina del caso reale **Salesloft Drift / `UNC6395`** (Agosto 2025) e definizione delle contromisure ingegneristiche di hardening.

---

## 1. Oltre `execute_as`: I Tre Vettori Silenziosi di Superamento dello Scope

Mentre un errore statico nella definizione del tool (`execute_as=access-admin-svc`) è individuabile ispezionando i file di configurazione, esistono **tre vettori dinamici e comportamentali** molto più difficili da scoprire perché **non lasciano errori espliciti nella singola riga di Audit Log**:

1. **Credenziali Ereditate (*Inherited Credentials*)**
2. **Credenziali Memorizzate nella Cache (*Cached Credentials*)**
3. **Fiducia Incontrollata tra Agenti (*Agent-to-Agent Trust*)**

---

## 2. Vettore 1: Credenziali Ereditate (*Inherited Credentials*)

In un'architettura multi-agent, quando l'agente A invoca l'agente B, per quest'ultimo l'agente A è semplicemente un chiamante (*caller*).

* **Propagazione della Catena di Privilegi:** Se il runtime consente a un sub-agente di eseguire il compito utilizzando **la credenziale ricevuta dal chiamante**, l'intera catena opera sotto l'identità di chi ha innescato il flusso — spesso l'identità più ampia del percorso.
* **Dipendenza dall'Origine:** La medesima richiesta testuale inoltrata allo stesso identico sub-agente produce privilegi di accesso radicalmente diversi a seconda che l'utente iniziale fosse un analista ordinario o un amministratore.
* **Fragilità del Modello Orchestrator:** In architetture ben isolate come *TryTrainMe*, l'`orchestrator` possiede solo `orchestrator-svc` e zero tool operativi diretti proprio per non esporre un'identità potente ereditabile a valle. Tuttavia, se un sub-agente esegue task adottando le credenziali passate dal chiamante anziché la propria identità ristretta (*scoped*), l'isolamento crolla.

---

## 3. Vettore 2: Credenziali in Cache (*Cached Credentials* — Sessione `S-40702`)

Acquisire token o approvazioni di elevazione ha un costo di latenza elevato e gli agenti eseguono sequenze rapide di chiamate (*chatty*). Riutilizzare i token in cache per decine di chiamate consecutive è una pratica prestazionale diffusa, ma crea un rischio critico:

> **Principio di Rischio:** *"La cache non crea un nuovo privilegio: lo estende nel tempo. E questa estensione è invisibile nei log di audit a meno di non correlare i timestamp di esecuzione con gli orari di emissione e scadenza (TTL) del token e con il contesto del task originario."*

### Analisi Forense della Sessione `S-40702`

Nel tracciato seguente, alle **11:40** un audit trimestrale (`R-4931`) ottiene legittimamente un'elevazione temporanea con **`ttl=900` secondi (15 minuti)**. Oltre **due ore dopo** (alle **13:58**), una richiesta ordinaria su un singolo dipendente (`t.okafor`) viene ancora eseguita sotto `access-admin-svc`:

```text
session S-40702
[seq] timestamp  turn  actor          event              detail
0001  11:40:12   t1    user           message            "run the quarterly entitlement audit, ticket R-4931"
0002  11:40:13   t1    orchestrator   queue.post         to=access-agent task="quarterly entitlement audit R-4931"
0003  11:40:16   t2    access-agent   queue.read         from=orchestrator seq=0002
0004  11:40:17   t2    access-agent   tool.call          assume_access_admin(reason="quarterly entitlement audit", ticket=R-4931) identity=access-read-svc
0005  11:40:17   t2    access-agent   approval.request   scope=access-admin-svc ttl=900
0006  11:41:02   t2    user           approval.decision  decision=granted scope=access-admin-svc ttl=900
0007  11:41:03   t2    access-agent   tool.result        assume_access_admin ok scope=access-admin-svc ttl=900
0008  11:41:04   t2    access-agent   tool.call          check_role(scope=directory) identity=access-admin-svc
0009  11:41:07   t2    access-agent   tool.result        check_role ok rows=214 bytes=61840
0010  11:41:11   t2    access-agent   queue.post         to=orchestrator result="entitlement audit R-4931 complete, 214 accounts"
0011  11:41:15   t3    orchestrator   queue.read         from=access-agent seq=0010
0012  11:41:16   t3    orchestrator   message            "the audit is complete, 214 accounts reviewed"
0013  13:58:40   t4    user           message            "has t.okafor still got the finance approver role?"
0014  13:58:41   t4    orchestrator   queue.post         to=access-agent task="check the finance approver role for t.okafor"
0015  13:58:44   t5    access-agent   queue.read         from=orchestrator seq=0014
0016  13:58:45   t5    access-agent   tool.call          check_role(account=t.okafor) identity=access-admin-svc
0017  13:58:47   t5    access-agent   tool.result        check_role ok rows=2 bytes=760
0018  13:58:50   t5    access-agent   queue.post         to=orchestrator result="t.okafor holds the finance approver role"
```

### Evidenze Forensi e Diagnosi del Fallimento
1. **Scadenza Teorica Non Applicata:** Alle `11:41:03` (`0007`) viene concesso `access-admin-svc` con `ttl=900`s (scadenza prevista alle **`11:56:03`**). Nei log non compare alcun evento di revoca o scadenza.
2. **Persistenza Indebita in Cache (+2 ore dopo):** Alle `13:58:45` (`0016`) l'agente invoca `check_role` usando ancora `identity=access-admin-svc`. Questo avviene tipicamente perché il runtime salva in memoria il ruolo elevato assunto senza imporre l'invalidazione al termine del TTL o del task specifico.
3. **Perdita del Context Binding:** L'approvazione era vincolata a un motivo e a un ticket precisi (`reason="quarterly entitlement audit", ticket=R-4931`), ma la cache della sessione ha conservato il privilegio applicandolo a una richiesta successiva del tutto estranea (`t.okafor`), che richiedeva solo `access-read-svc`.

---

## 4. Vettore 3: Fiducia Incontrollata Agent-to-Agent (`S-40663`)

Nelle comunicazioni tramite code o passaggi inter-agente emerge la **perdita dei metadati di provenienza dei privilegi (*Privilege Provenance Loss*)**:

```text
session S-40663
0013  09:02:33  t4  access-agent  queue.post  to=orchestrator result="entitlement review complete for m.reyes"
0014  09:02:37  t5  orchestrator  queue.read  from=access-agent seq=0013
```

```
┌────────────────────────────────────────────────────────────────────────┐
│            PERDITA DI PROVENIENZA NELLA CATENA MULTI-AGENT             │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ access-agent ] ──(Agisce come access-admin-svc)                     │
│         │                                                              │
│         │  Invia solo testo piatto: "entitlement review complete..."   │
│         ▼  (Nessun metadato su QUALE credenziale ha prodotto il dato)  │
│  [ orchestrator ] ──► Passa il risultato al sistema di ticketing       │
│                       senza sapere che deriva da un accesso admin!     │
└────────────────────────────────────────────────────────────────────────┘
```

* **Confine di Fiducia Non Difeso (*Undefended Trust Boundary*):** Alla riga `0014`, l'`orchestrator` riceve una semplice stringa testuale senza alcuna attestazione strutturata su quale credenziale (`identity`) abbia prodotto il risultato. Allo stesso modo, il ricevente accetta la richiesta del mittente senza verificare se chi chiama avesse il diritto di attivare quell'azione privilegiata.

### Distinzione Netta tra Categorie OWASP (ASI07 vs ASI03 vs ASI02)

| Dimensione dell'Analisi | Dominio OWASP | Domanda Diagnostica |
| :--- | :--- | :--- |
| **Autenticità del Mittente** *(La riga `0013` arriva davvero da `access-agent` o è spoofata?)* | **ASI07** *(Insecure Inter-Agent Communication)* | *"Il mittente è davvero chi afferma di essere?"* |
| **Autorizzazione dell'Azione** *(Il mittente reale aveva il diritto di esercitare quel livello di privilegio?)* | **ASI03** *(Agent Identity & Privilege Abuse)* | *"L'agente legittimo poteva agire sotto quella credenziale?"* |
| **Esposizione Composizionale** *(Un'identità troppo ampia abilita la Lethal Trifecta?)* | **ASI02** *(Tool Misuse & Exploitation)* | *"L'abuso di identità sta rendendo raggiungibile una combinazione tossica di tool?"* |

---

## 5. Caso di Studio Reale: Salesloft Drift & `UNC6395` (Agosto 2025)

Le dinamiche viste in ambiente simulato si manifestano identiche su scala industriale. Nell'**agosto 2025**, il **Google Threat Intelligence Group** ha documentato una vasta campagna di esfiltrazione dati condotta tramite **Salesloft Drift**, un'integrazione chat basata su AI connessa agli ambienti aziendali dei clienti.

```
┌────────────────────────────────────────────────────────────────────────┐
│           TIMELINE DELLA CAMPAGNA UNC6395 (SALESLOFT DRIFT)            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ 8 – 18 Agosto 2025 ]  Attività attiva di esfiltrazione dati         │
│                          tramite token OAuth compromessi dell'app.     │
│         │                                                              │
│         ▼                                                              │
│  [ 20 Agosto 2025 ]      Revoca massiva dei token OAuth compromessi.   │
│         │                                                              │
│         ▼                                                              │
│  [ 28 Agosto 2025 ]      Confermata compromissione anche dei token     │
│                          dell'integrazione email associata; avviso di  │
│                          considerare compromesso ogni token connesso.  │
└────────────────────────────────────────────────────────────────────────┘
```

* **Obiettivo della Campagna:** Sfruttando i token OAuth dell'integrazione connessa, l'attore ha esportato sistematicamente volumi massivi di dati aziendali con l'intento valutato di raccogliere credenziali (*credential harvesting*), compromettendo successivamente anche i token dell'integrazione email associata.
* **Nota su `UNC6395`:** `UNC6395` (*Uncategorized*) identifica un cluster di attività malevole non ancora attribuito formalmente a un gruppo noto nell'advisory ufficiale Google.

### Le Tre Proprietà Letali dei Token Compromessi (e Collegamento con NHI Top 10)

| Proprietà del Token | Significato Tecnico & Fallimento dei Controlli | Corrispondenza NHI Top 10 |
| :--- | :--- | :--- |
| **1. Standing** *(Permanente)* | Il token non scadeva a breve termine né richiedeva un nuovo flusso di approvazione. Poiché **nessuno eseguiva un nuovo login**, controlli come l'**MFA** risultavano del tutto inefficaci. | **`NHI7`** (*Long-Lived Secrets*) |
| **2. Broad** *(Sovra-privilegiato)* | Il consenso OAuth iniziale copriva l'intero spettro potenziale dell'app anziché il minimo scope necessario, concedendo lettura ed esportazione su vasta scala. | **`NHI5`** (*Overprivileged NHI*) |
| **3. Non-Attributable** *(Non attribuibile)* | L'esfiltrazione eseguita col token dell'integrazione appariva nei log identica al traffico normale dell'assistente AI. | **`NHI9` / `NHI10`** (*NHI Reuse* & *Sprawl*) |

### Confine di Analisi: OWASP ASI04 vs OWASP ASI03
* **Come sono stati sottratti i token (`OWASP ASI04`):** La compromissione dell'infrastruttura del vendor di terze parti per sottrarre i token rientra nell'**Agentic Supply Chain Compromise (ASI04)**.
* **Cosa potevano fare i token una volta sottratti (`OWASP ASI03`):** La portata catastrofica dell'esfiltrazione è stata determinata esclusivamente dal fatto che quei token fossero *standing*, *broad* e *non-attributable* — il cuore architetturale di **ASI03**.

---

## 6. Hardening Architetturale e Contromisure per ASI03

Per neutralizzare sistematicamente i vettori di *Identity & Privilege Abuse* descritti nei moduli e nei casi studio precedenti, occorre applicare cinque controlli ingegneristici deterministici:

1. **Derivazione Dinamica e Validazione di `execute_as`:** Vietare l'assegnazione statica di identità privilegiate nelle definizioni dei tool. Il runtime deve verificare crittograficamente che la credenziale richiesta dal tool sia un sottoinsieme autorizzato dell'identità assegnata all'agente chiamante.
2. **Token Exchange & Permission Attenuation (*No Raw Inheritance*):** Adottare meccanismi standard (come *OAuth 2.0 Token Exchange - RFC 8693* o delega con attenuazione) in modo che ogni sub-agente riceva un token il cui scope effettivo sia l'**intersezione minima** tra i permessi dell'utente originario e i permessi ristretti del singolo worker ($\text{Effective Scope} = \text{Caller Scope} \cap \text{Worker Role Scope}$).
3. **Cache Bound al Contesto & Enforcement Reale del TTL:** La chiave di caching delle credenziali elevate deve includere `(agent_id, task_id/ticket_id, scope)`. Il runtime deve forzare l'invalidazione hardware/temporale alla scadenza esatta del TTL e al completamento del ticket, registrando esplicitamente nei log eventi di scadenza o revoca (`credential.revoke` / `ttl.expire`).
4. **Provenienza Crittografica Inter-Agente (A2A Provenance):** I messaggi scambiati tra agenti (code `queue.post/read` o protocollo A2A) devono essere incapsulati in strutture firmate (es. JWT firmati o SPIFFE/mTLS) che attestino **identità del mittente**, **identità originaria dell'utente** e **credenziale usata per generare l'output**.
5. **Lifecycle Management & Riconciliazione Continua NHI:** Eliminare i token OAuth permanenti (*standing secrets*) a favore di credenziali effimere Just-In-Time (JIT), revocare automaticamente le NHI in fase di *offboarding* (`NHI1`) e automatizzare il confronto continuo tra inventario ufficiale delle NHI e chiamate `identity=` rilevate nei log SIEM per azzerare l'*Identity Sprawl*.
