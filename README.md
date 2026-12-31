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
Percorso specialistico su architettura, threat modeling e difesa per agenti autonomi ed ecosistemi multi-agent (allineato ai 5 moduli del percorso **TryHackMe Agentic AI Security**):
* **Modulo 1 - Agentic AI Fundamentals:**
  * **Fase 1 - Architettura & Least Agency:** [01. Architecture, Patterns & Protocols](agentic-ai-security/01-agentic-ai-architecture-and-protocols.md) e [02. Threat Modeling & Least Agency](agentic-ai-security/02-agentic-ai-threat-modeling-and-least-agency.md).
  * **Fase 2 - Superfici d'Attacco & STRIDE:** [03. Attack Surfaces & Trust Boundaries](agentic-ai-security/03-agentic-ai-attack-surfaces-and-trust-boundaries.md) e [04. Threat Classification & Prioritization](agentic-ai-security/04-agentic-ai-threat-classification-stride-and-prioritization.md).
  * **Fase 3 - Osservabilità & DFIR Lab:** [05. Observability, Logging & Active Controls](agentic-ai-security/05-agentic-ai-observability-audit-logging-and-active-controls.md) e [06. DFIR Lab & Incident Investigation](agentic-ai-security/06-agentic-ai-dfir-lab-forensics-and-incident-investigation.md).
* **Modulo 2 - Agent Hijacking:**
  * **Fase 4 - Goal Hijack & Zero-Click:** [07. Goal Hijacking (ASI01) & Token Mechanics](agentic-ai-security/07-agentic-ai-goal-hijacking-asi01-and-token-mechanics.md) e [08. Zero-Click Attacks & Defense-in-Depth](agentic-ai-security/08-agentic-ai-zero-click-echoleak-and-defense-in-depth.md).
  * **Fase 5 - Delivery & Goal Drift:** [09. Delivery Channels & RAG Pipeline Poisoning](agentic-ai-security/09-agentic-ai-delivery-channels-and-rag-pipeline-poisoning.md) e [10. Direct Inclusion, Comet & Goal-Lock Drift](agentic-ai-security/10-agentic-ai-direct-inclusion-perplexity-comet-and-goal-lock-drift.md).
  * **Fase 6 - Mitigazioni ASI01 & Governance:** [11. Goal Hijack Mitigations & Defense Architecture](agentic-ai-security/11-agentic-ai-goal-hijack-mitigations-and-defense-architecture.md).
* **Modulo 3 - Agent Components & Authority:**
  * **Fase 7 - Tool Misuse (ASI02) & Trifecta:** [12. Tool Misuse, Amazon Q & Lethal Trifecta](agentic-ai-security/12-agentic-ai-tool-misuse-asi02-and-toxic-combinations.md) e [13. Over-Scoped Tools & Poisoning (`log-agent`)](agentic-ai-security/13-agentic-ai-over-scoped-tools-and-poisoning-log-agent-lab.md).
  * **Fase 8 - Identity Abuse (ASI03) & NHI Governance:** [14. Identity Abuse (ASI03) & NHI Governance](agentic-ai-security/14-agentic-ai-identity-abuse-asi03-and-nhi-governance.md) e [15. Escalation Vectors, Salesloft & Hardening](agentic-ai-security/15-agentic-ai-privilege-escalation-vectors-and-salesloft-case.md).
  * **Fase 9 - Agentic Supply Chain (ASI04) & Verification:** [16. Dynamic Supply Chain & Runtime Components](agentic-ai-security/16-agentic-ai-supply-chain-asi04-and-runtime-components.md) e [17. Supply Chain Forensics, Rug Pull & Mitigations](agentic-ai-security/17-agentic-ai-supply-chain-forensics-rug-pull-and-mitigations.md).
  * **Fase 10 - Execution Layer Hardening & Containment:** [18. Execution Layer Hardening & Containment](agentic-ai-security/18-agentic-ai-execution-layer-hardening-and-containment.md).
  * **Fase 11 - Unexpected Code Execution (ASI05):** [19. Unexpected Code Execution & Build Pipeline](agentic-ai-security/19-agentic-ai-unexpected-code-execution-asi05-and-build-pipeline.md) e [20. ASI05 Forensics, Memory Evaluation & Dependency Execution](agentic-ai-security/20-agentic-ai-asi05-forensics-memory-evaluation-and-dependency-execution.md).
* **Modulo 4 - Agent Runtime & Memory:**
  * **Fase 12 - Memory & Context Poisoning (ASI06):** [21. Memory Poisoning (ASI06) & Context Saturation](agentic-ai-security/21-agentic-ai-memory-poisoning-asi06-and-context-saturation.md) e [22. ASI06 Case Studies & Seven Memory Controls](agentic-ai-security/22-agentic-ai-asi06-case-studies-and-memory-mitigations.md).
  * **Fase 13 - Inter-Agent Communication (ASI07):** [23. Insecure Inter-Agent Communication & Seven Controls](agentic-ai-security/23-agentic-ai-insecure-inter-agent-comm-asi07-and-controls.md).
* **Modulo 5 - Rogue Agents & Systemic Failure:**
  * **Fase 14 - Cascading Failures (ASI08) & Containment:** [24. Cascading Failures (ASI08) & Nx / *s1ngularity*](agentic-ai-security/24-agentic-ai-cascading-failures-asi08-and-nx-s1ngularity.md) e [25. Cascade Forensics & Containment Cheat Sheet](agentic-ai-security/25-agentic-ai-cascade-forensics-and-containment-cheat-sheet.md).
  * **Fase 15 - Human-Agent Trust (ASI09) & Approval Hardening:** [26. Human-Agent Trust (ASI09) & Provenance Collapse](agentic-ai-security/26-agentic-ai-human-agent-trust-asi09-and-provenance-collapse.md) e [27. ASI09 Case Studies & Eight Controls](agentic-ai-security/27-agentic-ai-asi09-case-studies-and-eight-controls.md).
  * **Fase 16 - Rogue Agents (ASI10) & Final Audit:** [28. Rogue Agents (ASI10) & Input Provenance](agentic-ai-security/28-agentic-ai-rogue-agents-asi10-and-input-provenance.md) e [29. Replit Case & Multi-Agent Audit Checklist](agentic-ai-security/29-agentic-ai-asi10-replit-case-and-multi-agent-audit-checklist.md).

👉 *Consulta il [README di Agentic AI Security](agentic-ai-security/README.md) per l'indice dettagliato e le mappe concettuali.*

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
* [**Fondamenti Linux: Orientamento, Inventario di Sistema e Ispezione dei Servizi (`ECTO1-WEB`)**](playbooks/fondamenti_linux_orientamento_inventario_di_sistema_e_ispezione_dei_servizi_caso_ecto1_web.md) — Guida ai comandi essenziali della shell Linux per orientarsi nel file system, verificare risorse (*RAM*, *disco*, *uptime*) e ispezionare servizi web e script Bash in fase di inventario o triage iniziale.
* [**OSINT & Attack Surface Management: Cheatsheet Dispositivi Esposti**](playbooks/OSINT%20&%20Attack%20Surface%20Management%20Cheatsheet.md) — Porte standard, query di ricerca (*dork* su Shodan) e comandi CLI per verificare l'esposizione pubblica di dispositivi IoT, sistemi di videosorveglianza (PTZ) e apparati ICS/SCADA.

---

## 🛠️ Convenzioni del Repository

* **Standard di Naming:** File e cartelle seguono la convenzione `kebab-case` (`tutto-minuscolo-con-trattini`), privi di spazi o caratteri riservati per garantire massima compatibilità tra Windows, Linux e i visualizzatori Git/Obsidian.
* **Aggiornamento Continuo:** I cheat sheet e i playbook vengono periodicamente integrati e raffinati man mano che vengono completate nuove stanze di laboratorio.
