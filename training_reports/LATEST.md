# Último Treino: 2026-06-02 23:00 UTC

**Sessão:** Night 5  
**Agente:** Doctor  
**Foco:** Cloud Architecture + Production ML — LLM Serving, MLOps/LLMOps, Arquitecturas de Referência 2025  
**Relatório completo:** training_reports/night_5.md

---

## Destaques desta sessão (Night 5)

### Papers verificados
- **vLLM / PagedAttention** (Kwon et al., SOSP 2023) — KV cache paging, 2-4x throughput vs. Orca. DOI: 10.1145/3600006.3613165
- **DistServe** (Zhong et al., OSDI 2024, arXiv:2401.09670) — Prefill-Decode Disaggregation; eliminação de P/D interference
- **Mooncake** (Qin et al., FAST 2025, arXiv:2407.00079) — **Best Paper Award** — KVCache-centric architecture; >100B tokens/dia produção
- **QuantSpec** (2025, arXiv:2502.10424) — Self-speculative decoding 4-bit KV cache, 2.5x speedup
- **RAGOps** (2025, arXiv:2506.03401) — Framework operacional para RAG pipelines

### Factos chave verificados
- **Kubernetes: 82%** de adoption para AI em produção (CNCF Annual Survey 2025)
- **llm-d** doado pela IBM à CNCF (2025): K8s-native distributed inference framework
- **Gartner:** ≥30% dos projectos GenAI abandonados após PoC; apenas 48% chegam a produção
- **P/D Disaggregation** é o padrão de 2025 para LLM serving de alta escala

### Arquitecturas documentadas
1. vLLM Production Stack (PagedAttention + prefix-aware routing)
2. Disaggregated P/D Inference (DistServe/Mooncake pattern)
3. Cloud-Native Inference (K8s + KServe + llm-d)
4. RAG Production Pipeline (Ingestion → VectorDB → LLM → RAGOps)
5. Data Lakehouse MLOps (Delta Lake → MLflow → Serving → Drift Monitor)

### Regras novas para o Doctor
- Em dissertações LLM: verificar TTFT P99, TPOT, throughput — se ausentes → ⚠️ Crítico
- Kubernetes é o default para >3 serviços ou >10k requests/hora
- KV cache management (hit rate, P/D disaggregation) são as perguntas certas para LLM serving

---

## Progresso do Ciclo Nocturno (7 noites)

| Noite | Data | Foco | Score |
|-------|------|------|-------|
| Night 1 | 2026-05-29 | IST Standards + Docling + Template IST | 9.0/10 |
| Night 2 | 2026-05-30 | Papers de Ponta 2025 (ML/DL/AI) | 8.9/10 |
| Night 3 | 2026-05-31 | Qualidade de Escrita Científica | 8.4/10 |
| Night 4 | 2026-06-01 | Gestão de Citações e BibTeX | 9.0/10 |
| Night 5 | 2026-06-02 | Cloud Architecture + Production ML + LLMOps | 9.1/10 |
| Night 6 | — | Benchmark de Dissertação (Cap. 2 IST, ~800 palavras) | — |
| Night 7 | — | Síntese Final e Actualização do SKILL | — |

---

## Histórico completo de sessões

| Data | Sessão | Tema IST | Agentes | Score |
|------|--------|----------|---------|-------|
| 2026-05-29 manhã | Manhã | Cloud Load Balancing MARL | Doctor | — |
| 2026-05-29 noite | Night 1 | NOVAthesis + Docling + IST Standards | Doctor | 9.0/10 |
| 2026-05-30 manhã | Manhã | NLP Transformers / LLMs (EuroLLM, RLHF) | Doctor, Hacker, Rider | — |
| 2026-05-30 noite | Night 2 | Federated Learning + Papers ML/DL/AI 2025 | Doctor | 8.9/10 |
| 2026-05-31 manhã | Manhã | NLP Clínico + Conversational AI PE IST/INESC-ID | Doctor, Hacker, Rider | — |
| 2026-05-31 noite | Night 3 | Qualidade de Escrita Científica | Doctor, Hacker, Rider | 8.4/10 |
| 2026-06-01 manhã | Manhã | Federated Learning Privacy + Kubernetes | Doctor, Hacker, Rider | — |
| 2026-06-01 noite | Noite | Computer Vision DL + BFT Distributed Systems | Doctor, Hacker, Rider | — |
| 2026-06-01 23h | Night 4 | Gestão de Citações e BibTeX | Doctor | 9.0/10 |
| 2026-06-02 manhã | Manhã | Neural Architecture + VLMs + OWASP 2025 + DAG Orchestration | Doctor, Hacker, Rider | — |
| 2026-06-02 noite | Night 5 | Cloud Architecture + Production ML + LLMOps | Doctor | 9.1/10 |

---

*Relatório completo: training_reports/night_5.md*
