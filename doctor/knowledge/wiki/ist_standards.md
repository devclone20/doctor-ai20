# Normas e Padrões IST — Instituto Superior Técnico, Lisboa

## Sobre o IST

O Instituto Superior Técnico (IST) da Universidade de Lisboa, campus de Alameda, é a principal escola de engenharia e tecnologia de Portugal. Os seus padrões académicos estão entre os mais exigentes da Europa.

## Estrutura de uma Dissertação de Mestrado IST

### Ordem obrigatória dos elementos:
1. **Capa** — Título, autor, grau, curso, data, logótipo IST
2. **Página de rosto** — Título, autor, orientador, co-orientador, júri
3. **Dedicatória** (opcional)
4. **Agradecimentos** (Acknowledgements)
5. **Resumo** (Português — máx. 250 palavras)
6. **Abstract** (Inglês — máx. 250 palavras) + **Keywords** (5-8 palavras)
7. **Índice** (Table of Contents)
8. **Lista de Figuras** (List of Figures)
9. **Lista de Tabelas** (List of Tables)
10. **Lista de Acrónimos** (List of Acronyms)
11. **Capítulos** (ver estrutura padrão abaixo)
12. **Bibliografia** (References)
13. **Apêndices** (Appendices) — material suplementar

### Estrutura padrão de capítulos:

#### Capítulo 1 — Introdução
- 1.1 Motivação
- 1.2 Problema e Objectivos
- 1.3 Contribuições
- 1.4 Estrutura da Dissertação

#### Capítulo 2 — Background e Estado da Arte
- 2.1 Conceitos fundamentais
- 2.2 Trabalho relacionado
- 2.3 Comparação crítica

#### Capítulo 3 — Abordagem / Arquitectura / Metodologia
- 3.1 Visão geral da solução
- 3.2 Arquitectura do sistema
- 3.3 Decisões de design

#### Capítulo 4 — Implementação
- 4.1 Ambiente de desenvolvimento
- 4.2 Detalhes de implementação
- 4.3 Desafios e soluções

#### Capítulo 5 — Avaliação / Resultados Experimentais
- 5.1 Setup experimental
- 5.2 Métricas e benchmarks
- 5.3 Resultados e discussão

#### Capítulo 6 — Conclusão e Trabalho Futuro
- 6.1 Sumário das contribuições
- 6.2 Limitações
- 6.3 Trabalho futuro

## Formatação IST

### Texto:
- Fonte: 12pt (body text)
- Margens: 2.5 cm em todos os lados
- Espaçamento: 1.5 linhas (ou duplo em versão prévia)
- Idiomas aceites: Português ou Inglês

### Figuras e Tabelas:
- Todas as figuras têm legenda abaixo: "Figura X.Y: Descrição."
- Todas as tabelas têm título acima: "Tabela X.Y: Descrição."
- Todas as figuras e tabelas devem ser referenciadas no texto

### Equações:
- Numeradas: (X.Y) à direita
- Variáveis em itálico
- Vectores/matrizes a bold

## Template LaTeX Oficial IST

- Template: IST-UL MSc Dissertation v5.0 (Outubro 2025)
- Engine: LuaLaTeX
- Autor: Prof. Dr. Rui Santos Cruz
- Disponível: https://www.overleaf.com/latex/templates/ist-ul-msc-dissertation/wrhbmbvzpttw
- Suporta: draft/final mode, PT/EN, track changes, glossários, acrónimos

## Estilo de Citações IST (Engenharia)

Engenharia Informática e de Computadores usa o estilo **IEEE**:
- Referências numeradas: [1], [2], [3], ...
- No texto: "segundo [1], ...", "como proposto em [1][2]"
- Na bibliography: autores, título, conferência/journal, volume, páginas, ano

## Processo de Submissão

1. Submeter via Fénix (plataforma académica IST)
2. Aprovação do orientador
3. Defesa perante júri
4. Disponibilização no repositório Scholar IST

## Repositório IST Scholar

- URL: https://scholar.tecnico.ulisboa.pt
- API: https://scholar.tecnico.ulisboa.pt/api/
- Contém: ~24.000 dissertações de mestrado + ~8.000 teses de doutoramento
- Formato de busca: ?q=QUERY&domain=records&sort=_score:desc&page=1&perPage=10

---

## Templates LaTeX para IST — Comparação (2025/2026)

Existem dois templates LaTeX distintos para dissertações IST:

### Template A — IST-UL MSc Dissertation (oficial)
- **Versão:** v5.0 (Outubro 2025)
- **Autor:** Prof. Dr. Rui Santos Cruz
- **Engine:** LuaLaTeX
- **Disponível:** Overleaf (template IST-UL MSc Dissertation)
- **Status:** Template "oficial" criado especificamente para o IST
- **Funcionalidades:**
  - Modos draft/final com watermark automático
  - Suporte PT/EN (estrutura adapta-se à língua)
  - Track Changes integrado
  - Acrónimos e glossário
  - Clever Referencing (`cleveref`)
  - Algoritmos (`algorithm2e`, `algorithmicx`)
  - Syntax highlighting para código (`minted`, `listings`)
  - Lista de Símbolos
  - Citações IEEE com `biblatex` + `biber`

### Template B — NOVAthesis (multi-institucional, recomendado)
- **Versão:** v7.10.7 (2026-03-25) — última versão estável confirmada
- **Autor:** Prof. João Lourenço (FCT-NOVA)
- **Engine:** LuaLaTeX (suporta também pdfLaTeX/XeLaTeX)
- **Disponível:** GitHub (joaomlourenco/novathesis) + Overleaf
- **Status:** Mais feature-rich; suporta 20+ escolas portuguesas incluindo IST/ULisboa
- **Configuração para IST:**
  ```latex
  \documentclass[
    school=ul/ist,       % Instituto Superior Técnico, ULisboa
    doctype=msc,         % Mestrado (ou phd)
    lang=en,             % Inglês (ou pt)
    biblatex/style=ieee, % Citações IEEE
  ]{novathesis}
  ```

### Funcionalidades novas NOVAthesis v7.x (2025-2026)

| Versão | Data | Novidade |
|--------|------|----------|
| v7.10.7 | 2026-03-25 | Patch: correcção de separadores locale PT/EN (uminho-defaults.ldf) |
| v7.10.3 | 2026-03-02 | Patch de estabilidade (confirmado via commit history) |
| v7.10.1 | 2026-02-10 | Estabilidade geral ("Let's make it work") |
| v7.10.0 | 2026-02-04 | AI Disclosure Statement (`aidisclose`) + suporte CJK (ZH Simplified/Traditional) + IPL/ISEL |
| v7.8+ | 2025 | Migração para package `geometry` para layout de página |
| v7.6+ | 2025 | 17 ícones SDG (Sustainable Development Goals) |

### Package `aidisclose` / `aidisclose2` — OBRIGATÓRIO em 2026
A partir de 2026, universidades portuguesas (incluindo IST) exigem declaração formal do uso de IA na dissertação. O NOVAthesis v7.8+ inclui o package `aidisclose`/`aidisclose2` para este fim:
```latex
% No preâmbulo — declarar quais ferramentas de IA foram usadas
\aiToolUsed{GitHub Copilot}{code completion in Chapter 4}
\aiToolUsed{ChatGPT}{grammar checking of English text}
\aiToolUsed{Claude}{literature review assistance in Chapter 2}
```
**Nota:** A versão `aidisclose2` (introduzida em v7.10.0) unifica a gestão de declarações de IA em múltiplas línguas.

### Guia de Preparação da Dissertação IST — v13 (Janeiro 2026)
- **Versão:** 13 (Janeiro 2026) — versão mais recente, disponível na Direcção Académica IST
- **Acesso:** FenixEdu platform (fenix.tecnico.ulisboa.pt → Direcção Académica → Dissertações)
- **Nota:** As templates LaTeX disponíveis em Overleaf (IST-UL v5.0 e NOVAthesis v7.10+) estão conformes com as normas do Guia v13.

### Recomendação para alunos IST
- **Para conformidade máxima:** IST-UL v5.0 (template do próprio IST)
- **Para funcionalidades máximas:** NOVAthesis v7.10.7 com `school=ul/ist`
- **Ambos usam:** LuaLaTeX + Biber + BibLaTeX (estilo IEEE)
- **Obrigatório em 2026:** Incluir declaração de uso de IA via `aidisclose2`

---

## Critérios de Avaliação de uma Introdução IST (Night 1 — Night 6)

Com base na auto-avaliação da sessão de treino Night 1, os critérios para avaliar a qualidade de uma Introdução de dissertação IST são:

| Critério | Peso | Indicadores de excelência |
|----------|------|---------------------------|
| Estrutura IST (1.1-1.4) | 20% | Todas as subsecções presentes, completas, na ordem correcta |
| Motivação | 15% | Contexto do problema, escala, relevância prática, impacto ambiental/societal |
| Problema e objectivos | 20% | Research question clara, objectivos numerados com métricas específicas |
| Contribuições | 20% | Contribuições com nomes próprios, verificáveis, gap vs estado da arte explícito |
| Linguagem académica | 15% | Formal, terminologia correcta, sem coloquialismos, sem hedging excessivo |
| Fluxo e coerência | 10% | Progressão lógica entre subsecções, anaphoric references correctas |

**Score mínimo IST:** 7.0/10 em todos os critérios  
**Score excelência IST:** 9.0+/10 na média

### Padrões fracos comuns (identificados em Night 1)
1. Falta de contexto energético/ambiental em dissertações de ML (tendência 2025)
2. Objectivos sem métricas específicas (F1, BLEU, pass@k, latência, throughput)
3. Contribuições sem referência ao gap vs surveys/trabalho anterior
4. Palavra "compelling" — informal para dissertações IST (substituir por "promising" ou "compelling evidence")

---

## Critérios de Avaliação — Capítulo 2 (Background/Estado da Arte) IST

*Derivados da auto-avaliação Night 6 — benchmark de dissertação IST sobre "Efficient Inference for Large Language Models".*

### 4 dimensões de avaliação

| Dimensão | Score mínimo IST | Score excelência |
|----------|-----------------|-----------------|
| Estrutura | 7.0/10 | 9.0+/10 |
| Rigor científico | 7.5/10 | 9.0+/10 |
| Qualidade de citações | 7.0/10 | 9.0+/10 |
| Linguagem académica | 7.5/10 | 9.0+/10 |

### 1. Estrutura (1–10)

**Indicadores de excelência (9–10):**
- Subsecções lógicas e numeradas (2.1 → 2.N) cobrindo: conceitos fundamentais → técnicas → sistemas/trabalho relacionado → posicionamento
- Tabela comparativa de abordagens com dimensões-chave (técnica, speedup, trade-offs, hardware)
- Parágrafo conclusivo que sintetiza o capítulo e faz a ponte para Capítulo 3
- Cada subsecção tem uma frase de abertura que enquadra o contexto antes de entrar em detalhe

**Padrões fracos (penalização):**
- Falta de subsecção de posicionamento (gap não articulado → ⚠️ Crítico)
- Ausência de tabela comparativa em capítulos com 5+ abordagens (→ 🟡 Importante)
- Secção "Related Work" sem progressão lógica por tema (lista de "X fez Y" → ⚠️ Crítico)
- Sem frase de transição para o capítulo seguinte (→ 💡 Sugestão)

### 2. Rigor Científico (1–10)

**Indicadores de excelência (9–10):**
- Todos os claims numéricos têm citação directa com número específico (ex.: "2–4× throughput [2]")
- Mecanismos técnicos descritos correctamente com terminologia precisa
- PLACEHOLDERs usados honestamente para claims específicos à dissertação (não fabricados)
- Limitações de cada abordagem articuladas, não apenas benefícios
- Distinguir claramente: facto geral (sem citação), facto publicado (citação), claim próprio ([PLACEHOLDER])

**Padrões fracos (penalização):**
- Claim numérico sem citação (ex.: "X% faster" sem [N]) → ⚠️ Crítico
- Simplificação técnica incorrecta (ex.: confundir prefill e decode, errar O-notation) → ⚠️ Crítico
- "Significant improvement" sem quantificação → 🟡 Importante
- Não mencionar as condições experimentais dos números citados → 💡 Sugestão

### 3. Qualidade de Citações (1–10)

**Indicadores de excelência (9–10):**
- IEEE inline [1]–[N] usado correctamente em todo o capítulo
- Citação no ponto exacto onde o claim é feito (não no fim do parágrafo)
- Inclui: paper original da técnica + papers de avaliação + survey de contextualização
- BibTeX correcto com todos os campos obrigatórios (autor, título, venue, ano, pages/DOI)
- Citar LLMs de base quando introduzidos (GPT-3, LLaMA, etc.)

**Padrões fracos (penalização):**
- Citar apenas surveys sem citar papers primários → 🟡 Importante
- Não citar o modelo base quando se descreve inferência de LLMs → 💡 Sugestão
- Múltiplos claims num parágrafo com uma única citação no fim → 🟡 Importante
- Ausência de survey paper que contextualiza o campo → 💡 Sugestão

**Regra de ouro:** Capítulo 2 de uma dissertação IST de ML deve ter no mínimo 20 referências verificadas.

### 4. Linguagem Académica (1–10)

**Indicadores de excelência (9–10):**
- Inglês formal científico sem coloquialismos
- Terminologia técnica consistente ao longo de todo o capítulo
- Hedging adequado: "substantially", "significantly", "in practice" — não "obviously" ou "clearly"
- Voz activa preferida em IEEE inglês: "DistServe demonstrates" > "it has been demonstrated by DistServe"
- Analogias explicativas para termos técnicos densos: "analogously to virtual memory"
- Transições entre subsecções com frases que estabelecem continuidade

**Padrões fracos (penalização):**
- "Obviously", "it is clear that", "everyone knows" → ⚠️ Crítico (remover sempre)
- Inconsistência terminológica (ex.: "KV cache" vs "key-value cache" vs "attention cache") → 🟡 Importante
- Frases > 50 palavras sem pontuação interna → 🟡 Importante
- Siglas não definidas na primeira utilização → 🟡 Importante

### Checklist de revisão — Capítulo 2 IST

```
□ Subsecções 2.1–2.N com numeração correcta
□ Subsecção de posicionamento explícita (último item)
□ Tabela comparativa de abordagens (se ≥5 trabalhos)
□ Todos os claims numéricos com [N] inline
□ Mecanismos técnicos descritos sem erro
□ ≥20 referências verificadas (não fabricadas)
□ IEEE inline format [1]–[N] usado consistentemente
□ BibTeX completo para todas as referências
□ Inglês formal sem coloquialismos
□ Terminologia consistente
□ Siglas definidas na primeira utilização
□ Frase de transição para Capítulo 3
□ PLACEHOLDERs marcados onde necessário (não inventados)
```

### Score mínimo IST para aprovação: 7.0/10 em TODAS as dimensões
### Score de excelência (recomendado para submissão a conferências): 9.0/10 na média

---

## Docling — Ingestão Estrutural de PDFs Académicos

**Docling** (IBM Research / Linux Foundation AAIF) é a ferramenta de referência para processar PDFs académicos em 2025/2026. Doado ao Linux Foundation Agentic AI Foundation (AAIF) em 2026.

- **Paper:** arXiv:2501.17887 — "Docling: An Efficient Open-Source Toolkit for AI-driven Document Conversion" (Jan 2025)
- **Technical Report:** arXiv:2408.09869 (Ago 2024, v4)
- **Stars:** 37,000+ (cresceu de ~14k em Maio 2026 — continuando a crescer)
- **Licença:** Apache 2.0

### Modelos AI core (estado em 2026)

| Modelo | Função | Detalhes |
|--------|---------|----------|
| DocLayNet | Layout analysis (legado) | Detecta texto, tabelas, figuras, títulos, notas de rodapé |
| TableFormer | Table structure recognition | Células, cabeçalhos, merged cells |
| **Heron** (default desde Dez 2025) | Layout analysis de alta performance | RT-DETRv2, 78% mAP, 28ms/image (A100); +20.6–23.9% mAP vs. baseline anterior |
| **Granite-Docling-258M** (Jan 2026) | End-to-end VLM | Granite 165M LLM + SigLIP2 visual encoder; saída em DocTags; aceite em ICCV 2025 (arXiv:2503.11576) |

### DocTags — Novo formato de output (2026)

**DocTags** é o formato de markup universal desenvolvido pelo IBM Research para representação estruturada de documentos. Introduzido com o SmolDocling/Granite-Docling pipeline, aceite em ICCV 2025.

- Captura **todos os elementos** de página: tabelas, equações, figuras, código, rodapés, captions
- Preserva **relações contextuais** entre elementos e a sua localização no layout
- Optimizado para **consumo por LLMs** (legível e convertível para Markdown/JSON/HTML)
- Separa **conteúdo de layout** — melhora fidelidade em documentos com layouts complexos

**Exemplo de pipeline com DocTags:**
```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("dissertacao.pdf")

doc = result.document
# Export para formatos diferentes
markdown = doc.export_to_markdown()        # Para edição/leitura humana
json_doc = doc.export_to_dict()           # Para processamento programático
doctags = doc.export_to_doctags()         # Para RAG/LLM pipeline (2026)

# Elementos estruturados
sections = json_doc["body"]
tables = [e for e in sections if e["type"] == "table"]
references = [e for e in sections if e["type"] == "reference"]
equations = [e for e in sections if e["type"] == "equation"]
```

### Papers de referência Docling

| Paper | arXiv | Venue | Relevância |
|-------|-------|-------|-----------|
| Docling: An Efficient Open-Source Toolkit | 2501.17887 | Jan 2025 | Paper principal |
| Docling Technical Report | 2408.09869 | Ago 2024 | Pipeline técnico |
| Advanced Layout Analysis Models for Docling (Heron) | 2509.11720 | Set 2025 | Heron RT-DETRv2 |
| SmolDocling / Granite-Docling (DocTags) | 2503.11576 | Mar 2025 | DocTags + ICCV 2025 |

### Capacidades para documentos académicos
- Preserva hierarquia de secções (H1/H2/H3)
- Extrai referências como entidades estruturadas
- Reconhece equações inline e block (como imagens ou via DocTags)
- Ordena blocos por reading order (não por posição geométrica bruta)
- Integra com LangChain e LlamaIndex para pipelines RAG
- Execução 100% local (compatível com ambientes air-gapped)
- **Novo 2026:** Pipeline OpenShift Operator (Red Hat) para deployment enterprise

*Fontes: Night 1 training (2026-05-29), Cycle 2 Night 1 (2026-06-05)*
