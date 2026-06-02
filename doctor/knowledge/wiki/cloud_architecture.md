# Cloud Architecture e MLOps — Conhecimento Core

## Cloud Providers Principais

### AWS (Amazon Web Services)
- **Compute**: EC2 (VMs), Lambda (serverless), ECS/EKS (containers)
- **Storage**: S3 (object), EBS (block), EFS (file), Glacier (archival)
- **ML**: SageMaker (treino, deploy, pipelines), Bedrock (LLMs managed)
- **Data**: Redshift (DW), RDS/Aurora, DynamoDB (NoSQL), Kinesis (streaming)
- **Networking**: VPC, CloudFront (CDN), Route 53, ALB/NLB

### GCP (Google Cloud Platform)
- **Compute**: Compute Engine, Cloud Run (serverless containers), GKE
- **Storage**: Cloud Storage (GCS), Bigtable, Firestore, BigQuery (analytics)
- **ML**: Vertex AI (end-to-end MLOps), AutoML, TPU v4/v5
- **Data**: Dataflow (Apache Beam), Pub/Sub (messaging), Dataproc (Spark)

### Azure (Microsoft)
- **Compute**: Azure VMs, Azure Functions, AKS, Container Instances
- **Storage**: Blob Storage, Azure SQL, Cosmos DB
- **ML**: Azure Machine Learning, Azure OpenAI Service
- **Data**: Synapse Analytics, Event Hub, HDInsight

---

## MLOps — Machine Learning Operations

### Definição:
MLOps = DevOps + ML. Práticas para levar modelos de investigação para produção de forma reproduzível, monitorizada e escalável.

### Pipeline MLOps (ciclo completo):
1. **Data Ingestion** — colecção, validação, versioning (DVC, Delta Lake)
2. **Feature Engineering** — feature stores (Feast, Tecton, Hopsworks)
3. **Model Training** — distributed training (Horovod, DeepSpeed, FSDP)
4. **Experiment Tracking** — MLflow, W&B, Comet
5. **Model Registry** — MLflow Registry, SageMaker Model Registry
6. **CI/CD for ML** — GitHub Actions, GitLab CI, automated testing
7. **Model Deployment** — REST API, batch, streaming, edge
8. **Monitoring** — data drift, model drift, performance degradation
9. **Feedback Loop** — retraining triggers, active learning

### Tools Ecosystem:
- **Orchestration**: Kubeflow Pipelines, Apache Airflow, Prefect, Metaflow, ZenML
- **Serving**: TorchServe, TF Serving, Triton Inference Server, BentoML, Seldon
- **Feature Store**: Feast, Hopsworks, Tecton
- **Data Quality**: Great Expectations, Evidently AI, NannyML
- **Containerization**: Docker, containerd, BuildKit

---

## Kubernetes e Containerization

### Conceitos Core:
- **Pod** — unidade mínima (1+ containers)
- **Deployment** — declarative pod management, rolling updates
- **Service** — expose pods (ClusterIP, NodePort, LoadBalancer)
- **Ingress** — HTTP routing, TLS termination
- **ConfigMap / Secret** — configuração e segredos
- **PersistentVolume (PV/PVC)** — armazenamento persistente
- **Namespace** — isolamento lógico

### ML on Kubernetes:
- **Kubeflow** — ML workflows no K8s
- **Ray Cluster** — distributed Python, Ray Serve para deployment
- **Spark on K8s** — big data processing
- **GPU Scheduling** — NVIDIA device plugin, GPU sharing

### Helm:
- Package manager para Kubernetes
- Charts para instalar aplicações complexas

---

## Deployment de Modelos ML

### REST API (padrão mais comum):
```python
# FastAPI + uvicorn
from fastapi import FastAPI
app = FastAPI()

@app.post("/predict")
async def predict(request: PredictRequest):
    result = model.predict(request.features)
    return {"prediction": result}
```

### Padrões de Serving:
- **Online serving** — low-latency (<100ms), single request
- **Batch prediction** — high throughput, processar grandes volumes
- **Streaming** — Kafka, Kinesis, Pub/Sub para real-time
- **Edge/On-device** — ONNX, CoreML, TFLite, OpenVINO

### Optimização de Inferência:
- **Quantization** — INT8, FP16, GGUF (reduz tamanho e latência)
- **Pruning** — remoção de pesos não essenciais
- **Distillation** — modelo pequeno aprende de modelo grande
- **TensorRT, ONNX Runtime** — optimização de grafo de computação
- **vLLM, TGI** — serving eficiente de LLMs (PagedAttention, continuous batching)

---

## Infrastructure as Code (IaC)

### Terraform:
- Declarativo, multi-cloud, state management
- Providers: AWS, GCP, Azure, Kubernetes, Datadog

### Pulumi:
- IaC em linguagens reais (Python, TypeScript)

### CloudFormation / ARM / Deployment Manager:
- IaC nativo dos respectivos cloud providers

---

## Segurança em Cloud ML

### Princípios:
- **Zero Trust** — verificar sempre, nunca confiar implicitamente
- **Least Privilege** — IAM roles mínimas necessárias
- **Encryption at rest + in transit** — AES-256, TLS 1.3
- **Secrets Management** — AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager
- **Network isolation** — VPC, private subnets, security groups

### ML-specific Security:
- Model poisoning attacks
- Data privacy (GDPR compliance, differential privacy)
- Model IP protection (watermarking, obfuscation)
- Adversarial examples defense

---

## Cost Optimization

### Estratégias:
- **Spot/Preemptible instances** — até 90% mais barato para treino
- **Auto-scaling** — scale to zero quando não há tráfego
- **Reserved instances** — desconto para workloads previsíveis
- **Multi-region** — seleccionar regiões mais baratas
- **Data lifecycle** — tiering automático S3 (Standard → IA → Glacier)

### GPU Cost Management:
- AWS: p3.2xlarge (V100), p4d (A100), g5 (A10G)
- GCP: a2-highgpu (A100), g2 (L4)
- Spot training com checkpointing para tolerância a falhas

---

## Arquitecturas de Referência para Dissertações

### LLM Fine-tuning Pipeline:
Data → Preprocessing → LoRA Training (A100) → Evaluation → Model Registry → Serving (vLLM) → Monitoring

### Real-time ML System:
API → Feature Store → Online Model → Prediction → Logging → Batch Retraining → Model Update

### Federated Learning System:
Central Server ↔ Edge Clients (privacy-preserving aggregation, FedAvg, FedProx)

---

## Estado da Arte 2025 — Cloud-Native ML e LLM Serving

*Actualizado: Night 5, 2026-06-02. Fontes: USENIX FAST 2025, OSDI 2024, CNCF 2025 Annual Survey.*

---

### Kubernetes como "Sistema Operativo" para AI (2025)

**Facto verificado:** Segundo o CNCF Annual Cloud Native Survey 2025, **82% das organizações usam Kubernetes em produção para workloads de AI**. 66% das organizações que servem modelos GenAI usam Kubernetes para gerir toda ou parte da inferência.

Kubernetes tornou-se a plataforma de facto para ML em produção devido a:
- Auto-scaling de endpoints de inferência baseado em métricas de GPU/CPU
- GPU scheduling eficiente via NVIDIA Device Plugin
- GitOps workflows para deployment reproduzível (58% dos "cloud native innovators" usam GitOps extensivamente)
- Ecossistema maduro: KServe, llm-d, Ray Serve, Seldon

**llm-d (2025):** Framework distributed inference Kubernetes-native, doado pela IBM à CNCF em 2025. Implementa cache-aware routing, prefill-decode disaggregation, e SLA-based scheduling. Integrado com KServe para produção enterprise.

---

### Top 5 Arquitecturas de Referência — Production ML 2025

#### Arquitectura 1 — LLM Serving com vLLM Production Stack
*Referência: vLLM Production Stack (UC Berkeley + IBM, 2025)*

```
[Client Requests]
      ↓
[Load Balancer — prefix-aware routing]
      ↓             ↓
[vLLM Instance 1]  [vLLM Instance 2]  ...  [vLLM Instance N]
      ↓                                           ↓
[KV Cache Store — shared, Redis/Distributed]
      ↓
[Observability — Prometheus/Grafana, autoscaling]
```

- **PagedAttention** (Kwon et al., SOSP 2023): gestão de KV cache inspirada em virtual memory OS — near-zero waste
- **Continuous batching**: novos requests entram em batches activos (vs. static batching)
- **Prefix-aware routing**: dirige requests para instâncias que já têm o KV cache correspondente
- Melhoria: **24x throughput** vs. HuggingFace Transformers naive; 2-4x vs. Orca

**Referência BibTeX verificada:**
```bibtex
@inproceedings{kwon2023vllm,
  title     = {Efficient Memory Management for Large Language Model Serving with {PagedAttention}},
  author    = {Kwon, Woosuk and Li, Zhuohan and Zhuang, Siyuan and Sheng, Ying and Zheng, Lianmin and Yu, Cody Hao and Gonzalez, Joseph E. and Zhang, Hao and Stoica, Ion},
  booktitle = {Proceedings of the 29th Symposium on Operating Systems Principles (SOSP)},
  year      = {2023},
  doi       = {10.1145/3600006.3613165},
  note      = {arXiv:2309.06180}
}
```

---

#### Arquitectura 2 — Disaggregated Prefill-Decode (DistServe/Mooncake Pattern)
*Referências: DistServe (OSDI 2024, arXiv:2401.09670); Mooncake (FAST 2025, arXiv:2407.00079)*

**Problema:** LLM serving tem duas fases com requisitos opostos:
- **Prefill** (processar o prompt): compute-bound, longa, única vez por request
- **Decode** (geração token a token): memory-bandwidth-bound, iterativa, latência-crítica

Colocar ambas no mesmo GPU cria interferência: o prefill aumenta a latência do decode.

```
[Incoming Request]
        ↓
[Prefill Cluster — GPUs compute-heavy, ex. A100 80GB]
        ↓   (KV Cache transferido via RDMA/NVLink)
[Decode Cluster — GPUs memory-optimized, ex. A10G]
        ↓
[Generated Token Stream → Client]
```

**DistServe (Zhong et al., OSDI 2024):**
- Primeiro sistema a propor P/D disaggregation formalizada
- Co-optimiza alocação de recursos e estratégia de paralelismo por fase
- arXiv:2401.09670

**Mooncake (Qin et al., FAST 2025) — Best Paper Award:**
- Arquitectura KVCache-centric: usa CPU DRAM e SSDs do cluster como cache distribuído de KV
- Permite reutilizar prefill caches entre requests sem os manter em VRAM GPU
- Em produção na Moonshot AI (Kimi): **>100 biliões de tokens/dia**, milhares de nós
- Throughput até **+525%** em cenários específicos face a sistemas convencionais
- arXiv:2407.00079

```bibtex
@inproceedings{zhong2024distserve,
  title     = {{DistServe}: Disaggregating Prefill and Decoding for Goodput-Optimized Large Language Model Serving},
  author    = {Zhong, Yinmin and Liu, Shengyu and Chen, Junda and Hu, Jianbo and Zhu, Yibo and Liu, Xuanzhe and Jin, Xin and Zhang, Hao},
  booktitle = {18th USENIX Symposium on Operating Systems Design and Implementation (OSDI)},
  year      = {2024},
  note      = {arXiv:2401.09670}
}

@inproceedings{qin2025mooncake,
  title     = {Mooncake: {A} {KVCache}-centric Disaggregated Architecture for {LLM} Serving},
  author    = {Qin, Ruobing and others},
  booktitle = {23rd USENIX Conference on File and Storage Technologies (FAST)},
  year      = {2025},
  note      = {Best Paper Award. arXiv:2407.00079}
}
```

---

#### Arquitectura 3 — Cloud-Native Inference com KServe + llm-d (2025)
*Referência: KServe + llm-d, CNCF 2025*

```
[Kubernetes Cluster]
  ├── [KServe — InferenceService CRD]
  │     ├── Autoscaling (KEDA — GPU metrics)
  │     ├── Canary deployments (traffic splitting)
  │     └── Model versioning + rollback
  └── [llm-d — Distributed Inference]
        ├── Cache-aware routing
        ├── Prefill/Decode disaggregation
        └── SLA-based scheduling
```

- **KServe**: abstracção Kubernetes para servir modelos (suporta vLLM, TGI, TorchServe, Triton)
- **llm-d**: optimiza distribuição da computação e KV cache across multiple GPU nodes
- Combinação: cluster-wide GPU optimization + enterprise-grade serving

---

#### Arquitectura 4 — RAG Production Pipeline (2025)

```
[Document Sources (PDFs, DBs, APIs)]
        ↓
[Ingestion Pipeline — chunking, metadata extraction]
        ↓
[Embedding Service (BGE, E5, OpenAI ada-002)]
        ↓
[Vector Store (Qdrant, Weaviate, Chroma, pgvector)]
        ↓ (retrieval top-k)
[Retrieval Layer — semantic + keyword hybrid]
        ↓
[Context Assembly + Prompt Engineering]
        ↓
[LLM Inference (vLLM / hosted API)]
        ↓
[Guardrails — content safety, PII detection, hallucination check]
        ↓
[Response → Client]
        ↓
[RAGOps Logging — queries, retrievals, responses, feedback]
        ↓
[Drift Monitoring — embedding drift, quality metrics]
```

**RAGOps (2025):** Disciplina emergente que estende LLMOps para pipelines RAG. Logging de todos os componentes (query, retrieval, LLM response), A/B testing de chunking strategies, monitoring de embedding drift. Referência: arXiv:2506.03401 (RAGOps: Operating and Managing Retrieval-Augmented Generation Pipelines).

---

#### Arquitectura 5 — Data Lakehouse MLOps (Databricks/MLflow Pattern)

```
[Raw Data Sources]
        ↓
[Delta Lake — versioned data storage (bronze/silver/gold layers)]
        ↓
[Feature Engineering — Feature Store (Hopsworks/Feast)]
        ↓
[MLflow Experiment Tracking — params, metrics, artefactos]
        ↓
[Distributed Training — Spark, Ray, Horovod]
        ↓
[MLflow Model Registry — versioning, staging, production]
        ↓
[Model Serving — MLflow Serving / Databricks Model Serving]
        ↓
[Monitoring — Evidently AI / NannyML — data drift, model drift]
        ↓
[Retraining Trigger — automated or scheduled]
```

**MLflow 2025:** >30 milhões de downloads mensais, 850+ contribuidores. Tornou-se o standard de facto para experiment tracking em enterprise. Suporta LLM tracing, prompt engineering, e RAG evaluation desde v2.x.

---

### Speculative Decoding — Optimização de Latência (2024-2025)

**Conceito:** Usar um modelo pequeno (draft model) para gerar K tokens especulativos; o modelo grande verifica todos em paralelo. Se correctos, ganho de K tokens com 1 forward pass.

**Métodos recentes:**
- **QuantSpec (2025, arXiv:2502.10424):** Self-speculative decoding com KV cache quantizado em 4-bit para o draft model. Acceptance rate >90%, speedup até 2.5x.
- **MagicDec (ICLR 2025, arXiv:2408.11049):** Draft com KV cache esparso — reduz bottleneck de memória em contextos longos.
- **CXL-SpecKV (2025, arXiv:2512.11920):** KV cache disaggregado para FPGA memory via CXL — reduz pressão VRAM para datacenter.

---

### LLMOps vs. MLOps — Diferenças Críticas para Dissertações

| Dimensão | MLOps (modelos clássicos) | LLMOps (LLMs) |
|----------|--------------------------|----------------|
| Versionamento | Weights + código + dados | Weights + prompts + RLHF feedback + RAG knowledge base |
| Latência | P99 < 100ms típico | P99 500ms–5s (geração) |
| Custo de inferência | Baixo (CPU viável) | Alto (GPU obrigatória para >7B params) |
| Retraining | Scheduled, batch | RLHF contínuo, PEFT adapters por domínio |
| Monitoring | Data drift, accuracy | Hallucination rate, toxicity, relevance, latency |
| Deployment | Docker/K8s standard | vLLM/TGI + P/D disaggregation + KV cache management |
| A/B testing | Traffic splitting simples | Prompt versioning + model versioning simultâneos |

---

### Ferramentas LLMOps 2025 — Ecossistema Actualizado

| Categoria | Ferramenta | Função |
|-----------|-----------|--------|
| LLM Serving | vLLM, TGI (HuggingFace), Triton | Inferência eficiente |
| LLM Serving (K8s) | KServe, llm-d (CNCF) | Cloud-native serving |
| RAG | LangChain, LlamaIndex, Haystack | Pipeline RAG |
| Vector Store | Qdrant, Weaviate, Chroma, pgvector | Embeddings search |
| Experiment Tracking | MLflow, W&B, Comet | Tracking + LLM tracing |
| Prompt Management | LangSmith, Opik, Phoenix | Prompt versioning + monitoring |
| Monitoring | Evidently AI, NannyML, Prometheus | Drift + performance |
| Orchestration | Airflow, Prefect, ZenML, Kubeflow | Pipeline scheduling |
| RAGOps | RAGOps framework (2025) | RAG-specific monitoring |

---

### Factos para Dissertações — Cloud Architecture 2025

1. **Inferência domina o custo:** Em produção, inference representa >80% do custo total de ML (vs. training que é one-time). Arquitecturas de optimização de inferência (P/D disaggregation, PagedAttention, speculative decoding) têm impacto financeiro directo.

2. **Kubernetes adoption:** 82% produção AI (CNCF 2025). Para dissertações com deployment, justificar K8s vs. alternativas mais simples (Docker Compose, serverless).

3. **Gartner 2025:** ≥30% dos projectos GenAI abandonados após PoC por custo, governance, ou valor pouco claro. Apenas 48% dos projectos AI chegam a produção. Implicação: dissertações com avaliação de production-readiness têm mais impacto.

4. **P/D Disaggregation como standard 2025:** DistServe, Mooncake, e llm-d tornaram prefill-decode disaggregation o padrão para serviços LLM de alta escala. Referência obrigatória para dissertações sobre LLM serving.
