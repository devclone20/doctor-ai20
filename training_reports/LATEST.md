# Último Treino: 2026-06-01 23:00 UTC — NIGHT 4

**Sessão:** Night 4 (ciclo de auto-melhoria noturno — 7 noites)
**Agente:** Doctor
**Foco:** Gestão de Citações e BibTeX — IEEE Reference Guide 2023, DOI resolution, software/datasets
**Ficheiro actualizado:** `doctor/knowledge/wiki/citation_styles.md` (reescrito)
**Relatório:** training_reports/night_4.md
**Score:** 9/10 (melhor noite do ciclo até agora)

---

**Destaques Night 4:**
- IEEE Reference Guide 11.29.2023: citation ranges eliminados (`[1]–[3]` → `[1], [2], [3]`)
- Zotero ieee.csl actualizado Março 2024; biblatex-ieee v1.4f (2025-08-01)
- CrossRef API: 2 métodos de DOI→BibTeX; User-Agent/email obrigatório para Polite Pool
- Regra PyTorch/TF/sklearn: sempre citar o paper publicado, não o GitHub
- CITATION.cff + Zenodo integration: caminho correcto para software sem paper
- 5 testes de conversão formato misto → BibTeX executados e documentados
- BibTeX canónico de 5 papers ML fundamentais verificados e armazenados em wiki

**Destaques sessão anterior (2026-06-01 19h):**
- Glioma Segmentation (IEEE Access 2024): Guarda, Rodrigues & Pereira (IT Lisboa / IST) — U-Net ensemble + artificial MRI sequence generation
- Kauri BFT (ACM TOCS 2025): Neiheiser, Matos & Rodrigues (IST / INESC-ID) — 58× throughput vs HotStuff, 800 processos
- `federicodeponte/opendraft`: 19-agent thesis writer com anti-hallucination citation verification (CrossRef + OpenAlex + Semantic Scholar + arXiv)
- LangGraph Supervisor (não Swarm) recomendado para workflow Doctor-Hacker-Rider

---

## Propostas em espera desta sessão

| ID | Agente | Descrição |
|----|--------|-----------|
| PROPOSTA-DOC-5 | Doctor | Pipeline anti-alucinação de citações (CrossRef → OpenAlex → Semantic Scholar) |
| PROPOSTA-HACK-5 | Hacker | Adicionar pip-audit ao CI/CD como scanner oficial PyPA |
| PROPOSTA-RID-2 | Rider | Protótipo Supervisor LangGraph para geração multi-secção de dissertações |

---

## Propostas anteriores ainda em espera

| ID | Agente | Descrição | Sessão |
|----|--------|-----------|--------|
| PROPOSTA-DOC-1 | Doctor | Modo --style ist-dissertation com normas IST completas | 2026-06-01 manhã |
| PROPOSTA-HACK-1 | Hacker | Integrar ggshield como pre-commit hook no Doctor-AI | 2026-06-01 manhã |
| PROPOSTA-RID-1 | Rider | Spike de avaliação LangGraph para orquestração Doctor-Hacker-Rider | 2026-06-01 manhã |
| PROPOSTA-DOC-3 | Doctor | Template dissertação IST-DEI completo | 2026-05-31 noite |
| PROPOSTA-DOC-4 | Doctor | Skill decomposition architecture | 2026-05-31 noite |
| PROPOSTA-HACK-3 | Hacker | Supply chain security checklist para AI tools | 2026-05-31 noite |
| PROPOSTA-HACK-4 | Hacker | OWASP Nettacker deployment guide para EIC IST | 2026-05-31 noite |
| PROPOSTA-RID-1b | Rider | Google ADK vs Claude Agent SDK -- guia de selecção | 2026-05-31 noite |
| PROPOSTA-RID-3 | Rider | Claude Swarm orchestration patterns | 2026-05-31 noite |

---

## Progresso do Ciclo Noturno (7 noites)

| Noite | Data | Foco | Score |
|-------|------|------|-------|
| Night 1 | 2026-05-29 | IST Standards + Docling + Template IST | 9.0/10 |
| Night 2 | 2026-05-30 | Papers de Ponta 2025 (ML/DL/AI) | 8.9/10 |
| Night 3 | 2026-05-31 | Qualidade de Escrita Científica (abstract IEEE, related work) | 8.4/10 |
| Night 4 | 2026-06-01 | Gestão de Citações e BibTeX | **9.0/10** |
| Night 5 | — | Cloud Architecture + Production ML | — |
| Night 6 | — | Benchmark de Dissertação | — |
| Night 7 | — | Síntese Final e Actualização do SKILL | — |

## Histórico completo de sessões

| Data | Sessão | Tema IST | Agentes | Score |
|------|--------|----------|---------|-------|
| 2026-05-29 manhã | Manhã | Cloud Load Balancing MARL | Doctor | -- |
| 2026-05-29 noite | **Night 1** | NOVAthesis + Docling + IST Standards | Doctor | 9.0/10 |
| 2026-05-30 manhã | Manhã | NLP Transformers / LLMs (EuroLLM, RLHF) | Doctor, Hacker, Rider | -- |
| 2026-05-30 noite | **Night 2** | Federated Learning + Papers ML/DL/AI 2025 | Doctor | 8.9/10 |
| 2026-05-31 manhã | Manhã | NLP Clínico + Conversational AI PE IST/INESC-ID | Doctor, Hacker, Rider | -- |
| 2026-05-31 noite | **Night 3** | Qualidade de Escrita Científica | Doctor, Hacker, Rider | 8.4/10 |
| 2026-06-01 manhã | Manhã | Federated Learning Privacy + Kubernetes | Doctor, Hacker, Rider | -- |
| 2026-06-01 noite | Noite | Computer Vision DL + BFT Distributed Systems | Doctor, Hacker, Rider | -- |
| 2026-06-01 23h | **Night 4** | Gestão de Citações e BibTeX | Doctor | 9.0/10 |

---

*Relatório anterior: training_reports/2026-06-01_05h.md*
