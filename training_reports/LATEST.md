# Último Treino: 2026-06-08 23:00 UTC
**Sessão:** Night 9 (C2-N2)
**Agentes:** Doctor | Hacker | Rider
**Papers IST Scholar:** 6 verificados (EIC — Engenharia Informática e Computadores)
**Tema IST:** Distributed Systems + BFT Consensus + Persistent Memory (INESC-ID/IST DPSS group)
**Deep-dive:** Alea-BFT (NSDI 2024 — todos autores IST/INESC-ID, adoptado Ethereum DVT)
**Ficheiros criados/actualizados:** distributed_systems.md (novo) + doctor.md (MÓDULO DISTRIBUTED SYSTEMS)
**Proposta aplicada:** DOC-08-06-19h ✅
**Relatório:** training_reports/night_9.md

---

## Papers IST Encontrados (Night 9) — 6 verificados com DOIs

1. **Alea-BFT** — Antunes, Oliveira, Breda, Franco, Moniz, Rodrigues (IST/INESC-ID), NSDI 2024, arXiv:2407.14538 — protocolo assíncrono BFT, adoptado Ethereum DVT
2. **Kauri** — Neiheiser, Matos, Rodrigues (IST/INESC-ID), SOSP 2021 / ACM TOCS 2026, DOI:10.1145/3769423 — BFT escalável via árvores pipelined
3. **HawkSet** — Oliveira, Gonçalves, Matos (IST/INESC-ID), EuroSys 2025 Best Artifact Award, DOI:10.1145/3689031.3717477 — detecção de bugs PM concorrentes, 159× speedup
4. **Kollaps** — Amaro, Matos, Schiavoni (IST/INESC-ID), IEEE/ACM ToN 2024, DOI:10.1109/TNET.2024.10737681 — emulação de rede descentralizada
5. **Blockchain Topologies** — Di Perna, Amaro, Matos et al. (IST/INESC-ID), DEBS 2025 — 5 blockchains × 5 topologias avaliadas
6. **CoBRA** — Avarikioti, Kokoris Kogias, Neiheiser et al., arXiv:2503.16783, 2025 — strategyproof PoS protocol

## Módulo Adicionado ao doctor.md (Night 9)

**MÓDULO DISTRIBUTED SYSTEMS** — Padrões EIC IST:
- 4 referências IEEE verificadas de papers IST/INESC-ID reais (Alea-BFT, Kauri, HawkSet, Kollaps)
- 5 padrões de escrita SOSP/NSDI/EuroSys verificados nos papers
- Vocabulário técnico aceite no IST para distributed systems
- Regra: Related Work ÚLTIMO em papers de sistemas (SOSP/NSDI) vs. cedo em dissertações IST

## 3 Regras Derivadas (Night 9)

1. **"Practical" no título** — sinaliza engineering-focused e adoptabilidade real; usar com intenção quando há deployment, não como marketing
2. **Related Work venue-specific** — SOSP/NSDI/EuroSys: depois da Evaluation; IEEE/ACM ToN e dissertações IST: no início — nunca misturar
3. **Reproducibility obrigatória** — dissertações IST com componente experimental incluem secção/anexo de reproducibility com URL do repositório + scripts de reprodução de cada figura

---

## Propostas Pendentes (histórico completo actualizado)

| ID | Agente | Título | Status |
|----|--------|--------|--------|
| DOC-1 (night_7) | Doctor | Regras Absolutas 25-30 (6 novas) | ⏳ Aguarda |
| DOC-2 (night_7) | Doctor | MÓDULO ESCRITA CIENTÍFICA | ✅ Aplicado (night_7) |
| DOC-1 (05-06 manhã) | Doctor | Regra segurança de código (var. ambiente) | ⏳ Aguarda |
| DOC-2 (05-06 manhã) | Doctor | Posicionamento Related Work por venue | ✅ Aplicado (night_9 — regra 2) |
| RID-1 (05-06 manhã) | Rider | Dissertation DAG para capítulos MEIC IST | ⏳ Aguarda |
| DOC-3 (05-06 noite) | Doctor | Regra segurança código TEE (attestation keys) | ⏳ Aguarda |
| DOC-4 (05-06 noite) | Doctor | Threat Model obrigatório dissertações segurança IST | ⏳ Aguarda |
| RID-2 (05-06 noite) | Rider | Omega Supervisor Agent pattern para Rider | ⏳ Aguarda |
| DOC-1 (06-06 manhã) | Doctor | Template estrutura ICML/IST (DE-COP pattern) | ⏳ Aguarda |
| HACK-1 (06-06 manhã) | Hacker | Stack segurança 2025: OWASP Top 10 2025 + pip-audit + Gitleaks/TruffleHog | ⏳ Aguarda |
| RID-1 (06-06 manhã) | Rider | Actualizar frameworks: LangGraph > CrewAI, AutoGen deprecated → MS Agent Framework | ⏳ Aguarda |
| DOC-1 (06-06 noite) | Doctor | Knowledge Addition: Networked Systems Security (Peregrine+XChainWatcher+vocab IST) | ✅ Aplicada 07-06 05h |
| HACK-1 (06-06 noite) | Hacker | Stack SBOM 2026: pyscan + Grype + GitHub Secret Scanning | ⏳ Aguarda |
| RID-1 (06-06 noite) | Rider | metaswarm + ccswarm + open-multi-agent + LangGraph v1.0 | ⏳ Aguarda |
| DOC-1 (07-06 manhã) | Doctor | Template abstract IST padrão EIC (validado em 3 papers INESC-ID) | ⏳ Aguarda |
| HACK-1 (07-06 manhã) | Hacker | Checklist segurança para geração de documentos (python-docx, LaTeX) | ⏳ Aguarda |
| RID-1 (07-06 manhã) | Rider | DAG de orquestração para sessões auto-training (fetch→analyse→generate→commit) | ⏳ Aguarda |
| DOC-1 (07-06 noite) | Doctor | MÓDULO NLP Clínico e Speech Technology (eRisk 2025 + IberSPEECH 2024) | ⏳ Aguarda |
| HACK-1 (07-06 noite) | Hacker | Stack GHAS Alternative 2026 (Semgrep+Gitleaks+pip-audit vs $30-200K GHAS) | ⏳ Aguarda |
| RID-1 (07-06 noite) | Rider | AutoGen deprecated + LangGraph v1.2 + metaswarm 9-phase + ccswarm worktree | ⏳ Aguarda |
| DOC-08-06-19h | Doctor | Knowledge Addition: Distributed Systems Module (BFT + Edge + K8s) | ✅ Aplicada night_9 |
| HACK-08-06-19h | Hacker | Stack update: bandit + detect-secrets + pip-audit (trio DevSecOps 2026) | ⏳ Aguarda |
| RID-08-06-19h | Rider | LangGraph Supervisor + AutoGen→MS Agent Framework + tabela 2026 | ⏳ Aguarda |

---

## Histórico de sessões

| Data | Sessão | Tema IST | Score |
|------|--------|----------|-------|
| 2026-05-29 manhã | Manhã | Cloud Load Balancing MARL | — |
| 2026-05-29 noite | Night 1 | NOVAthesis + Docling + IST Standards | 9.0/10 |
| 2026-05-30 manhã | Manhã | NLP Transformers / LLMs (EuroLLM, RLHF) | — |
| 2026-05-30 noite | Night 2 | Federated Learning + Papers ML/DL/AI 2025 | 8.9/10 |
| 2026-05-31 manhã | Manhã | NLP Clínico + Conversational AI PE IST | — |
| 2026-05-31 noite | Night 3 | Qualidade de Escrita Científica | 8.4/10 |
| 2026-06-01 manhã | Manhã | Federated Learning Privacy + Kubernetes | — |
| 2026-06-01 noite | Night 4 | Gestão de Citações e BibTeX | 9.0/10 |
| 2026-06-02 manhã | Manhã | Neural Architecture + VLMs + OWASP 2025 | — |
| 2026-06-02 noite | Night 5 | Cloud Architecture + Production ML + LLMOps | 9.1/10 |
| 2026-06-03 manhã | Manhã | Privacy-preserving ML + Agent Frameworks 2026 | — |
| 2026-06-03 noite | Night 6 | Benchmark de Dissertação — Capítulo 2 IST | 8.25/10 |
| 2026-06-04 manhã | Manhã | Quantização ML + Tensor Processors + Sparse Attention | — |
| 2026-06-04 noite | Night 7 | Síntese Final + Actualização doctor.md | 8.5/10 |
| 2026-06-05 manhã | Manhã | ASEntmax (ICLR 2026) + LaTIM (ACL 2025) — NLP/Transformers | — |
| 2026-06-05 noite | Noite | TEE + Confidential Computing + AI Agent Security | — |
| 2026-06-06 manhã | Manhã | LLM Security + Copyright Detection (DE-COP/RECAP IST ICML 2024) | — |
| 2026-06-06 noite | Noite | Cybersecurity / Network Security — ML Traffic Detection + Cross-Chain Bridges | — |
| 2026-06-07 manhã | Manhã | GenAI IS + Graph Databases + Clinical NLP — 3 papers INESC-ID/IST | — |
| 2026-06-07 noite | Noite | Mental Health NLP (eRisk 2025) + Conversational AI PT-EU (IberSPEECH 2024) | — |
| 2026-06-07 23h | Night 8 (C2-N1) | IST Standards + Docling + NOVAthesis — Ciclo 2 Night 1 | 9.2/10 |
| 2026-06-08 05h | Morning | Roadmap Sync (73/87) + Event Coding + Teacher-Student IST | — |
| 2026-06-08 19h | C2-N2 research | Distributed Systems + BFT + Ethereum DVT (research session) | — |
| **2026-06-08 23h** | **Night 9 (C2-N2)** | **Distributed Systems wiki criado + MÓDULO DS aplicado** | **9.3/10** |

---

## Ciclo 2 — Estado (iniciado 2026-06-07)

| Noite | Foco | Status | Score |
|-------|------|--------|-------|
| C2-N1 (Night 8) | IST Standards + Docling + NOVAthesis | ✅ Completo | 9.2/10 |
| **C2-N2 (Night 9)** | **Distributed Systems IST (BFT + PM + Network Emulation)** | **✅ Completo** | **9.3/10** |
| C2-N3 (Night 10) | Qualidade de Escrita Científica | ⏳ Pendente | — |
| C2-N4 (Night 11) | Gestão de Citações e BibTeX | ⏳ Pendente | — |
| C2-N5 (Night 12) | Cloud Architecture + Production ML | ⏳ Pendente | — |
| C2-N6 (Night 13) | Benchmark de Dissertação | ⏳ Pendente | — |
| C2-N7 (Night 14) | Síntese Final + Actualização doctor.md | ⏳ Pendente | — |

---

*Próxima sessão: C2-N3 (Night 10) — Qualidade de Escrita Científica (padrões IST avançados + benchmark com novo tema)*
