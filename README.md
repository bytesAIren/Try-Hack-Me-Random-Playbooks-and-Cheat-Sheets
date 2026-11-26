# 🛡️ TryHackMe & Red Teaming: Playbooks, Cheat Sheets & Notes

Archivio personale di appunti, metodologie operative e cheat sheet tecnici sviluppati durante le stanze di **TryHackMe**, lab di Penetration Testing e studi specialistici di **AI Security**.

---

## 🗂️ Struttura del Repository

Il repository è organizzato nelle seguenti aree specialistiche:

```text
.
├── 🤖 ai-security/          # Architetture neurali, ricognizione MLOps, Prompt Injection, Jailbreaking & Defenses
├── 🦾 agentic-ai-security/  # Sistemi autonomi, protocolli MCP/A2A, ReAct, Multi-Agent, Least Agency & Threat Modeling
├── 🌐 web-security/         # Vulnerabilità web applicative, standard OWASP ed exploit
├── 🧭 playbooks/            # Metodologie operative end-to-end (Recon, Foothold, PrivEsc)
└── 🚩 ctf-writeups/         # Walkthrough e soluzioni pratiche di stanze CTF e laboratori
```

---

## 📚 Moduli e Aree Tematiche

### 1. 🤖 [AI & LLM Security](ai-security/README.md)
Un percorso didattico e operativo completo suddiviso in 10 fasi logiche:
* **Fase 1 - Fondamenti:** [01. Neural Network Fundamentals](ai-security/01-neural-network-fundamentals.md) e [02. AI Security Fundamentals](ai-security/02-ai-security-fundamentals.md).
* **Fase 2 - MLOps Recon:** [03. Methodology & Frameworks](ai-security/03-ai-reconnaissance-methodology-frameworks.md) e [04. Technical Cheat Sheet](ai-security/04-ai-reconnaissance-cheat-sheet.md).
* **Fase 3 - Prompt Injection:** [05. Architecture & Vulnerabilities](ai-security/05-llm-architecture-and-prompt-injection-fundamentals.md) e [06. Advanced Techniques & Attack Vectors](ai-security/06-prompt-injection-techniques-and-attack-vectors.md).
* **Fase 4 - Jailbreaking:** [07. Safety Alignment & Foundations](ai-security/07-ai-safety-alignment-and-jailbreaking-foundations.md) e [08. Techniques & Conversational Erosion](ai-security/08-jailbreaking-techniques-and-conversational-erosion.md).
* **Fase 5 - Defense-in-Depth:** [09. Defense Strategies & System Prompt Hardening](ai-security/09-llm-defense-strategies-and-system-prompt-hardening.md) e [10. Guardrails & Deployment Controls](ai-security/10-ai-guardrails-and-deployment-controls.md).
* **Fase 6 - Supply Chain Security:** [11. Fundamentals & Risk Profiles](ai-security/11-ai-supply-chain-fundamentals-and-risk-profiles.md) e [12. Attack Surface & Real-World Incidents](ai-security/12-ai-supply-chain-attack-surface-and-real-world-incidents.md).
* **Fase 7 - Supply Chain estesa:** [13. Teoria & Threat Surface](ai-security/13-ai-supply-chain-theory-and-threat-surface.md), [14. Attacchi & Incident Response](ai-security/14-ai-supply-chain-attacks-and-incidents.md) e [15. Forensics & Labs](ai-security/15-ai-supply-chain-forensics-and-labs.md).
* **Fase 8 - Model Assurance & Hosted AI:** [16. Serialization, Scanning & Keras Forensics](ai-security/16-ai-model-serialization-scanning-and-keras-forensics.md), [17. Integrity, Dependencies & SBOM](ai-security/17-ai-model-integrity-dependency-and-sbom-governance.md) e [18. Hosted API Governance](ai-security/18-hosted-ai-api-governance-and-prompt-security.md).
* **Fase 9 - RAG Security:** [19. RAG Architecture, Poisoning & Retrieval Threats](ai-security/19-rag-architecture-poisoning-and-retrieval-threats.md) e [20. RAG Defense, Detection & Governance](ai-security/20-rag-defense-poisoning-detection-and-governance.md).
* **Fase 10 - RAG Confidentiality & Access Control:** [21. Retrieval Security Boundaries](ai-security/21-rag-retrieval-security-boundaries-and-vector-privacy.md), [22. Sensitive Information Disclosure](ai-security/22-rag-sensitive-information-disclosure-and-retrieval-abuse.md) e [23. Defense & Governance Playbook](ai-security/23-rag-disclosure-defense-and-governance-playbook.md).

👉 *Consulta il [README di AI Security](ai-security/README.md) per l'indice dettagliato e le mappe concettuali.*

---

### 2. 🦾 [Agentic AI Security](agentic-ai-security/README.md)
Percorso specialistico focalizzato sull'architettura, sul threat modeling e sulle tecniche di difesa per sistemi ad agenti autonomi ed ecosistemi multi-agent (allineato ai 5 moduli del percorso **TryHackMe Agentic AI Security**):
* **Modulo 1 - Agentic AI Fundamentals:**
  * [01. Architecture, Patterns & Protocols](agentic-ai-security/01-agentic-ai-architecture-and-protocols.md) — The Agentic Loop, ciclo ReAct e grounding, anatomia JSON dei Tool, progettazione ACI (*Agent-Computer Interface*), topologia *Orchestrator-Workers* (tool wrapping/handoffs) e protocolli standard esterni (**MCP** per tool/risorse e **A2A** per la delega inter-agente).
  * [02. Threat Modeling & Least Agency](agentic-ai-security/02-agentic-ai-threat-modeling-and-least-agency.md) — Escalation della superficie d'attacco, principio di **Least Agency** (OWASP LLM06), governance IAM con i 4 pilastri pratici (*Time-Boxed, One Credential, Tool-Bound, Tracked Inheritance*), matrice dei vettori d'attacco e standard OWASP ASI01/ASI04.
  * [03. Attack Surfaces & Trust Boundaries](agentic-ai-security/03-agentic-ai-attack-surfaces-and-trust-boundaries.md) — Metodologia di threat modelling agentico, caso studio TryTrainMe e blast radii, i 4 pilastri (Assets, Components, Data Flows, Trust Boundaries), la transizione *From Influence to Authority* e la catena di propagazione sistemica.
  * [04. Threat Classification & Prioritization](agentic-ai-security/04-agentic-ai-threat-classification-stride-and-prioritization.md) — Mappatura STRIDE per sistemi autonomi, OWASP Agentic Threats su 7 aree, correlazione OWASP Top 10 (ASI01–ASI10), scenario pratico di manipolazione dei ticket, i 5 fattori di prioritizzazione e template per *Security Finding* azionabili.
  * [05. Observability, Logging & Active Controls](agentic-ai-security/05-agentic-ai-observability-audit-logging-and-active-controls.md) — Il framework "Four Stages, Four Records" (caso Replit), Inspector vs Audit Log immutabili, identità di servizio (`identity=`), controlli attivi a runtime (Guardrail, Checkpoint HITL, Kill Switch out-of-band), baselining, drift detection, regole SIEM e checklist di platform readiness.
  * [06. DFIR Lab & Incident Investigation](agentic-ai-security/06-agentic-ai-dfir-lab-forensics-and-incident-investigation.md) — Walkthrough forense pratico (TryTrainMe), profilazione baseline ordinaria, procedura di triangolazione delle autorizzazioni (caso `S-40122`), investigazione di Shared Memory Poisoning, analisi forense dell'incidente `S-40126` (esfiltrazione `log-agent`, parameter drift, missing records) e Incident Report esecutivo.
* **Modulo 2 - Agent Hijacking:**
  * [07. Goal Hijacking (ASI01) & Token Mechanics](agentic-ai-security/07-agentic-ai-goal-hijacking-asi01-and-token-mechanics.md) — Vulnerabilità OWASP ASI01, causa radice (*data vs instructions*), i 5 vettori di manipolazione, confronto LLM01 vs ASI01, sequenza lineare dei token nei transformer, ruoli come abitudini probabilistiche e persistenza del goal nell'Agentic Loop.
  * [08. Zero-Click Attacks & Defense-in-Depth](agentic-ai-security/08-agentic-ai-zero-click-echoleak-and-defense-in-depth.md) — Attacchi Zero-Click negli agenti AI (precedenti FORCEDENTRY e WhatsApp VoIP), caso studio EchoLeak (`CVE-2025-32711`) su Microsoft 365 Copilot, evasione del classificatore XPIA, le 9 mitigazioni OWASP per ASI01 e architettura Defense-in-Depth a 4 livelli.
* **Moduli 3-5 (In evoluzione):**
  * *Modulo 3:* Agent Components & Authority (IAM abuse & tool authority).
  * *Modulo 4:* Agent Runtime & Memory (Memory poisoning & comms bus).
  * *Modulo 5:* Rogue Agents & Systemic Failure (Containment & cascading response).

👉 *Consulta il [README di Agentic AI Security](agentic-ai-security/README.md) per l'indice ragionato e la roadmap completa.*

---

### 3. 🚩 [CTF & Lab Writeups](ctf-writeups/README.md)
Walkthrough operativi e risoluzioni pratiche di sfide TryHackMe:
* 🤖 **AI Security:** [**Escaping the Matrix**](ctf-writeups/ai-security/escaping-the-matrix.md) — Prompt Injection, evasione dal rinforzo del rifiuto (*In-Context Refusal Reinforcement*), ricognizione dei vincoli del database e bypass semantico per estrarre tutte le flag (`THM{...}`).

---

### 4. 🌐 [Web Application Security](web-security/)
Appunti e prontuari sulle vulnerabilità applicative web e standard OWASP Top 10:
* [**Application Design Flaws**](web-security/application-design-flaws.md) — Flaws di architettura, verbose errors, hidden API e misconfigurazioni.
* [**SSTI - Object Traversal & Introspection Cheat Sheet**](web-security/ssti-object-traversal.md) — Server-Side Template Injection, introspezione di oggetti e catene di exploit.

---

### 5. 🧭 [Operator's Playbooks](playbooks/)
Linee guida metodologiche end-to-end per attività di red teaming e lab:
* [**The Operator's Playbook**](playbooks/the-operators-playbook.md) — Dalla ricognizione di rete e scansione delle porte, al foothold iniziale, fino all'escalation dei privilegi (PrivEsc) e post-exploitation.

---

## 🛠️ Convenzioni del Repository

* **Standard di Naming:** File e cartelle seguono la convenzione `kebab-case` (`tutto-minuscolo-con-trattini`), privi di spazi o caratteri riservati per garantire massima compatibilità tra Windows, Linux e i visualizzatori Git/Obsidian.
* **Aggiornamento Continuo:** I cheat sheet e i playbook vengono periodicamente integrati e raffinati man mano che vengono completate nuove stanze di laboratorio.
