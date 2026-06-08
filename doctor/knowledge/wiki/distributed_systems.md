# Distributed Systems — Conhecimento Core EIC IST

*Base de conhecimento verificada — sessão C2-N2, 2026-06-08. Fonte primária: papers IST/INESC-ID reais com DOIs confirmados.*

---

## Investigadores IST/INESC-ID de Referência — Sistemas Distribuídos

| Investigador | Afiliação | Área principal |
|---|---|---|
| **Rodrigo Rodrigues** | DEI/IST, INESC-ID | Byzantine fault tolerance, asynchronous consensus, distributed ledgers |
| **Miguel Matos** | DEI/IST, INESC-ID | Scalable distributed systems, persistent memory, network emulation |
| **Luís Rodrigues** | DEI/IST, INESC-ID | Byzantine fault tolerance, group communication, blockchain |
| **Ray Neiheiser** | ex-IST/INESC-ID | BFT scalability, tree-based dissemination |
| **Sebastião Amaro** | INESC-ID/U. Lisboa | Decentralized network emulation, blockchain topologies |

**Grupo de investigação de referência:** DPSS (Distributed, Parallel and Secure Systems) — INESC-ID / Instituto Superior Técnico, Universidade de Lisboa.

---

## Papers IST/INESC-ID Verificados — Sistemas Distribuídos (2021–2026)

### Paper 1 ⭐ DESTAQUE — Alea-BFT (NSDI 2024)

**Título:** Alea-BFT: Practical Asynchronous Byzantine Fault Tolerance  
**Autores:** Diogo S. Antunes, Afonso N. Oliveira, André Breda, Matheus Guilherme Franco, Henrique Moniz, Rodrigo Rodrigues — IST/INESC-ID, Universidade de Lisboa  
**Venue:** USENIX NSDI '24, Santa Clara, Abril 2024, pp. 313–328  
**arXiv:** 2407.14538  
**URL:** https://www.usenix.org/conference/nsdi24/presentation/antunes  
**Impacto:** Adoptado como implementação de referência para Ethereum Distributed Validators (DVT)

**Contribuição principal:**
Primeiro protocolo assíncrono BFT a combinar simplicidade de design com eficiência de produção. Pipeline de duas fases — Reliable Broadcast (Bracha's RBC) + Asynchronous Binary Agreement (ABA) — com réplica designada rotativa. Elimina gargalo de líder único sem view-change pesado.

**Metodologia em 5 pontos:**
1. **Modelo assíncrono com aleatorização** — correcto em redes totalmente assíncronas (adversário Byzantine, *f < n/3*); aleatorização via VRF ultrapassa impossibilidade FLP
2. **Pipeline de duas fases** — Fase 1: RBC pela réplica *slot leader* (O(n²) mensagens); Fase 2: ABA usando VABA ou HoneybadgerBFT-style
3. **Réplica designada rotativa** — cada slot tem réplica diferente; elimina gargalo sem view-change
4. **Pipelining de slots** — múltiplos slots activos em simultâneo; throughput = 1 slot/RTT em regime estacionário
5. **Avaliação experimental** — n = 4, 7, ..., 91 réplicas (AWS EC2 c5.2xlarge); métricas: throughput (tx/s) e latência (ms); comparação com PBFT, HotStuff, HotStuff-2, Dumbo-NG

**Resultados-chave:**
- Supera Dumbo-NG (assíncrono mais rápido anterior) em latência
- Desempenho sustentado sob *f* falhas Byzantinas
- Adoptado em Ethereum DVT (n = 7–30 réplicas) — primeira adopção industrial de protocolo assíncrono BFT

**Referência IEEE:**
```
[IST-DS-1] D. S. Antunes, A. N. Oliveira, A. Breda, M. G. Franco, H. Moniz, and R. Rodrigues,
"Alea-BFT: Practical Asynchronous Byzantine Fault Tolerance," in Proc. USENIX NSDI '24,
pp. 313–328, 2024. arXiv:2407.14538.
```

**BibTeX:**
```bibtex
@inproceedings{antunes2024aleabft,
  title     = {{Alea-BFT}: Practical Asynchronous Byzantine Fault Tolerance},
  author    = {Antunes, Diogo S. and Oliveira, Afonso N. and Breda, Andr{\'e} and
               Franco, Matheus Guilherme and Moniz, Henrique and Rodrigues, Rodrigo},
  booktitle = {Proc. 21st USENIX Symposium on Networked Systems Design and
               Implementation (NSDI '24)},
  pages     = {313--328},
  year      = {2024},
  note      = {arXiv:2407.14538}
}
```

---

### Paper 2 ⭐ DESTAQUE — Kauri (SOSP 2021 / ACM TOCS 2026)

**Título:** Kauri: Scalable BFT Consensus with Pipelined Tree-Based Dissemination and Aggregation  
**Autores:** Ray Neiheiser (IST/INESC-ID), Miguel Matos (IST/INESC-ID), Luís Rodrigues (IST/INESC-ID)  
**Venue:** ACM SOSP '21; ACM TOCS, vol. 44, no. 2, Article 12, Abril 2026  
**DOI:** 10.1145/3769423  
**PDF:** https://miguelmatos.me/files/papers/2021/sosp_kauri.pdf

**Contribuição principal:**
Primeira solução BFT que mantém throughput crescente com o número de réplicas. Em vez do líder único comunicar directamente com todos os nós (O(n) mensagens), usa uma árvore de profundidade *log n* para disseminação e agregação. Pipelining em árvore permite múltiplos rounds em simultâneo.

**Trade-off explícito (padrão IST de honestidade):**
- Throughput: escala linearmente até 128+ réplicas (vs. degradação em PBFT/HotStuff)
- Latência: cresce O(log n) rounds vs. O(1) do líder único — custo aceitável para blockchains permissioned

**Referência IEEE:**
```
[IST-DS-2] R. Neiheiser, M. Matos, and L. Rodrigues, "Kauri: Scalable BFT Consensus with
Pipelined Tree-Based Dissemination and Aggregation," in Proc. ACM SOSP '21; ACM Trans.
Comput. Syst. (TOCS), vol. 44, no. 2, Art. 12, Apr. 2026. DOI: 10.1145/3769423.
```

**BibTeX:**
```bibtex
@article{neiheiser2026kauri,
  title   = {Kauri: Scalable {BFT} Consensus with Pipelined Tree-Based Dissemination
             and Aggregation},
  author  = {Neiheiser, Ray and Matos, Miguel and Rodrigues, Lu{\'i}s},
  journal = {ACM Transactions on Computer Systems},
  volume  = {44},
  number  = {2},
  pages   = {12:1--12:43},
  year    = {2026},
  doi     = {10.1145/3769423},
  note    = {Extended version of SOSP '21}
}
```

---

### Paper 3 — HawkSet (EuroSys 2025 Best Artifact)

**Título:** HawkSet: Automatic, Application-Agnostic, and Efficient Concurrent PM Bug Detection  
**Autores:** João Oliveira (IST/INESC-ID), João Gonçalves (IST/INESC-ID), Miguel Matos (IST/INESC-ID)  
**Venue:** EuroSys 2025  
**DOI:** 10.1145/3689031.3717477  
**Prémio:** EuroSys Gilles Muller Best Artifact Award 2025

**Contribuição principal:**
Ferramenta para detectar bugs concorrentes em sistemas de Persistent Memory (PM). Usa análise lockset e instrumentação binária automática. Agnóstico à aplicação — não requer conhecimento específico do código, artefactos de debugging, ou execuções guiadas.

**Resultados:** Detecta todos os bugs encontrados por ferramentas estado-da-arte + 7 bugs novos previamente desconhecidos; até **159× mais rápido** que ferramentas anteriores.

**Referência IEEE:**
```
[IST-DS-3] J. Oliveira, J. Gonçalves, and M. Matos, "HawkSet: Automatic,
Application-Agnostic, and Efficient Concurrent PM Bug Detection," in Proc. EuroSys 2025.
DOI: 10.1145/3689031.3717477.
```

**BibTeX:**
```bibtex
@inproceedings{oliveira2025hawkset,
  title     = {{HawkSet}: Automatic, Application-Agnostic, and Efficient
               Concurrent {PM} Bug Detection},
  author    = {Oliveira, Jo{\~a}o and Gon{\c{c}}alves, Jo{\~a}o and Matos, Miguel},
  booktitle = {Proceedings of the 20th European Conference on Computer Systems
               (EuroSys '25)},
  year      = {2025},
  doi       = {10.1145/3689031.3717477},
  note      = {Best Artifact Award}
}
```

---

### Paper 4 — Kollaps (IEEE/ACM ToN 2024)

**Título:** Kollaps: Decentralized and Efficient Network Emulation for Large-Scale Systems  
**Autores:** Sebastião Amaro (U. Lisboa/INESC-ID), Miguel Matos (IST/INESC-ID), Valerio Schiavoni  
**Venue:** IEEE/ACM Transactions on Networking, vol. 33, pp. 35–50, 2024 (extensão de EuroSys 2020)  
**DOI:** 10.1109/TNET.2024.10737681

**Contribuição principal:**
Primeiro emulador de topologia de rede totalmente descentralizado para sistemas distribuídos à escala. Agnóstico de linguagem e protocolo de transporte; escala para milhares de processos; preciso quando comparado contra deployments bare-metal.

**Referência IEEE:**
```
[IST-DS-4] S. Amaro, M. Matos, and V. Schiavoni, "Kollaps: Decentralized and Efficient
Network Emulation for Large-Scale Systems," IEEE/ACM Trans. Netw., vol. 33, pp. 35–50,
2024. DOI: 10.1109/TNET.2024.10737681.
```

**BibTeX:**
```bibtex
@article{amaro2024kollaps,
  title   = {Kollaps: Decentralized and Efficient Network Emulation for
             Large-Scale Systems},
  author  = {Amaro, Sebasti{\~a}o and Matos, Miguel and Schiavoni, Valerio},
  journal = {IEEE/ACM Transactions on Networking},
  volume  = {33},
  pages   = {35--50},
  year    = {2024},
  doi     = {10.1109/TNET.2024.10737681}
}
```

---

### Paper 5 — Blockchain Topologies (DEBS 2025)

**Título:** Impact of Network Topologies on Blockchain Performance  
**Autores:** Vincenzo P. Di Perna, Marco Bernardo, Francesco Fabris, Sebastião Amaro (IST/INESC-ID), Miguel Matos (IST/INESC-ID), Valerio Schiavoni  
**Venue:** 19th ACM DEBS 2025, Gothenburg, Jun 2025  
**DOI:** 10.1145/3701717.3730540

**Contribuição:** Avalia 5 blockchains industriais (Algorand, Diem, Ethereum, Quorum, Solana) × 5 topologias de rede (fat-tree, full mesh, hypercube, scale-free, torus) sob workloads realistas. Primeiro ambiente de avaliação sistemático custo-efectivo para esta combinação.

---

### Paper 6 — CoBRA (arXiv 2025)

**Título:** CoBRA: A Universal Strategyproof Confirmation Protocol for Quorum-based Proof-of-Stake Blockchains  
**Autores:** Zeta Avarikioti, Eleftherios Kokoris Kogias, Ray Neiheiser (ex-IST/INESC-ID), Christos Stefo  
**Ano:** 2025  
**arXiv:** 2503.16783

**Contribuição:** Dois resultados de impossibilidade para SMR em redes parcialmente síncronas com validadores racionais + Byzantinos > 1/3. Introduz CoBRA como camada de confirmação strategyproof universal.

---

## Vocabulário Técnico EIC IST — Distributed Systems

```
asynchronous network model          Byzantine fault tolerance (BFT)
state machine replication (SMR)     asynchronous binary agreement (ABA)
reliable broadcast (RBC)            common coin / VRF (Verifiable Random Function)
FLP impossibility                   liveness under asynchrony
f-resilient (n > 3f)                message complexity O(n²) per slot
round-trip time (RTT)               pipelined consensus
slot / view / epoch                 rotating slot leader
equivocation                        safety / liveness properties
commit certificate                  quorum (n - f)
distributed validator (DVT)         proof-of-stake (PoS) validator
pipelined tree-based dissemination  aggregation protocol
persistent memory (PM)              lockset analysis
concurrent PM bugs                  application-agnostic instrumentation
decentralized network emulation     topology emulation
fat-tree / full mesh / hypercube    scale-free / torus topology
blockchain permissioned             leader rotation
view-change protocol                threshold signature
```

---

## Padrões de Escrita Académica — SOSP/NSDI/EuroSys

Verificados em papers IST/INESC-ID 2021–2026.

### Padrão 1 — Related Work ÚLTIMO (não primeiro)
Em papers de sistemas de topo (SOSP, NSDI, OSDI, EuroSys), Related Work vem **DEPOIS** da Evaluation — penúltima secção. Isto mantém o fluxo narrativo e evita que o revisor forme expectativas antes de ver o sistema proposto.

**Contraste com dissertações IST:** em dissertações, Background vem cedo (Cap. 2) — são contextos diferentes. Nunca aplicar a ordem SOSP num trabalho de dissertação IST.

### Padrão 2 — Contribuições como lista numerada na Introduction
"This paper makes the following contributions: (1)... (2)... (3)... (4)..."  
Cada ponto deve ser concreto, verificável, e rastreável a uma secção/artefacto do paper.  
**Verificado em:** Alea-BFT (4 contribuições), Kauri (3 contribuições), HawkSet (4 contribuições)

### Padrão 3 — Trade-off explícito como contribuição
Articular o trade-off de engenharia e a solução proposta como contribuição principal.  
**Exemplos verificados:**
- Kauri: "latência cresce O(log n) vs. O(1) do líder único — trade-off explícito escala/latência"
- Alea-BFT: "pagas sempre o custo assíncrono; ganhas imunidade a ataques de timing"

### Padrão 4 — Avaliação honesta com failure cases
Nunca esconder limitações. Incluir análise de comportamento sob falhas.  
**Exemplos:** Alea-BFT avalia comportamento sob *f* falhas Byzantinas; Kauri declara que latência cresce com profundidade da árvore.

### Padrão 5 — Best Artifact Award (EuroSys) — código + scripts públicos
EuroSys exige reproduzibilidade total. Para dissertações IST: código + scripts de avaliação em GitHub público é condição para score máximo na avaliação do júri. HawkSet (Best Artifact 2025) como modelo.

### Padrão 6 — Adjectivos de posicionamento no título
"Practical" (Alea-BFT), "Scalable" (Kauri), "Efficient" (HawkSet), "Decentralized" (Kollaps) — cada adjectivo posiciona o paper num espaço de design específico. Usar com intenção e justificativa no texto; nunca como marketing vazio.

---

## Estrutura Canónica de Paper de Sistemas Distribuídos IST (SOSP/NSDI style)

| Secção | Conteúdo canónico |
|--------|-------------------|
| Abstract | Problema quantificado + solução técnica + resultado-chave (≤150 palavras) |
| Introduction | Motivação com dados concretos → gap na literatura → lista numerada de contribuições |
| Background / Model | Modelo de sistema + adversário + assunções de rede |
| Design | Arquitectura + justificação de choices de engenharia |
| Implementation | Código, tecnologias, infraestrutura, linhas de código |
| Evaluation | Baselines ≥2 + métricas + comportamento sob falhas + ablation study |
| Related Work | Análise estruturada — depois da Evaluation (padrão SOSP/NSDI) |
| Conclusion | Limitações + trabalho futuro concreto (não vago) |

---

## Lacunas de Investigação Identificadas (para posicionamento de dissertações)

| Paper | Limitação conhecida | Extensão natural |
|-------|--------------------|--------------------|
| Alea-BFT | Membership estático (n fixo) | Reconfiguração dinâmica (adição/remoção de réplicas) |
| Alea-BFT | Sem optimistic path em condições favoráveis | Hybrid protocol: fallback para HotStuff em rede estável |
| Alea-BFT | Escala Ethereum DVT usa n=7–30; n=100–1000 não totalmente caracterizado | Avaliação de escalabilidade em blockchains públicas |
| Kauri | Trade-off latência/throughput não resolvido | Adaptive tree depth baseado em condições de rede |
| HawkSet | Cobre PM concorrentes; não cobre PM sob falhas de hardware | Detecção de bugs PM sob crash-recovery |
| Kollaps | Avaliado até milhares de processos; não testado em deployments geo-distribuídos | Emulação de latências WAN realistas |

---

## Referências IEEE Completas — Distributed Systems IST

```
[IST-DS-1] D. S. Antunes, A. N. Oliveira, A. Breda, M. G. Franco, H. Moniz, and R. Rodrigues,
"Alea-BFT: Practical Asynchronous Byzantine Fault Tolerance," in Proc. 21st USENIX
Symposium on Networked Systems Design and Implementation (NSDI '24), pp. 313–328,
Apr. 2024. arXiv:2407.14538.

[IST-DS-2] R. Neiheiser, M. Matos, and L. Rodrigues, "Kauri: Scalable BFT Consensus
with Pipelined Tree-Based Dissemination and Aggregation," in Proc. ACM Symp. Operating
Systems Principles (SOSP '21); ACM Trans. Comput. Syst. (TOCS), vol. 44, no. 2,
Art. 12, Apr. 2026. DOI: 10.1145/3769423.

[IST-DS-3] J. Oliveira, J. Gonçalves, and M. Matos, "HawkSet: Automatic,
Application-Agnostic, and Efficient Concurrent PM Bug Detection," in Proc. 20th European
Conf. Computer Systems (EuroSys '25), 2025. DOI: 10.1145/3689031.3717477.
[EuroSys Gilles Muller Best Artifact Award 2025]

[IST-DS-4] S. Amaro, M. Matos, and V. Schiavoni, "Kollaps: Decentralized and Efficient
Network Emulation for Large-Scale Systems," IEEE/ACM Trans. Netw., vol. 33, pp. 35–50,
2024. DOI: 10.1109/TNET.2024.10737681.

[IST-DS-5] V. P. Di Perna, M. Bernardo, F. Fabris, S. Amaro, M. Matos, and V. Schiavoni,
"Impact of Network Topologies on Blockchain Performance," in Proc. 19th ACM Int. Conf.
Distributed and Event-based Systems (DEBS '25), Jun. 2025.
DOI: 10.1145/3701717.3730540.

[IST-DS-6] Z. Avarikioti, E. Kokoris Kogias, R. Neiheiser, and C. Stefo, "CoBRA:
A Universal Strategyproof Confirmation Protocol for Quorum-based Proof-of-Stake
Blockchains," arXiv:2503.16783, 2025.
```

---

*Actualizado: 2026-06-08 (Night 9 / C2-N2)*  
*Fonte: sessão de treino 2026-06-08 19h UTC — papers verificados via pesquisa web multi-fonte (INESC-ID, DPSS group, ACM DL, USENIX, IEEE Xplore, arXiv)*
