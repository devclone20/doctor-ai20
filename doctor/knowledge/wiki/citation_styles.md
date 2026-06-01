# Estilos de Citação Científica — Padrões 2025/2026

*Actualizado: Night 4 — 2026-06-01*

---

## 1. IEEE (Padrão IST Engenharia Informática)

### 1.1 Versão actual

**IEEE Reference Guide 11.29.2023** (November 29, 2023) — versão em vigor em 2025/2026.  
O CSL oficial Zotero (`ieee.csl`) foi actualizado em **27 Março 2024** para implementar este guia.  
O `biblatex-ieee` (Joseph Wright) está na versão **1.4f** (2025-08-01, CTAN).

---

### 1.2 Formato no texto

| Uso | Formato correcto (pós-2023) |
|-----|-----------------------------|
| Referência simples | `[1]` |
| Múltiplas sequenciais | `[1], [2], [3]` ← **não** `[1]–[3]` (mudança 2023) |
| Múltiplas não-sequenciais | `[1], [4], [7]` |
| Com página específica | `[1, p. 45]` |
| Integrado no texto | `Smith et al. [1] demonstraram que...` |
| Sem et al. (pós-2023) | Até 6 autores: listar todos. 7+: `Primeiro Autor et al.` |

> **⚠️ Mudança 2023 documentada:** O IEEE Reference Guide 11.29.2023 eliminou a compressão de ranges no texto. `[1]–[3]` é agora substituído por `[1], [2], [3]`. O Zotero CSL actualizado em Março 2024 já implementa esta regra. Verificar com o orientador se o departamento tem guia local diferente.

---

### 1.3 Formato na bibliografia — todos os tipos

#### Artigo em journal:
```
[N] A. B. Sobrenome, "Título do artigo," Nome do Journal, vol. X, no. Y, pp. XX–YY, Mês. Ano, doi: XX.XXXX/XXXXX.
```

**Exemplo verificado:**
```
[1] Y. LeCun, Y. Bengio, and G. Hinton, "Deep learning," Nature, vol. 521, no. 7553, pp. 436–444, May 2015, doi: 10.1038/nature14539.
```

#### Artigo em conferência (inproceedings):
```
[N] A. B. Sobrenome, "Título," in Proc. Nome da Conferência (SIGLA), Cidade, País, Ano, pp. XX–YY.
```

**Exemplo verificado:**
```
[1] H. B. McMahan, E. Moore, D. Ramage, S. Hampson, and B. Agüera y Arcas, "Communication-efficient learning of deep networks from decentralized data," in Proc. 20th Int. Conf. Artif. Intell. Statist. (AISTATS), Fort Lauderdale, FL, USA, 2017, pp. 1273–1282.
```

#### Livro:
```
[N] A. B. Sobrenome, Título do Livro, Xª ed. Cidade: Editora, Ano.
```

#### Capítulo de livro:
```
[N] A. B. Sobrenome, "Título do capítulo," in Título do Livro, A. Editor, Ed. Cidade: Editora, Ano, pp. XX–YY.
```

#### Dissertação / Tese IST:
```
[N] A. B. Sobrenome, "Título," M.S. thesis, Dep. Eng. Inform. Computadores, IST — Univ. Lisboa, Lisboa, Portugal, Ano.
[N] A. B. Sobrenome, "Título," Ph.D. dissertation, Dep. Eng. Inform. Computadores, IST — Univ. Lisboa, Lisboa, Portugal, Ano.
```

#### Relatório técnico:
```
[N] A. B. Sobrenome, "Título," Nome da Empresa/Inst., Cidade, Rep. Técnico n.º XX, Ano.
```

#### Recurso online / página web:
```
[N] A. B. Sobrenome, "Título," Nome do Site, Mês. Ano. [Online]. Available: URL. [Accessed: DD Mon. YYYY].
```

#### Preprint arXiv:
```
[N] A. B. Sobrenome, "Título," arXiv preprint arXiv:YYMM.NNNNN, Ano.
```

**Nota:** Quando o paper foi publicado em conferência ou journal, citar a versão publicada, não o preprint.

---

### 1.4 Tipos especiais IEEE 2025 — Datasets, Software, Standards

#### Dataset (com DOI — recomendado):
```
[N] A. B. Sobrenome, "Nome do Dataset," Repositório/Organização, Ano. doi: XX.XXXX/XXXXX. [Accessed: DD Mon. YYYY].
```

**Exemplo:**
```
[1] A. Krizhevsky, "CIFAR-10 and CIFAR-100 datasets," Canadian Institute for Advanced Research, 2009. [Online]. Available: https://www.cs.toronto.edu/~kriz/cifar.html.
```

**Regra:** Se o dataset tem um paper dedicado (ex.: ImageNet, MNIST, COCO), citar o paper, não o website.

#### Software com paper (preferido):
```
[N] A. B. Sobrenome, "Nome do Software (vX.Y)," in Proc. Conf., Ano, pp. XX–YY.
```

**Exemplo — PyTorch (citar o paper NeurIPS, não o GitHub):**
```
[1] A. Paszke et al., "PyTorch: An imperative style, high-performance deep learning library," in Advances in Neural Information Processing Systems (NeurIPS), 2019, vol. 32.
```

#### Software sem paper (GitHub + Zenodo DOI):
```
[N] A. B. Sobrenome, Nome do Software (Versão X.Y). Zenodo, Ano. doi: XX.XXXX/XXXXX. [Online]. Available: URL.
```

**Best practice:** Publicar no Zenodo via integração GitHub → cada release obtém DOI permanente e citable.  
Adicionar `CITATION.cff` ao repositório → GitHub mostra botão "Cite this repository".

#### Standard / Norma IEEE:
```
[N] IEEE, Título da Norma, IEEE Standard XXX-AAAA, Ano.
```

---

## 2. BibTeX — Boas Práticas 2025

### 2.1 Entry types IEEE/IEEEtran (BibTeX clássico)

| Entry type | Quando usar | Campos obrigatórios |
|------------|-------------|---------------------|
| `@article` | Journal paper | `author, title, journal, year` + `volume, pages` |
| `@inproceedings` | Conference paper | `author, title, booktitle, year` + `pages` |
| `@book` | Livro | `author/editor, title, publisher, year` |
| `@incollection` | Capítulo de livro | `author, title, booktitle, publisher, year` |
| `@mastersthesis` | Tese de Mestrado | `author, title, school, year` |
| `@phdthesis` | Tese de Doutoramento | `author, title, school, year` |
| `@techreport` | Relatório técnico | `author, title, institution, year` |
| `@misc` | Tudo o resto (software, dataset, web) | `author/howpublished/note` conforme disponível |
| `@patent` | Patente (IEEEtran específico) | `author, title, nationality, number, year` |
| `@electronic` | Recurso online (IEEEtran específico) | `author/org, title, url` |
| `@standard` | Norma/Standard (IEEEtran específico) | `title, organization, number, year` |

### 2.2 Entry types BibLaTeX (IST templates 2025: NOVAthesis + IST-UL v5.0)

Ambos os templates IST usam **BibLaTeX + Biber**. O BibLaTeX suporta tipos adicionais:

| Entry type BibLaTeX | Quando usar |
|---------------------|-------------|
| `@online` | Recursos web (substitui `@electronic`) |
| `@software` | Software sem paper publicado |
| `@dataset` | Dataset sem paper publicado |
| `@report` | Relatório técnico (substitui `@techreport`) |
| `@thesis` | Qualquer tipo de tese (com campo `type=`) |

### 2.3 Convenções de chaves BibTeX — padrão recomendado

```
{sobrenome}{ano}{palavrachave}
```

**Exemplos:**
```
vaswani2017attention    ← Vaswani et al. 2017, Attention Is All You Need
lecun2015deeplearning   ← LeCun et al. 2015, Deep Learning (Nature)
mcmahan2017fedavg       ← McMahan et al. 2017, FedAvg (AISTATS)
kingma2015adam          ← Kingma & Ba 2015, Adam
paszke2019pytorch       ← Paszke et al. 2019, PyTorch (NeurIPS)
```

**Regras:**
- Tudo em minúsculas, sem espaços, sem acentos
- Usar a primeira palavra significativa do título (não "a", "the", "an", "on")
- Para múltiplos trabalhos do mesmo autor+ano: `vaswani2017a`, `vaswani2017b`
- Para autores com hífens: `van_den_oord2016` → `vandenoord2016`

### 2.4 Encoding e caracteres especiais

```bibtex
% Acentos em BibTeX clássico (pdfLaTeX):
{\'e}   → é       {\`e}  → è     {\^e}  → ê
{\~n}   → ñ       {\"o}  → ö     {\c c} → ç
{\L}    → Ł       {\o}   → ø     {\ss}  → ß

% Com LuaLaTeX/XeLaTeX (templates IST 2025): UTF-8 directo
% Escrever directamente: é, ç, ü, ñ
% Mas proteger: {McMahon} (capital M protegida de lowercase)

% Proteger maiúsculas em títulos:
title = {{BERT}: Pre-training of Deep Bidirectional Transformers}
title = {Deep Learning for {NLP}}
% Sem protecção, BibTeX converte para minúsculas conforme o style
```

### 2.5 Campos especiais importantes

```bibtex
% DOI — sempre incluir quando disponível
doi = {10.1038/nature14539},

% arXiv — como nota (BibTeX clássico) ou campo nativo (BibLaTeX)
note = {arXiv:1706.03762},           % BibTeX clássico
eprint = {1706.03762},               % BibLaTeX
eprinttype = {arXiv},                % BibLaTeX
eprintclass = {cs.LG},               % BibLaTeX (opcional)

% URL + data de acesso (para recursos online)
url = {https://...},
urldate = {2026-06-01},              % BibLaTeX
note = {[Accessed: 01 Jun. 2026]},   % BibTeX clássico

% Versão de software
version = {2.1.0},

% Para @misc de dataset/software
howpublished = {\url{https://github.com/...}},
```

---

## 3. BibLaTeX + Biber — Configuração IST 2025

### 3.1 Setup para IST-UL v5.0 e NOVAthesis

```latex
% No preâmbulo (ambos os templates já configuram, mas para referência):
\usepackage[
  backend   = biber,          % Biber, não BibTeX clássico
  style     = ieee,           % biblatex-ieee v1.4f (2025-08-01)
  sortcites = false,          % Manter ordem de citação
  sorting   = none,           % Ordenação por ordem de citação
  maxbibnames = 6,            % IEEE: listar todos até 6 autores
  minbibnames = 1,            % Com 7+: mostrar 1 + "et al."
  doi       = true,
  url       = true,
  eprint    = true,
]{biblatex}

\addbibresource{references.bib}
```

### 3.2 Compilação correcta

```bash
# Ordem obrigatória para resolver referências cruzadas:
lualatex dissertacao.tex
biber dissertacao
lualatex dissertacao.tex
lualatex dissertacao.tex

# Ou com latexmk (automatiza tudo):
latexmk -lualatex -bibtex dissertacao.tex
```

### 3.3 Citar no texto

```latex
\cite{vaswani2017attention}          % [1]
\cite{vaswani2017attention,mcmahan2017fedavg}   % [1], [2]  (pós-2023: sem range)
\cite[p.~45]{lecun2015deeplearning}  % [1, p. 45]
\textcite{lecun2015deeplearning}     % LeCun et al. [1]
\parencite{lecun2015deeplearning}    % [1]
```

---

## 4. DOI Resolution Automático

### 4.1 CrossRef API — métodos verificados

```bash
# Método 1: CrossRef transform API (mais fiável, retorna BibTeX limpo)
curl -L "https://api.crossref.org/works/10.1038/nature14539/transform/application/x-bibtex"

# Método 2: doi.org content negotiation (fallback)
curl -LH "Accept: application/x-bibtex" "https://doi.org/10.1038/nature14539"

# Método 3: CrossRef REST API (retorna JSON, mais controlo)
curl "https://api.crossref.org/works/10.1038/nature14539"
```

**User-Agent obrigatório:** A CrossRef solicita identificação nas chamadas à API para monitorização de abuso.

### 4.2 Python — função de resolução DOI → BibTeX

```python
import requests

def doi_to_bibtex(doi: str, email: str = "user@example.com") -> str:
    """
    Resolve um DOI para BibTeX via CrossRef API.
    
    Tenta 2 métodos por ordem de fiabilidade.
    email: usado no User-Agent (CrossRef Polite Pool — mais rápido)
    """
    # Normalizar DOI
    doi = doi.strip()
    for prefix in ("https://doi.org/", "http://doi.org/", "doi:"):
        if doi.startswith(prefix):
            doi = doi[len(prefix):]
    
    headers = {
        "User-Agent": f"DoctorAI/1.0 (research tool; mailto:{email})"
    }
    
    # Método 1 — CrossRef transform API
    url1 = f"https://api.crossref.org/works/{doi}/transform/application/x-bibtex"
    try:
        r = requests.get(url1, headers=headers, timeout=15)
        if r.status_code == 200 and r.text.strip().startswith("@"):
            return r.text.strip()
    except requests.RequestException:
        pass
    
    # Método 2 — doi.org content negotiation
    url2 = f"https://doi.org/{doi}"
    try:
        r = requests.get(
            url2,
            headers={**headers, "Accept": "application/x-bibtex"},
            timeout=15,
            allow_redirects=True
        )
        if r.status_code == 200 and r.text.strip().startswith("@"):
            return r.text.strip()
    except requests.RequestException:
        pass
    
    return f"% ERRO: DOI não resolvido — {doi}\n% Verificar manualmente: https://doi.org/{doi}"


def normalise_bibtex_key(bibtex: str, preferred_key: str = None) -> str:
    """
    Substitui a chave auto-gerada pela CrossRef por uma chave normalizada.
    preferred_key: chave no formato {sobrenome}{ano}{palavra} (ex: vaswani2017attention)
    """
    if not preferred_key or not bibtex.startswith("@"):
        return bibtex
    import re
    return re.sub(r"(@\w+\{)[^,]+", r"\g<1>" + preferred_key, bibtex, count=1)
```

### 4.3 Ferramentas de resolução DOI

| Ferramenta | Tipo | Comando / Uso |
|------------|------|---------------|
| **crossrefware** (CTAN) | LaTeX | `bbl2bib`, `getbib` — integrado com LaTeX workflow |
| **habanero** (PyPI) | Python | `from habanero import cn; cn.content_negotiation(ids="10.xxx", format="bibtex")` |
| **doi2bib3** (PyPI) | Python CLI | `doi2bib 10.1038/nature14539` |
| **Underleaf DOI to BibTeX** | Web | Interface web gratuita |
| **doi.org** | Web/API | `curl -LH "Accept: application/x-bibtex" https://doi.org/10.xxx` |

### 4.4 Verificação pós-resolução — checklist obrigatório

Após obter BibTeX via DOI, verificar sempre:

- [ ] Tipo de entrada correcto (`@article` vs `@inproceedings` vs `@misc`)
- [ ] Nomes de autores completos (CrossRef às vezes retorna iniciais apenas)
- [ ] Título com capitalização correcta (proteger nomes próprios e siglas com `{}`)
- [ ] Volume, número, páginas presentes para journals
- [ ] DOI incluído no campo `doi`
- [ ] Chave normalizada para o padrão do projecto

---

## 5. Zotero CSL IEEE — Estado 2025/2026

### 5.1 Versão actual

- **Ficheiro:** `ieee.csl` no repositório `citation-style-language/styles`
- **Última actualização:** 27 Março 2024
- **Implementa:** IEEE Reference Guide **version 11.29.2023**
- **CSL version:** 1.0.2

### 5.2 Variantes disponíveis no Zotero Style Repository

| Estilo | Quando usar |
|--------|-------------|
| `IEEE` | Padrão — ordem de citação, numérico |
| `IEEE with URL` | Inclui URLs em todos os tipos (não só online) |
| `IEEE alphabetic` | Ordem alfabética (não padrão IEEE, raramente aceite) |
| `IEEE Access` | Variante para o journal IEEE Access |

**Para IST dissertações:** usar `IEEE` (sem URL, salvo instrução contrária do orientador).

### 5.3 Mudanças no IEEE Reference Guide 11.29.2023

Mudanças documentadas implementadas no CSL (Março 2024):

| Mudança | Antes (pré-2023) | Depois (2023+) |
|---------|-----------------|----------------|
| Ranges de citação | `[1]–[3]` | `[1], [2], [3]` — sem compressão |
| Contagem de autores | et al. após 3 | et al. após 6 (lista todos até 6) |
| Blogs / Notícias | `@misc` genérico | Tipos próprios (Blog Post, News Article) |
| Obras traduzidas | Sem norma clara | Formato específico com `[Trans.]` |
| Standards | Sem tipo dedicado | Tipo Standard com itálico no título |

### 5.4 Limitações conhecidas do Zotero CSL (2025)

- O tipo "Standard" (norma IEEE) não é reconhecido correctamente — Zotero usa fallback sem itálico no título
- Blogs e News Articles requerem tipos Zotero específicos que nem sempre existem
- Algumas universidades têm interpretações locais do guia IEEE que conflituam com o CSL

**Resolução:** Para submissão a conferências/journals IEEE, verificar sempre o guia de formatação específico do venue (alguns têm `ieee.cls` próprio com regras adicionais).

---

## 6. Teste — 5 Citações Formato Misto → BibTeX Puro

*Night 4 — execução do teste de conversão. Apenas citações verificadas.*

### Teste 1 — APA 7 → BibTeX @inproceedings

**Input (APA 7):**
```
McMahan, H. B., Moore, E., Ramage, D., Hampson, S., & Agüera y Arcas, B. (2017). Communication-efficient learning of deep networks from decentralized data. In Proceedings of the 20th International Conference on Artificial Intelligence and Statistics (Vol. 54, pp. 1273–1282). PMLR.
```

**Output (BibTeX IEEE correcto):**
```bibtex
@inproceedings{mcmahan2017fedavg,
  author    = {McMahan, H. Brendan and Moore, Eider and Ramage, Daniel
               and Hampson, Seth and {Ag{\"{u}}era y Arcas}, Blaise},
  title     = {Communication-Efficient Learning of Deep Networks
               from Decentralized Data},
  booktitle = {Proc. 20th Int. Conf. Artif. Intell. Statist. {(AISTATS)}},
  series    = {Proceedings of Machine Learning Research},
  volume    = {54},
  pages     = {1273--1282},
  year      = {2017},
  note      = {arXiv:1602.05629}
}
```

**Decisões de conversão:**
- APA usa "(Vol. 54, pp. 1273–1282)" → BibTeX: `volume = {54}, pages = {1273--1282}` (duplo hífen)
- Nome próprio "Agüera y Arcas" com ü: `{Ag{\"{u}}era y Arcas}` (protegido com `{}` para não ser tratado como sobrenome simples)
- Título com capitalização protegida para nomes de conferência: `{(AISTATS)}`
- Adicionado `note = {arXiv:1602.05629}` (informação complementar, verificada)

---

### Teste 2 — Vancouver → BibTeX @inproceedings

**Input (Vancouver):**
```
1. Vaswani A, Shazeer N, Parmar N, Uszkoreit J, Jones L, Gomez AN, Kaiser Ł, Polosukhin I. Attention is all you need. Adv Neural Inf Process Syst. 2017;30.
```

**Output (BibTeX IEEE correcto):**
```bibtex
@inproceedings{vaswani2017attention,
  author    = {Vaswani, Ashish and Shazeer, Noam and Parmar, Niki
               and Uszkoreit, Jakob and Jones, Llion and Gomez, Aidan N.
               and Kaiser, {\L}ukasz and Polosukhin, Illia},
  title     = {Attention Is All You Need},
  booktitle = {Advances in Neural Information Processing Systems {(NeurIPS)}},
  volume    = {30},
  year      = {2017},
  note      = {arXiv:1706.03762}
}
```

**Decisões de conversão:**
- Vancouver usa iniciais: `Vaswani A` → BibTeX: `Vaswani, Ashish` (nomes completos onde verificáveis)
- Vancouver usa "et al." após primeiro autor: BibTeX lista TODOS os autores (IEEE exige até 6)
- `{\L}ukasz` — Ł polaco codificado correctamente para pdfLaTeX; com LuaLaTeX pode ser escrito directamente
- "Adv Neural Inf Process Syst" (abreviatura Vancouver) → `Advances in Neural Information Processing Systems` (BibTeX usa nome completo)
- `volume = {30}` — NeurIPS numera por volume do proceedings

---

### Teste 3 — Descrição natural → BibTeX @inproceedings

**Input (linguagem natural):**
```
"O paper do optimizador Adam, de Kingma e Ba, apresentado na ICLR 2015, disponível no arXiv como 1412.6980"
```

**Output (BibTeX IEEE correcto):**
```bibtex
@inproceedings{kingma2015adam,
  author    = {Kingma, Diederik P. and Ba, Jimmy Lei},
  title     = {Adam: {A} Method for Stochastic Optimization},
  booktitle = {3rd Int. Conf. Learning Representations {(ICLR)}},
  year      = {2015},
  note      = {arXiv:1412.6980}
}
```

**Decisões de conversão:**
- "Kingma e Ba" → `Kingma, Diederik P. and Ba, Jimmy Lei` (nomes completos via arXiv)
- Título completo recuperado via arXiv:1412.6980 (verificado)
- `{A}` no título protege o artigo "A" de ser convertido para minúscula
- ICLR não tem número de páginas padronizado nos proceedings antigos → omitido
- `@inproceedings` correcto: ICLR é uma conferência com proceedings

---

### Teste 4 — Citação incompleta → BibTeX @article (com campos completados)

**Input (incompleto):**
```
LeCun, Bengio, Hinton, "Deep learning", Nature 2015, vol 521
```

**Output (BibTeX IEEE correcto — campos completados):**
```bibtex
@article{lecun2015deeplearning,
  author  = {LeCun, Yann and Bengio, Yoshua and Hinton, Geoffrey E.},
  title   = {Deep Learning},
  journal = {Nature},
  volume  = {521},
  number  = {7553},       % Completado — não estava no input
  pages   = {436--444},   % Completado — não estava no input
  month   = may,
  year    = {2015},
  doi     = {10.1038/nature14539}  % Completado — não estava no input
}
```

**Campos adicionados (não estavam no input):**
| Campo | Valor | Fonte |
|-------|-------|-------|
| `number` | 7553 | doi.org/10.1038/nature14539 |
| `pages` | 436--444 | CrossRef / Nature |
| `month` | may | doi.org |
| `doi` | 10.1038/nature14539 | CrossRef (verificado) |

**Nota:** Esta é uma das situações onde `doi_to_bibtex("10.1038/nature14539")` resolve todos os campos automaticamente. Sempre usar DOI resolution antes de completar manualmente.

---

### Teste 5 — Referência de software (GitHub informal) → BibTeX correcto

**Input (informal):**
```
PyTorch, Facebook AI Research, pytorch.org, 2019, github.com/pytorch/pytorch
```

**Análise:** PyTorch tem um paper oficial NeurIPS 2019 — usar SEMPRE o paper, não o GitHub.

**Output correcto (BibTeX IEEE — citar o paper, não o repo):**
```bibtex
@inproceedings{paszke2019pytorch,
  author    = {Paszke, Adam and Gross, Sam and Massa, Francisco
               and Lerer, Adam and Bradbury, James and Chanan, Gregory
               and Killeen, Trevor and Lin, Zeming and Gimelshein, Natalia
               and Antiga, Luca and Desmaison, Alban and Kopf, Andreas
               and Yang, Edward and DeVito, Zachary and Raison, Martin
               and Tejani, Alykhan and Chilamkurthy, Sasank and Steiner, Benoit
               and Fang, Lu and Bai, Junjie and Chintala, Soumith},
  title     = {{PyTorch}: An Imperative Style, High-Performance Deep Learning Library},
  booktitle = {Advances in Neural Information Processing Systems {(NeurIPS)}},
  volume    = {32},
  year      = {2019}
}
```

**Lição crítica:** Quando software de referência (PyTorch, TensorFlow, scikit-learn, Hugging Face) tem um paper publicado, citar SEMPRE o paper. Citar o GitHub ou pytorch.org directamente só é aceitável se o software não tiver paper ou se se precisar de citar uma versão específica.

**Se não houvesse paper (software hipotético sem publicação):**
```bibtex
@misc{pytorch2019github,
  author       = {{PyTorch Contributors}},
  title        = {{PyTorch}: An Open Source Machine Learning Framework},
  year         = {2019},
  version      = {1.3.0},
  howpublished = {\url{https://github.com/pytorch/pytorch}},
  note         = {[Accessed: 01 Jun. 2026]}
}
```

---

### Resumo dos testes — padrões descobertos

| Teste | Formato origem | Problema principal | Regra aprendida |
|-------|---------------|-------------------|-----------------|
| 1 (APA→BibTeX) | APA 7 | Encoding de caracteres especiais | Proteger nomes com caracteres especiais em `{}` |
| 2 (Vancouver→BibTeX) | Vancouver | Nomes abreviados e "et al." | Recuperar nomes completos; nunca usar "et al." no .bib |
| 3 (natural→BibTeX) | Linguagem natural | Recuperar dados em falta | arXiv ID → abstract page → lista de autores completa |
| 4 (incompleto→BibTeX) | Parcial | Campos em falta | Usar DOI resolution antes de completar manualmente |
| 5 (software→BibTeX) | GitHub informal | Tipo errado de citação | Verificar se existe paper; preferir `@inproceedings` a `@misc` |

---

## 7. APA 7ª Edição

### Formato no texto:
- (Sobrenome, Ano)
- (Sobrenome & Sobrenome, Ano)
- (Sobrenome et al., Ano) — 3+ autores
- Integrado: Smith e Jones (2023) demonstraram...

### Formato na bibliografia:

#### Artigo:
```
Sobrenome, A. B., & Sobrenome, C. D. (Ano). Título do artigo. Nome do Journal, Volume(Número), pp–pp. https://doi.org/XXXX
```

#### Livro:
```
Sobrenome, A. B. (Ano). Título do livro (Xª ed.). Editora.
```

#### Capítulo:
```
Sobrenome, A. B. (Ano). Título do capítulo. In A. Editor & B. Editor (Eds.), Título do livro (pp. XX–YY). Editora.
```

#### Software (APA 7):
```
Sobrenome, A. B., & Sobrenome, C. D. (Ano). Nome do Software (Versão X.Y) [Computer software]. Nome da organização. https://doi.org/...
```

#### Dataset (APA 7):
```
Sobrenome, A. B. (Ano). Título do dataset [Dataset]. Nome do repositório. https://doi.org/...
```

---

## 8. Vancouver (Biomédico)

### Formato no texto:
- Número sobrescrito: texto¹, texto¹˒²
- Numeração por ordem de aparecimento

### Formato na bibliografia:
```
1. Sobrenome AB, Sobrenome CD. Título do artigo. Nome Journal. Ano;Volume(Número):pp-pp.
```

---

## 9. Identificadores de publicações

### DOI (Digital Object Identifier):
- Formato: `https://doi.org/10.XXXX/XXXXXX`
- CrossRef API: `https://api.crossref.org/works/10.XXXX/XXXXXX`
- DOI → BibTeX: `https://api.crossref.org/works/10.XXXX/XXXXXX/transform/application/x-bibtex`

### arXiv ID:
- Formato: `arXiv:YYMM.NNNNN` (ex.: `arXiv:1706.03762`)
- URL: `https://arxiv.org/abs/1706.03762`
- **Regra:** Se o paper foi publicado em conferência/journal, citar a versão publicada; o arXiv entra como `note`

### Zenodo DOI (datasets e software):
- Prefixo: `10.5281/zenodo.XXXXXXX`
- Integração GitHub: ligar repo ao Zenodo → cada release cria snapshot com DOI
- Formato URL: `https://zenodo.org/records/XXXXXXX`

### DataCite (datasets académicos):
- API: `https://api.datacite.org/dois/10.XXXX/XXXXX`
- Suporte BibTeX via content negotiation (similar CrossRef)

### OpenAlex:
- Alternativa gratuita ao CrossRef para resolução de metadados
- API: `https://api.openalex.org/works/https://doi.org/10.XXXX/XXXXX`

---

## 10. Ferramentas de Gestão Bibliográfica 2025

| Ferramenta | Tipo | Pontos fortes | Uso recomendado |
|------------|------|---------------|-----------------|
| **Zotero** | Desktop + plugin Word/LibreOffice | Captura automática, CSL para todos os estilos, grupo colaborativo | Gestão bibliográfica principal |
| **JabRef** | Desktop GUI para .bib | Deduplicação, crossref lookup, grupos | Manutenção de ficheiros .bib grandes |
| **habanero** (Python) | CLI / library | CrossRef API nativo, format bibtex | Scripts de resolução automática |
| **doi2bib3** (Python) | CLI | Simples, fallback múltiplo | Resolução rápida de DOIs |
| **crossrefware** (CTAN) | LaTeX | Integração nativa LaTeX | Verificação de .bib em projecto LaTeX |
| **Underleaf** | Web | Interface gráfica DOI→BibTeX | Conversões únicas sem instalação |
| **Semantic Scholar API** | API | Gratuita, ML papers, citações | Papers de ML/DL sem DOI CrossRef |

### Exemplo BibTeX canónico — 5 papers fundamentais ML (verificados)

```bibtex
@article{lecun2015deeplearning,
  author  = {LeCun, Yann and Bengio, Yoshua and Hinton, Geoffrey E.},
  title   = {Deep Learning},
  journal = {Nature},
  volume  = {521},
  number  = {7553},
  pages   = {436--444},
  month   = may,
  year    = {2015},
  doi     = {10.1038/nature14539}
}

@inproceedings{vaswani2017attention,
  author    = {Vaswani, Ashish and Shazeer, Noam and Parmar, Niki
               and Uszkoreit, Jakob and Jones, Llion and Gomez, Aidan N.
               and Kaiser, {\L}ukasz and Polosukhin, Illia},
  title     = {Attention Is All You Need},
  booktitle = {Advances in Neural Information Processing Systems {(NeurIPS)}},
  volume    = {30},
  year      = {2017},
  note      = {arXiv:1706.03762}
}

@inproceedings{mcmahan2017fedavg,
  author    = {McMahan, H. Brendan and Moore, Eider and Ramage, Daniel
               and Hampson, Seth and {Ag{\"{u}}era y Arcas}, Blaise},
  title     = {Communication-Efficient Learning of Deep Networks
               from Decentralized Data},
  booktitle = {Proc. 20th Int. Conf. Artif. Intell. Statist. {(AISTATS)}},
  series    = {Proceedings of Machine Learning Research},
  volume    = {54},
  pages     = {1273--1282},
  year      = {2017},
  note      = {arXiv:1602.05629}
}

@inproceedings{kingma2015adam,
  author    = {Kingma, Diederik P. and Ba, Jimmy Lei},
  title     = {Adam: {A} Method for Stochastic Optimization},
  booktitle = {3rd Int. Conf. Learning Representations {(ICLR)}},
  year      = {2015},
  note      = {arXiv:1412.6980}
}

@inproceedings{paszke2019pytorch,
  author    = {Paszke, Adam and Gross, Sam and Massa, Francisco
               and Lerer, Adam and Bradbury, James and Chanan, Gregory
               and Killeen, Trevor and Lin, Zeming and Gimelshein, Natalia
               and Antiga, Luca and Desmaison, Alban and Kopf, Andreas
               and Yang, Edward and DeVito, Zachary and Raison, Martin
               and Tejani, Alykhan and Chilamkurthy, Sasank and Steiner, Benoit
               and Fang, Lu and Bai, Junjie and Chintala, Soumith},
  title     = {{PyTorch}: An Imperative Style, High-Performance Deep Learning Library},
  booktitle = {Advances in Neural Information Processing Systems {(NeurIPS)}},
  volume    = {32},
  year      = {2019}
}
```

---

*Actualizado Night 4 — Doctor AI Training — 2026-06-01 UTC*  
*Fontes: Zotero Style Repository, CSL GitHub (ieee.csl March 2024), CrossRef API docs, biblatex-ieee CTAN, IEEE Reference Guide 11.29.2023 (via Zotero forums), Citation File Format spec*
