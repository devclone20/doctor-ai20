# ML em Produção Real — O Que as Dissertações Não Ensinam

## A Lacuna Academia–Produção

Dissertações ensinam a construir modelos. Produção exige operar modelos.
São problemas fundamentalmente diferentes. Este wiki cobre o segundo.

Fonte: filosofia de engenharia de Fabio Akita, 30+ anos de experiência em sistemas reais.

---

## O que "Funciona" Significa em Produção

Em investigação: "o modelo atinge X% de accuracy no test set"
Em produção: "o modelo serve 10.000 requests/dia com P99 < 100ms, 99.9% uptime, custo < $0.01/request, e não degrada ao longo do tempo"

São cinco dimensões diferentes. Optimizar apenas uma é insuficiente.

---

## Os 7 Problemas Que Ninguém Conta nas Dissertações

### 1. Data Drift — O Modelo Degrada Silenciosamente

O test set é uma foto do passado. O mundo muda.

- **Covariate shift**: a distribuição de input muda (ex: utilizadores novos comportam-se diferente)
- **Label drift**: a distribuição de output muda (ex: o que era spam há 2 anos já não é spam hoje)
- **Concept drift**: a relação entre input e output muda (ex: padrões de fraude evoluem)

**O que fazer:**
- Monitorizar distribuição dos inputs em produção vs. distribuição de treino
- Alertas automáticos quando KL divergence ultrapassa threshold
- Retraining schedule: não esperar que o modelo quebre para retreinar
- Ferramentas: Evidently AI, NannyML, WhyLabs

**Exemplo real**: modelo de detecção de fraude treinado em 2022 começa a degradar em 2023 porque os padrões de fraude evoluíram. Sem monitorização, o degradação passa despercebida durante meses.

### 2. The "Works in Jupyter" Problem

Jupyter notebooks escondem estado global, ordem de execução, e dependências implícitas.

Sintomas:
- "Funciona no meu computador" (diferenças de versão)
- "Só funciona se correr as células nesta ordem" (estado implícito)
- "Não sei porque funcionou antes e agora não" (mutabilidade de estado)

**O que fazer:**
- Pipeline scripts em vez de notebooks para código de produção
- `requirements.txt` ou `pyproject.toml` com versões fixadas
- Docker para reproducibilidade garantida
- CI/CD que corre o pipeline de ponta a ponta em cada commit

```python
# Mau: estado global em notebook
df = pd.read_csv("data.csv")  # célula 1
# ... muitas células depois...
model.fit(df)  # assume df ainda está em memória, não transformado

# Bom: pipeline com estado explícito
def run_training_pipeline(data_path: str, config: TrainingConfig) -> TrainedModel:
    df = load_and_validate(data_path)
    features = engineer_features(df)
    model = train(features, config)
    return model
```

### 3. Latência de Inferência — O Problema Mais Subestimado

Em investigação, mede-se accuracy. Em produção, o utilizador mede latência.

**Ordens de grandeza (guia prático):**
- Modelo clássico (XGBoost, sklearn): < 1ms por predição
- CNN pequena (MobileNet): 5–20ms CPU, < 1ms GPU
- BERT-base: 20–50ms CPU, 5–10ms GPU
- GPT-2 (117M): 50–200ms CPU, 10–30ms GPU
- LLM 7B (geração): 500ms–5s dependendo do hardware
- LLM 70B (geração): 5–60s sem optimização

**O que fazer para reduzir latência:**
- Quantization: INT8 reduz ~4x tamanho e ~2x latência
- ONNX Runtime: optimiza grafos de computação
- Batching: agrupar requests aumenta throughput mas aumenta latência individual
- Caching: resultados determinísticos para inputs repetidos (embeddings, por exemplo)
- vLLM / TGI: PagedAttention para LLMs — reduz latência até 10x vs. HuggingFace naive

### 4. Custo Real — O Elefante na Sala dos Papers

Papers não reportam custo de inferência. Produção vive e morre pelo custo.

**Benchmark de custo (2026, ordem de grandeza):**
- 1M tokens (GPT-4): ~$10–30
- 1M tokens (GPT-3.5): ~$1–2
- 1M tokens (Claude 3 Haiku): ~$0.25
- Self-hosted Llama 70B (A100 spot): ~$0.50/hora → ~$0.001 por request de 500 tokens

**Regra de Akita**: nunca use um modelo maior do que o necessário para o task.
Classificação de sentimento não precisa de GPT-4. Precisa de um modelo BERT fine-tuned.

### 5. Logging e Debugging em Produção

Um modelo que falha silenciosamente em produção é o pior cenário.

**O que logar (obrigatório):**
```python
# Cada request de inferência deve logar:
{
    "timestamp": "2026-05-28T14:23:01Z",
    "request_id": "uuid-xxx",
    "model_version": "v2.3.1",
    "input_hash": "sha256:...",  # nunca o input completo se tiver PII
    "prediction": {...},
    "confidence": 0.87,
    "latency_ms": 45,
    "error": null
}
```

**O que NÃO logar:**
- Dados pessoais (GDPR — mesmo que "só para debug")
- API keys, tokens (mesmo que "só para teste")
- Inputs completos de utilizadores sem anonimização

### 6. Versionamento de Modelos — Mais Complexo do Que Parece

Git faz versionamento de código. Modelos precisam de mais:

- **Código** — versionado em git
- **Dados de treino** — versionados em DVC, Delta Lake, ou similar
- **Hyperparameters** — registados em MLflow, W&B
- **Artefacto do modelo** (pesos) — versionados em MLflow Registry, S3 com versionamento
- **Métricas de avaliação** — associadas a cada versão

**Por que importa**: se um modelo degrada em produção, precisas de saber exactamente o que mudou. Sem versionamento de dados + modelo + código, é impossível fazer root cause analysis.

```bash
# Exemplo: MLflow tracking
import mlflow

with mlflow.start_run():
    mlflow.log_params({"learning_rate": 1e-4, "batch_size": 32, "epochs": 10})
    mlflow.log_metrics({"accuracy": 0.923, "f1": 0.918, "latency_ms": 45})
    mlflow.sklearn.log_model(model, "model", registered_model_name="fraud-detector")
```

### 7. A/B Testing de Modelos — Como Validar Mudanças Sem Quebrar Produção

Nunca fazer big bang deployment de um novo modelo.

**Estratégia canónica:**
1. Shadow mode: novo modelo recebe requests mas os resultados não são usados — só logados
2. Canary: 5% do tráfego para novo modelo, 95% para modelo antigo
3. Gradual rollout: 5% → 20% → 50% → 100%, com alertas automáticos de regressão
4. Rollback automático: se métricas caem X% em Y minutos, reverter automaticamente

---

## MLOps — O Que É Real vs. O Que É Hype

### O que funciona em equipas pequenas (1–5 pessoas):
- MLflow local para tracking de experimentos
- DVC para versionamento de dados
- Docker para reproducibilidade
- GitHub Actions para CI/CD
- FastAPI para serving
- PostgreSQL ou SQLite para feature store simples

### O que é overkill para a maioria dos projectos:
- Kubeflow (complexidade de K8s sem necessidade)
- Feast (feature store dedicada — só justificado com 50+ features em produção)
- Ray distributed training (só para modelos que não cabem numa GPU)
- Seldon/KFServing (overkill para < 1M requests/dia)

**Regra de Akita para MLOps**: adicionar um componente apenas quando consegues identificar o problema específico que resolve e quando o custo de operar esse componente é inferior ao custo do problema que resolve.

---

## Arquitectura de Referência — Sistema ML Simples e Robusto

Para dissertações com componente de deployment (avaliação em produção real):

```
[Data Source] → [Preprocessing Pipeline] → [Feature Store (PostgreSQL)]
                                                       ↓
                                              [Training Pipeline]
                                                       ↓
                                              [MLflow Model Registry]
                                                       ↓
                                        [FastAPI Serving (Docker)]
                                                       ↓
                                              [Prediction Logs]
                                                       ↓
                                        [Drift Monitoring (Evidently)]
                                                       ↓
                                           [Retraining Trigger]
```

Esta arquitectura cobre os 7 problemas listados acima. É simples, operável por uma pessoa, e honesta sobre as suas limitações.

---

## Debugging de Modelos em Produção — Checklist

Quando um modelo se comporta de forma inesperada em produção:

```
1. Verificar logs de inferência — há erros silenciosos?
2. Comparar distribuição de inputs produção vs. treino (data drift?)
3. Verificar versão do modelo em deployment (foi feito rollback acidental?)
4. Verificar versão das dependências (numpy, torch, sklearn mudaram?)
5. Analisar exemplos de erros específicos — há padrão?
6. Correr o modelo em modo de debug com exemplos reais que falharam
7. Comparar métricas de produção com métricas de test set
```

---

## O Que Reportar numa Dissertação com Componente de Produção

Se a dissertação inclui deployment real (mesmo que experimental):

**Secção de avaliação deve incluir:**
- Latência P50, P95, P99 (não só média — a média esconde outliers)
- Throughput máximo testado (requests/segundo)
- Custo estimado para escala de produção hipotética
- Comportamento sob carga (degradação graciosa ou falha catastrófica?)
- Resultado de teste de data drift com dados sintéticos ou reais

**O que NÃO fazer:**
- Reportar apenas accuracy no test set e chamar de "avaliação completa"
- "O sistema foi deployado com sucesso" sem métricas de produção
- Ignorar latência por ser "investigação, não produção"

---

## Ceticismo Saudável sobre Ferramentas MLOps

O ecosistema MLOps tem mais ferramentas do que problemas.
Antes de adoptar qualquer ferramenta, responder:

1. **Qual é o problema específico que esta ferramenta resolve?**
2. **O problema existe no meu caso?** (escala, equipa, complexidade)
3. **Qual é o custo de operar esta ferramenta?** (tempo de setup, manutenção, curva de aprendizagem)
4. **Existe solução mais simples?** (um script Python bem escrito pode substituir Airflow para pipelines simples)

Ferramentas que vale sempre a pena:
- `git` — versionamento de código (universal)
- `docker` — reproducibilidade de ambiente (universal)
- `mlflow` (local) — tracking de experimentos (baixo custo, alto valor)

Ferramentas que só valem acima de certa escala:
- Kubernetes (>50 serviços ou >100k requests/hora)
- Feature stores dedicadas (>50 features computadas em tempo real)
- Distributed training (>1 GPU necessária para treinar no tempo disponível)

---

## Estado da Arte 2025 — LLM Serving em Produção

*Actualizado: Night 5, 2026-06-02. Fontes verificadas: SOSP 2023, OSDI 2024, FAST 2025, arXiv.*

---

### Os 3 Papers Fundadores de LLM Serving Eficiente

#### Paper 1 — PagedAttention / vLLM (SOSP 2023)
**"Efficient Memory Management for Large Language Model Serving with PagedAttention"**
Kwon, Li, Zhuang, Sheng, Zheng, Yu, Gonzalez, Zhang, Stoica — UC Berkeley  
DOI: 10.1145/3600006.3613165 | arXiv:2309.06180

**Problema:** KV cache de LLMs é alocado contiguamente em GPU VRAM. Com tamanhos variáveis de sequências e múltiplos requests concorrentes, a fragmentação desperdiça 20-40% da memória disponível.

**Contribuição:** PagedAttention — o KV cache é dividido em blocos (pages) não-contíguos, inspirado na memória virtual de sistemas operativos. Permite near-zero waste e partilha eficiente de KV cache entre requests paralelos (e.g., beam search).

**Resultados:** 2-4x throughput vs. Orca; até 24x throughput vs. HuggingFace Transformers naive. vLLM é hoje o serving engine open-source mais adoptado em produção.

---

#### Paper 2 — DistServe: P/D Disaggregation (OSDI 2024)
**"DistServe: Disaggregating Prefill and Decoding for Goodput-Optimized Large Language Model Serving"**
Zhong, Liu, Chen, Hu, Zhu, Liu, Jin, Zhang — Peking University / UC San Diego  
arXiv:2401.09670 | OSDI 2024

**Problema:** LLM inference tem duas fases com características opostas:
- **Prefill:** processa o input prompt de uma vez — compute-bound, alta utilização GPU, latência proporcional ao comprimento do input
- **Decode:** gera tokens um a um — memory-bandwidth-bound, baixa utilização GPU aritmética, latência deve ser minimizada para Time-To-First-Token (TTFT) e Time-Per-Output-Token (TPOT)

Colocar ambas no mesmo GPU cria *prefill-decode interference*: um prefill longo bloqueia o decode de outros requests.

**Contribuição:** Separar fisicamente prefill e decode em clusters GPU distintos. Co-optimizar alocação de recursos e estratégia de paralelismo para cada fase. Minimizar overhead de comunicação (KV cache transfer) com topologia de rede do cluster.

**Impacto:** DistServe tornou-se o paper fundador da arquitectura P/D disaggregation, adoptada por Mooncake, llm-d, e integrada no roadmap do vLLM Production Stack.

---

#### Paper 3 — Mooncake: KVCache-centric Architecture (FAST 2025) — Best Paper Award
**"Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving"**
Qin et al. — Moonshot AI  
arXiv:2407.00079 | USENIX FAST 2025 — **Best Paper Award**

**Problema:** P/D disaggregation (DistServe) reduz interferência mas KV caches são descartados após cada request, desperdiçando trabalho para prompts repetidos ou multi-turn conversations.

**Contribuição:** Arquitectura KVCache-centric:
1. KV cache é o artefacto de primeira classe — não um efeito secundário
2. Cluster KV cache distribuído usando CPU DRAM e SSDs subutilizados dos nós GPU
3. Transfer Engine com RDMA e TCP para mover KV caches entre nós com baixa latência
4. Scheduler central que maximiza throughput enquanto garante SLOs de latência

**Resultados em produção (Kimi, Moonshot AI):**
- >100 biliões de tokens processados por dia
- Milhares de nós em produção
- Throughput até +525% em cenários de prefill reutilizável
- Integração em roadmap do vLLM para 2025

---

### Outros Papers Relevantes 2024-2025

**Splitwise (arXiv:2311.18677, 2024)**
Phase splitting across heterogeneous GPUs: 1.4x throughput a 20% menos custo, ou 2.35x throughput ao mesmo custo. Proposta independente de P/D disaggregation.

**QuantSpec (arXiv:2502.10424, 2025)**
Self-speculative decoding com KV cache 4-bit quantizado para o draft model. Acceptance rate >90%, speedup até 2.5x. Combina speculative decoding com quantização sem degradação de qualidade.

**Survey on Efficient LLM Inference Serving (arXiv:2407.12391, 2024)**
Survey comprehensivo de técnicas de optimização: continuous batching, PagedAttention, speculative decoding, quantization, pruning, distillation, P/D disaggregation. Referência de síntese para dissertações.

**Towards Trustworthy MLOps (arXiv:2410.21346, 2024)**
Survey sobre robustez em sistemas MLOps em produção: adversarial robustness, fairness, explainability, privacy. Taxonomia de práticas e ferramentas para MLOps de confiança.

**RAGOps (arXiv:2506.03401, 2025)**
Framework operacional para pipelines RAG em produção. Logging de todos os componentes, monitoring de embedding drift, A/B testing de chunking strategies.

---

### LLM Serving — Guia de Diagnóstico para Produção

Quando um serviço LLM tem performance abaixo do esperado:

```
1. MEDIR PRIMEIRO:
   └── TTFT (Time-To-First-Token) — latência percebida pelo utilizador
   └── TPOT (Time-Per-Output-Token) — throughput de geração
   └── GPU utilization — está compute-bound ou memory-bound?
   └── KV cache hit rate — quão frequente é a reutilização?

2. SE TTFT ALTO (>2s para prompts normais):
   └── Prefill está bloqueado por decode? → considerar P/D disaggregation
   └── GPU memory saturada? → reduzir max_model_len ou adicionar GPU
   └── KV cache fragmentado? → migrar para vLLM (PagedAttention)

3. SE TPOT ALTO (>200ms/token):
   └── Memory bandwidth bottleneck → quantizar model (INT8/INT4)
   └── Batch size muito pequeno → activar continuous batching
   └── Considerar speculative decoding (QuantSpec, MagicDec)

4. SE CUSTO ALTO:
   └── Modelo maior do que necessário? → destilação, quantização
   └── GPU ociosa entre requests? → scale to zero (serverless inference)
   └── Prefill repetido para mesmo sistema prompt? → prefix caching (vLLM)
   └── Multi-tenant sem isolamento? → GPU time-slicing, MIG (A100)
```

---

### Métricas de Produção LLM — O Que Reportar numa Dissertação

Para dissertações com componente de LLM serving:

| Métrica | Definição | Valor típico alvo |
|---------|-----------|-------------------|
| TTFT (P50) | Tempo ao primeiro token gerado | < 500ms |
| TTFT (P99) | Long tail de latência ao primeiro token | < 2s |
| TPOT | Tempo por token de output (geração) | < 50ms/token |
| Throughput | Tokens gerados por segundo (total sistema) | >1000 tokens/s (A100) |
| GPU utilization | % de tempo GPU activa | > 70% (eficiente) |
| KV cache hit rate | % requests que reutilizam prefill cache | Maximizar |
| Cost per 1M tokens | Custo de inferência normalizado | Reportar para comparação |

**Regra para dissertações:** Nunca reportar apenas accuracy/perplexidade para sistemas LLM — reportar sempre TTFT, TPOT, e throughput. Citar vLLM para comparação de baseline.

---

### O Problema do "Works in Notebook" para LLMs

Adição ao problema clássico documentado acima — versão LLM:

```python
# Mau: Hugging Face naïve em notebook
from transformers import pipeline
generator = pipeline("text-generation", model="meta-llama/Llama-3-8B-Instruct")
# → Funciona, mas: 5-10x mais lento, sem batching, sem KV cache eficiente

# Bom: vLLM para produção
from vllm import LLM, SamplingParams
llm = LLM(model="meta-llama/Llama-3-8B-Instruct",
          max_model_len=4096,
          tensor_parallel_size=1)
params = SamplingParams(temperature=0.7, max_tokens=256)
outputs = llm.generate(prompts, params)
# → PagedAttention + continuous batching + eficiência real
```

**Regra:** Em dissertações com LLM serving, usar vLLM como baseline mínimo. Comparar contra HuggingFace Transformers para mostrar a diferença, mas vLLM é o ponto de partida para produção.

---

## Differential Privacy em ML — Conhecimento Core

*Actualizado: sessão 2026-06-07 05h. Área crítica para dissertações IST com componentes de privacidade (Federated Learning, Medical AI, Edge AI).*

---

### Definição Formal — (ε, δ)-Differential Privacy

**Paper fundador:** Dwork, McSherry, Nissim, Smith — "Calibrating Noise to Sensitivity in Private Data Analysis", TCC 2006.

Um mecanismo aleatório `M: D → R` é **(ε, δ)-differentially private** se para qualquer par de datasets adjacentes D, D' (diferindo num único registo) e qualquer subconjunto de outputs S ⊆ R:

```
Pr[M(D) ∈ S] ≤ exp(ε) · Pr[M(D') ∈ S] + δ
```

**Interpretação prática:**
- **ε (privacy budget):** Mede o "custo de privacidade". ε → 0 = privacidade perfeita; ε = 1 = algum leakage; ε > 10 = protecção fraca. Em produção, ε ∈ [1, 10] é o range típico.
- **δ:** Probabilidade de falha da garantia. δ = 0 → pure DP; δ > 0 → approximate DP. Tipicamente δ < 1/n onde n é o tamanho do dataset.
- **Datasets adjacentes:** D e D' diferem na presença/ausência de *um único indivíduo* (definition by removal) ou na troca de um registo (definition by substitution).

**Propriedades chave:**
- **Post-processing:** Qualquer função determinística aplicada a um output (ε,δ)-DP é ainda (ε,δ)-DP.
- **Composition:** k mecanismos (ε,δ)-DP compostos têm privacidade (kε, kδ)-DP (basic composition); Rényi DP dá composição mais apertada.
- **Privacy Amplification by Subsampling:** Subsampling de fracção γ de um dataset e aplicação de mecanismo (ε,δ)-DP produz (ε', δ')-DP com ε' ≈ γε (amplification).

---

### DP-SGD — Treino com Privacidade Diferencial

**Paper:** Abadi, Chu, Goodfellow et al. — "Deep Learning with Differential Privacy", ACM CCS 2016. arXiv:1607.00133.

**Algoritmo DP-SGD (3 passos):**

```
Para cada mini-batch de tamanho L:
  1. CLIP: Para cada exemplo i, calcular gradiente g_i e truncar:
           g̃_i = g_i / max(1, ||g_i||₂ / C)    [C = clipping norm]
  2. NOISE: Adicionar ruído Gaussiano ao batch:
           g̃ = (1/L) · (Σᵢ g̃_i + N(0, σ²C²I))  [σ = noise multiplier]
  3. UPDATE: Actualizar parâmetros com gradiente privatizado g̃
```

**Parâmetros críticos:**
| Parâmetro | Significado | Valor típico |
|-----------|-------------|--------------|
| C (clip norm) | Norma máxima do gradiente por exemplo | 1.0 (ajustar empiricamente) |
| σ (noise multiplier) | Rácio ruído/clip norm | 0.5–2.0 |
| δ | Probabilidade de falha | 1/n (n = dataset size) |
| ε (resultado) | Privacy budget total após treino | 1–10 dependendo do domínio |

**Custo:** DP-SGD tem overhead computacional baixo (~10–20% vs. SGD padrão com Opacus) mas requer batch sizes maiores para manter utility. Modelos grandes toleram melhor ruído (mais parâmetros → gradiente individual menos influente).

**Biblioteca:** [Opacus](https://opacus.ai/) (PyTorch). Integração com 3 linhas:
```python
from opacus import PrivacyEngine
privacy_engine = PrivacyEngine()
model, optimizer, data_loader = privacy_engine.make_private(
    module=model, optimizer=optimizer, data_loader=data_loader,
    noise_multiplier=1.0, max_grad_norm=1.0
)
# O training loop é idêntico ao standard — Opacus gere o clipping e ruído
```

---

### PATE — Private Aggregation of Teacher Ensembles

**Papers:** Papernot et al. — "Semi-Supervised Knowledge Transfer for Deep Learning from Private Training Data", ICLR 2017. "Scalable Private Learning with PATE", ICLR 2018.

**Arquitectura PATE:**
```
[Dataset Privado] → [N Teacher Models (treinados em partições disjuntas)]
                              ↓ (aggregação privada com ruído)
                    [Voted Labels com DP garantida]
                              ↓
              [Student Model (treinado em dados públicos + voted labels)]
```

**Vantagens vs. DP-SGD:**
- A privacidade é garantida no output (labels anotadas), não nos gradientes
- O student model em si não tem acesso directo aos dados privados
- Mais adequado quando há dados públicos não-rotulados disponíveis
- Auditável: ε é calculado sobre as queries ao ensemble, não sobre o treino

**Limitações:**
- Requer particionamento do dataset privado em N partições (cada teacher vê menos dados)
- Teacher agreement reduz com N alto ou classes complexas
- Não adequado para todos os domínios (poucos dados públicos)

---

### Differential Privacy em Federated Learning

**Privacy Amplification by Subsampling (chave para FL):**
Em FL com C clientes por round de total N clientes, o subsampling com fracção γ = C/N:
- Amplifica a privacidade: ε_round → ε_effective ≈ γ·ε_round
- Com T rounds: composição por Rényi DP → ε_total = f(T, γ, σ, δ)

**Accountant de Privacidade (ferramentas):**
```python
# OpenDP / dp-accounting (Google)
from dp_accounting import dp_event, mechanism_calibration
# Ou com Opacus:
privacy_engine.get_epsilon(delta=1e-5)  # retorna ε consumido até agora
```

**Parâmetros típicos em FL com DP:**
| Cenário | ε | δ | Observações |
|---------|---|---|-------------|
| Healthcare (dados sensíveis) | 1–3 | 10⁻⁵ | Regulação GDPR/HIPAA exige baixo ε |
| Cross-device FL (smartphones) | 5–10 | 10⁻⁶ | Milhões de clientes → amplification forte |
| Cross-silo FL (hospitais) | 1–5 | 10⁻⁵ | Menos clientes → menos amplification |

**Referência survey:** Rodríguez-Barroso et al. — "Survey on Federated Learning Threats: Concepts, Taxonomy on Attacks and Defences, Experimental Study and Challenges", Information Fusion 2023.

---

### Privacy-Utility Tradeoff — O Que Reportar em Dissertações

⚠️ **Regra para dissertações com DP:** A secção de avaliação deve reportar obrigatoriamente:

| Métrica | O que reportar |
|---------|---------------|
| Privacy budget ε | Valor final após treino completo; comparar com ε-free baseline |
| Accuracy gap | Diferença de accuracy entre modelo DP e modelo sem DP |
| δ | Confirmar δ < 1/n |
| Clipping norm C | Justificar escolha empiricamente (gradiente norm percentis) |
| Noise multiplier σ | Reportar; derivar de ε e T via accountant |

**Frase modelo para dissertações:** "The proposed system achieves (ε=X, δ=Y)-DP with an accuracy degradation of Z pp vs. the non-private baseline, demonstrating that [resultado específico sobre o tradeoff]."

---

## Distributed Systems Fault Tolerance — Conceitos Core para Dissertações EIC IST

*Relevante para dissertações em: sistemas distribuídos, blockchain, federated learning, cloud-native ML, edge computing.*

---

### Taxonomia de Falhas

| Tipo de Falha | Definição | Exemplos |
|---|---|---|
| **Crash fault** (stop) | Nó pára de responder mas não envia mensagens incorrectas | Servidor crashed, network partition |
| **Byzantine fault** | Nó pode enviar mensagens arbitrárias, incluindo maliciosas | Nó comprometido, bug adversarial |
| **Omission fault** | Nó não envia/recebe algumas mensagens | Perda de pacotes, timeout |
| **Timing fault** | Mensagem chega fora do tempo esperado | Rede lenta, GC pause |

**CFT vs. BFT:**
- **CFT (Crash Fault Tolerance):** Tolera até f falhas com n ≥ 2f+1 réplicas
- **BFT (Byzantine Fault Tolerance):** Tolera até f falhas com n ≥ 3f+1 réplicas

---

### Resultados Teóricos Fundamentais (obrigatórios para dissertações em sistemas distribuídos)

**CAP Theorem (Brewer, 2000; prova formal: Gilbert & Lynch, SIGACT News 2002):**
Um sistema distribuído *não pode* garantir simultaneamente:
- **C**onsistency — todos os nós vêem os mesmos dados ao mesmo tempo
- **A**vailability — todas as requisições recebem resposta (sem garantia de ser a mais recente)
- **P**artition tolerance — o sistema funciona mesmo com partições de rede

Em sistemas reais com partições inevitáveis: escolher entre CP (consistency) ou AP (availability). Exemplos: ZooKeeper = CP; Cassandra = AP; etcd = CP.

**FLP Impossibility (Fischer, Lynch, Paterson, JACM 1985):**
Num modelo assíncrono com pelo menos uma falha de crash, não existe protocolo de consenso determinístico que termine com probabilidade 1. Implicação prática: todos os protocolos de consenso reais fazem alguma suposição de timing (timeout, GST — Global Stabilization Time).

---

### Protocolos de Consenso — Referências IST

**Paxos (Lamport, 1998/2001):**
- "The Part-Time Parliament" — Lamport, ACM TOCS 1998
- "Paxos Made Simple" — Lamport, 2001 (versão acessível)
- CFT; requer n ≥ 2f+1; dois rounds de mensagens (Prepare/Promise + Accept/Accepted)
- Adoptado em: Chubby (Google), Zookeeper (Yahoo/Apache)

**Raft (Ongaro & Ousterhout, USENIX ATC 2014):**
- "In Search of an Understandable Consensus Algorithm"
- arXiv:1702.09576 (extended version)
- CFT; requer n ≥ 2f+1; mais compreensível que Paxos
- Adoptado em: etcd, CockroachDB, TiKV, Consul

```bibtex
@inproceedings{ongaro2014raft,
  title     = {In Search of an Understandable Consensus Algorithm},
  author    = {Ongaro, Diego and Ousterhout, John},
  booktitle = {USENIX Annual Technical Conference (ATC)},
  year      = {2014},
  pages     = {305--319}
}
```

**PBFT — Practical Byzantine Fault Tolerance (Castro & Liskov, OSDI 1999):**
- Primeiro protocolo BFT prático com latência baixa
- Requer n ≥ 3f+1; três rounds de mensagens (Pre-prepare/Prepare/Commit)
- Overhead de O(n²) mensagens por round — limitado a ~4 réplicas em prática

```bibtex
@inproceedings{castro1999pbft,
  title     = {Practical {Byzantine} Fault Tolerance},
  author    = {Castro, Miguel and Liskov, Barbara},
  booktitle = {3rd Symposium on Operating Systems Design and Implementation (OSDI)},
  year      = {1999},
  pages     = {173--186}
}
```

**HotStuff (Yin et al., PODC 2019) — Usado em Blockchain:**
- Linear communication complexity O(n) vs. O(n²) do PBFT
- Pipeline de 3 rounds com mensagem linear por round
- Base do protocolo DiemBFT (Facebook/Meta Diem) e vários blockchains

---

### Fault-Tolerant ML Training — Padrões para Dissertações Cloud

**Checkpointing como mecanismo primário:**
```python
# PyTorch Lightning — checkpoint automático
from pytorch_lightning.callbacks import ModelCheckpoint
checkpoint_callback = ModelCheckpoint(
    dirpath='gs://bucket/checkpoints/',  # GCS, S3, ou NFS
    every_n_train_steps=500,
    save_top_k=3,                        # manter os 3 melhores por val_loss
    monitor='val_loss'
)
```

**Spot/Preemptible Instance Strategy (padrão cloud 2025):**
```
[Training Job com Spot Instances]
        ↓ (a cada 500 steps)
[Checkpoint → GCS/S3]
        ↓ (preemption detectada — ~30s de aviso)
[Graceful shutdown: checkpoint final]
        ↓ (novo spot instance disponível)
[Resume from last checkpoint]
```

- AWS Spot: 90% de desconto vs. on-demand; interrupção com 2 min de aviso
- GCP Preemptible: 60-91% de desconto; interrupção com 30s de aviso
- **Regra IST:** Dissertações com treino em cloud devem reportar a estratégia de checkpointing e o custo de treino em Spot vs. on-demand

**Elastic Horovod / PyTorch Elastic (torchelastic):**
```bash
torchrun --nnodes=1:4 --nproc_per_node=4 train.py
# → escala dinamicamente de 1 a 4 nós; retoma de checkpoint ao adicionar nós
```

---

### Métricas de Fault Tolerance para Dissertações

| Métrica | Definição | Relevância |
|---------|-----------|------------|
| MTBF | Mean Time Between Failures | Robustez do sistema |
| MTTR | Mean Time To Recovery | Velocidade de recuperação |
| Availability | MTBF / (MTBF + MTTR) | 99.9% = 8.7h downtime/ano |
| Checkpoint overhead | % de tempo total gasto em I/O de checkpoint | Custo de fault tolerance |
| Recovery time | Tempo desde falha até retomar treino | Eficiência da estratégia |

**Regra para dissertações com fault tolerance:** Reportar MTTR medido experimentalmente (simular crashes durante treino) e checkpoint overhead. Comparar com baseline sem fault tolerance.
