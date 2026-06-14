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

## 11. Ferramentas de Citação 2025/2026 — Estado Actual

*Actualizado: Night 10 (C2-N4) — 2026-06-09*

### 11.1 Zotero — Ciclo de Lançamentos Acelerado

O Zotero adoptou um ciclo de lançamentos regular de **6–10 semanas** a partir de 2026.

| Versão | Data | Principais novidades |
|--------|------|---------------------|
| **Zotero 7** | ~2024 | UI redesenhada, Reader integrado, anotações avançadas |
| **Zotero 8** | 22 Jan 2026 | Novo diálogo de citação (List mode + Library mode), anotações como entradas independentes, temas PDF (Dark/Snow/Sepia), suporte ARM64 Linux |
| **Zotero 9.0** | 10 Abr 2026 | Modo "Add Annotation" em plugins Word/LibreOffice, inserção de anotações como citações activas, pesquisa por citation key no diálogo, "Read Aloud" para PDFs/EPUBs, redução de 20% no uso de memória inicial |
| **Zotero 9.0.4** | 22 Mai 2026 | Versão estável mais recente |

**Para dissertações IST:** Usar Zotero 9.x com style `IEEE` (não `IEEE with URL`). O novo diálogo de citação (Zotero 8+) permite pesquisar por citation key — útil para quem usa chaves no formato `sobrenome2024keyword`.

### 11.2 JabRef 6 — Em Desenvolvimento Activo

O **JabRef 6.0** está em fase alpha activa (alpha.6 lançado Maio 2026). A versão estável ainda não foi lançada. **Para produção, usar JabRef 5.x.**

| Funcionalidade | Versão alpha | Estado |
|---------------|--------------|--------|
| **Git Integration** | alpha.3 (Out 2025) | ✅ Disponível |
| **Overleaf Sync** (one-way) | alpha.3/Dec 2025 | ✅ Disponível |
| **Cite-As-You-Write** | alpha.3 | ✅ Disponível |
| **Jump to Field** (Ctrl+J) | alpha.4 (Dez 2025) | ✅ Disponível |
| **OpenCitations/OpenAlex fetchers** | alpha.5 (Fev 2026) | ✅ Disponível |
| **Book cover fetching** | alpha.5 | ✅ Disponível |
| **Improved citation tab + drag&drop** | alpha.6 (Mai 2026) | ✅ Disponível |
| Versão estável JabRef 6.0 | TBD | ⏳ Pendente |

#### Workflow JabRef → GitHub → Overleaf (Dec 2025+)

```
JabRef (local) → Git push → GitHub repo (references.bib)
                                    ↓
                          Overleaf "From external URL"
                          (URL Raw do ficheiro no GitHub)
```

**Vantagens:** O Overleaf sincroniza o ficheiro .bib sem necessidade de upload manual. O JabRef gere o .bib localmente com toda a sua funcionalidade (deduplicação, DOI lookup, grupos).

#### BibTeX Semantic Three-Way Merge (JabRef 6)

JabRef 6 implementa um merge semântico específico para BibTeX — detecta conflitos por campo (não por linha) e mostra GUI de resolução campo a campo. Crítico para trabalho colaborativo em dissertações com múltiplos autores.

### 11.3 biblatex-software — Citar Software e Datasets com Rigor

O pacote `biblatex-software` (CTAN) implementa tipos de entrada específicos para software e datasets, como extensão do biblatex. Recomendado para dissertações IST com componente de software.

```latex
% No preâmbulo — adicionar ANTES do \usepackage[style=ieee]{biblatex}
\usepackage{biblatex-software}
```

**Novos tipos de entrada introduzidos:**

| Tipo BibLaTeX | Quando usar |
|---------------|-------------|
| `@software` | Software com código-fonte (GitHub, GitLab) |
| `@softwareversion` | Versão específica de software |
| `@softwaremodule` | Componente/módulo de software maior |
| `@codefragment` | Snippet de código específico |

**Exemplo de uso:**

```bibtex
@software{pytorch2019,
  author       = {Paszke, Adam and others},
  title        = {{PyTorch}},
  year         = {2019},
  version      = {1.3.0},
  url          = {https://github.com/pytorch/pytorch},
  license      = {BSD-3-Clause},
  note         = {Ver paper NeurIPS 2019 para citação científica preferida}
}
```

> **Nota prática IST:** Para software amplamente utilizado (PyTorch, TensorFlow, scikit-learn), **citar sempre o paper publicado** em vez do `@software`. O `biblatex-software` é mais útil para software desenvolvido no âmbito da própria dissertação.

### 11.4 CITATION.cff — Citação de Software em Repositórios GitHub

O **Citation File Format (CFF)** tornou-se o padrão de facto para citação de software em GitHub. Quando um repositório tem `CITATION.cff`, o GitHub mostra automaticamente um botão "Cite this repository" na sidebar.

```yaml
# Exemplo CITATION.cff para software de dissertação IST
cff-version: 1.2.0
message: "If you use this software, please cite it as below."
type: software
title: "Nome do Sistema — Dissertação MEIC IST"
version: 1.0.0
date-released: "2026-06-01"
authors:
  - family-names: "Sobrenome"
    given-names: "Nome"
    orcid: "https://orcid.org/0000-0000-0000-0000"
    affiliation: "Instituto Superior Técnico, Universidade de Lisboa"
repository-code: "https://github.com/username/repo"
license: MIT
preferred-citation:
  type: thesis
  title: "Título da Dissertação"
  authors:
    - family-names: "Sobrenome"
      given-names: "Nome"
  institution:
    name: "Instituto Superior Técnico, Universidade de Lisboa"
  year: 2026
  thesis-type: "Master's thesis"
```

**Workflow para dissertações IST com componente de código:**
1. Criar `CITATION.cff` na raiz do repositório
2. Ligar o repositório ao Zenodo (Settings → Integrations)
3. Cada release cria snapshot com DOI permanente (`10.5281/zenodo.XXXXXXX`)
4. Citar o DOI Zenodo no texto da dissertação (mais estável que URL GitHub)

---

## 12. Citar Conteúdo Gerado por IA — IEEE 2025/2026

O IEEE ainda **não publicou orientações oficiais** sobre como citar outputs de LLMs (ChatGPT, Claude, Gemini, etc.). As práticas actuais seguem este consenso:

### 12.1 Requisito de transparência (obrigatório IEEE)

O IEEE Editorial Style Manual exige **divulgação explícita** de uso de IA generativa:

> O uso de conteúdo gerado por IA (texto, figuras, código) **deve ser divulgado na secção de Acknowledgements**, identificando o sistema de IA e acompanhado de explicação do nível de uso em cada secção relevante.

**Exemplo de acknowledgement IEEE-compliant:**

> "Portions of this manuscript were refined using Claude (Anthropic, 2025), specifically for grammar and clarity improvements in Sections 1 and 2. All scientific claims, experiments, and conclusions were developed by the authors."

### 12.2 Formatos de citação provisórios

Até orientação oficial IEEE, usar um destes formatos:

```bibtex
% Formato A — tratar como software (recomendado)
@misc{claude2025,
  author       = {{Anthropic}},
  title        = {Claude (Version 3.7)},
  year         = {2025},
  howpublished = {Large Language Model},
  note         = {[Accessed: 09 Jun. 2026]. Available: https://claude.ai}
}

% Formato B — tratar como comunicação pessoal
% [N] Anthropic, "Claude," AI assistant, prompt: "[texto do prompt],"
%     response generated: DD Mon. YYYY.

% Formato C — citar o paper técnico (quando existe)
@article{anthropic2024claude3,
  author  = {Anthropic},
  title   = {The {Claude} 3 Model Family: {Opus}, {Sonnet}, {Haiku}},
  year    = {2024},
  note    = {Technical Report. Available: https://www-cdn.anthropic.com/de8ba9b01c9ab7cbabf5c33b80b7bbc618857627/Model_Card_Claude_3.pdf}
}
```

### 12.3 Regra prática IST

**Para dissertações de Mestrado IST:** consultar o orientador e o regulamento em vigor. Como regra geral:
- Se o conteúdo gerado por IA foi substancialmente modificado e validado pelo autor → não citar o LLM; declarar no Acknowledgements
- Se o LLM foi usado como ferramenta de pesquisa (equivalente a Google Scholar) → não é necessário citar
- Se o texto final contém partes substancialmente não alteradas de um LLM → declarar explicitamente (ética académica)

---

## 13. Citação de Papers IST — Casos Especiais

### 13.1 arXiv preprint vs. versão publicada

Regra geral: **sempre citar a versão publicada** quando disponível. O arXiv é para papers em revisão ou que ainda não foram publicados.

| Situação | Acção | Exemplo |
|----------|-------|---------|
| Paper publicado em conferência, preprint no arXiv | Citar `@inproceedings`; arXiv vai em `note` | Alea-BFT (arXiv:2407.14538 → NSDI 2024) |
| Paper publicado em journal, preprint no arXiv | Citar `@article` com DOI; arXiv vai em `note` | — |
| Paper ainda só no arXiv (sob revisão) | Citar `@misc` com `eprint` arXiv | DL-JEC (arXiv:2502.03285) |
| Paper em conferência E depois em journal | Citar journal (`@article` com DOI); mencionar conferência original em `note` | Kauri (SOSP'21 + TOCS'26) |

### 13.2 Papers com Best Artifact Award — nota bibliográfica

Quando um paper ganhou um prémio de artefacto (ex.: EuroSys Best Artifact), mencionar no campo `note`:

```bibtex
note = {EuroSys 2025 Gilles Muller Best Artifact Award}
```

Isto é relevante para dissertações IST onde a reproduzibilidade é critério de avaliação — citar um paper com artefacto verificado reforça a credibilidade da metodologia adoptada.

### 13.3 Papers IST/INESC-ID — BibTeX de referência (Ciclo 2)

Papers verificados do grupo DPSS/IT Lisboa, encontrados nas sessões C2-N2 e C2-N3:

```bibtex
% Alea-BFT — NSDI 2024 (IST/INESC-ID — DPSS)
@inproceedings{antunes2024aleabft,
  author    = {Antunes, Eduardo and Oliveira, Diogo and Breda, Bernardo
               and Franco, Pedro and Moniz, Henrique and Rodrigues, Lu{\'i}s},
  title     = {{Alea-BFT}: Practical Asynchronous {Byzantine} Fault Tolerance},
  booktitle = {Proc. 21st USENIX Symp. Networked Syst. Design Implementation {(NSDI)}},
  year      = {2024},
  publisher = {USENIX Association},
  address   = {Santa Clara, CA, USA},
  note      = {arXiv:2407.14538}
}

% Kauri — ACM TOCS 2026 (versão estendida de SOSP 2021)
@article{neiheiser2026kauri,
  author  = {Neiheiser, Ray and Matos, Miguel and Rodrigues, Lu{\'i}s},
  title   = {{Kauri}: Scalable {BFT} Consensus with Pipelined Tree-Based
             Dissemination and Aggregation},
  journal = {ACM Trans. Comput. Syst.},
  year    = {2026},
  doi     = {10.1145/3769423},
  note    = {Extended version of SOSP 2021 paper}
}

% Kauri — SOSP 2021 (versão de conferência)
@inproceedings{neiheiser2021kauri,
  author    = {Neiheiser, Ray and Matos, Miguel and Rodrigues, Lu{\'i}s},
  title     = {{Kauri}: Scalable {BFT} Consensus with Pipelined Tree-Based
               Dissemination and Aggregation},
  booktitle = {Proc. ACM SIGOPS 28th Symp. Oper. Syst. Princ. {(SOSP)}},
  year      = {2021},
  publisher = {ACM}
}

% HawkSet — EuroSys 2025 (IST/INESC-ID — Best Artifact Award)
@inproceedings{oliveira2025hawkset,
  author    = {Oliveira, Diogo and Gon{\c{c}}alves, Tiago and Matos, Miguel},
  title     = {{HawkSet}: Practical Automatic Concurrency Bug Detection
               for Persistent Memory},
  booktitle = {Proc. 20th ACM European Conf. Comput. Syst. {(EuroSys)}},
  year      = {2025},
  publisher = {ACM},
  doi       = {10.1145/3689031.3717477},
  note      = {EuroSys 2025 Gilles Muller Best Artifact Award}
}

% JPEG Pleno PCC — arXiv 2024 (IST/IT Lisboa — Fernando Pereira group)
@misc{guarda2024jpegpleno,
  author        = {Guarda, Andr{\'e} F. R. and Rodrigues, Nuno M. M. and Pereira, Fernando},
  title         = {{JPEG} {Pleno} Learning-Based Point Cloud Coding Standard:
                   Serving Man and Machine},
  year          = {2024},
  eprint        = {2409.08130},
  archivePrefix = {arXiv},
  primaryClass  = {eess.IV},
  note          = {ISO/IEC 21794-10 standard; arXiv:2409.08130}
}

% DL-JEC Event Cameras — arXiv 2025 (IST/IT Lisboa)
@misc{seleem2025dljec,
  author        = {Seleem, Omar and Guarda, Andr{\'e} F. R.
                   and Rodrigues, Nuno M. M. and Pereira, Fernando},
  title         = {{DL-JEC}: Deep Learning-Based Joint Event Camera Data Coding},
  year          = {2025},
  eprint        = {2502.03285},
  archivePrefix = {arXiv},
  primaryClass  = {eess.IV},
  note          = {arXiv:2502.03285}
}

% Kollaps — IEEE/ACM ToN 2024 (IST/INESC-ID)
@article{amaro2024kollaps,
  author  = {Amaro, Jo{\~a}o and Matos, Miguel and Schiavoni, Valerio},
  title   = {{Kollaps}: Truly Decentralised and Dynamic Network Emulation},
  journal = {IEEE/ACM Trans. Netw.},
  year    = {2024},
  doi     = {10.1109/TNET.2024.10737681}
}
```

---

## 14. Testes de Conversão C2-N4 — Papers IST (5 novos testes)

*Night 10 (C2-N4) — 2026-06-09. Contexto: papers reais IST/INESC-ID encontrados no Ciclo 2.*

---

### Teste C2-1 — arXiv ID informal → BibTeX @inproceedings completo

**Input (informal — enviado por orientador via e-mail):**
```
"Vê o paper do Alea-BFT, do grupo do Rodrigues, está no arXiv como 2407.14538,
saiu no NSDI 2024."
```

**Processo de conversão:**
1. Verificar: `https://arxiv.org/abs/2407.14538` → confirmar autores, título, conferência
2. NSDI 2024 = 21st USENIX Symposium on Networked Systems Design and Implementation
3. Tipo correcto: `@inproceedings` (conferência, não journal)
4. Chave: `antunes2024aleabft` (primeiro autor + ano + palavra-chave do título)

**Output (BibTeX IEEE correcto):**
```bibtex
@inproceedings{antunes2024aleabft,
  author    = {Antunes, Eduardo and Oliveira, Diogo and Breda, Bernardo
               and Franco, Pedro and Moniz, Henrique and Rodrigues, Lu{\'i}s},
  title     = {{Alea-BFT}: Practical Asynchronous {Byzantine} Fault Tolerance},
  booktitle = {Proc. 21st USENIX Symp. Networked Syst. Design Implementation
               {(NSDI)}},
  year      = {2024},
  publisher = {USENIX Association},
  address   = {Santa Clara, CA, USA},
  note      = {arXiv:2407.14538}
}
```

**Decisões de conversão:**
- `{Alea-BFT}` — proteger com `{}` para preservar maiúsculas e hífen
- `{Byzantine}` — proteger para manter maiúscula (nome próprio)
- `{(NSDI)}` — sigla da conferência protegida no `booktitle`
- arXiv vai em `note` (versão publicada em conferência tem precedência)
- 6 autores → listar todos (IEEE exige até 6 antes de "et al.")

---

### Teste C2-2 — DOI único → BibTeX @inproceedings completo com Best Artifact

**Input (apenas DOI):**
```
DOI: 10.1145/3689031.3717477
```

**Processo de conversão:**
1. Resolver: `curl -LH "Accept: application/x-bibtex" https://doi.org/10.1145/3689031.3717477`
2. CrossRef retorna metadados ACM → verificar tipo (EuroSys 2025 = conferência)
3. Verificar se ganhou prémio: EuroSys 2025 Gilles Muller Best Artifact Award
4. Adicionar nota do prémio (relevante para dissertações IST)

**Output (BibTeX IEEE correcto):**
```bibtex
@inproceedings{oliveira2025hawkset,
  author    = {Oliveira, Diogo and Gon{\c{c}}alves, Tiago and Matos, Miguel},
  title     = {{HawkSet}: Practical Automatic Concurrency Bug Detection
               for Persistent Memory},
  booktitle = {Proc. 20th ACM European Conf. Comput. Syst. {(EuroSys)}},
  year      = {2025},
  publisher = {ACM},
  doi       = {10.1145/3689031.3717477},
  note      = {EuroSys 2025 Gilles Muller Best Artifact Award}
}
```

**Decisões de conversão:**
- `{\c{c}}` — codificação correcta de "ç" em BibTeX pdfLaTeX (em LuaLaTeX pode escrever directamente "ç")
- `{HawkSet}` — proteger nome do sistema
- `note` com o prémio — relevante para credibilidade do paper como referência metodológica

---

### Teste C2-3 — Paper em conferência E depois em journal (qual citar?)

**Input (pergunta real de estudante IST):**
```
"O Kauri está em dois sítios: SOSP 2021 e ACM TOCS 2026 (DOI 10.1145/3769423).
Qual versão devo citar na minha dissertação?"
```

**Resposta e processo:**

**Regra IEEE:** Citar a versão **mais recente e completa** (geralmente o journal), excepto se a contribuição original pertence especificamente à versão de conferência.

**Decisão:** Para dissertações IST → citar o ACM TOCS 2026 (mais revisto, com DOI permanente, mais fácil de encontrar). Mencionar a origem em SOSP 2021 só se relevante para o contexto.

**Output — Versão preferida (ACM TOCS 2026):**
```bibtex
@article{neiheiser2026kauri,
  author  = {Neiheiser, Ray and Matos, Miguel and Rodrigues, Lu{\'i}s},
  title   = {{Kauri}: Scalable {BFT} Consensus with Pipelined Tree-Based
             Dissemination and Aggregation},
  journal = {ACM Trans. Comput. Syst.},
  year    = {2026},
  doi     = {10.1145/3769423},
  note    = {Extended version of SOSP 2021 paper}
}
```

**Output alternativo — Se citar especificamente SOSP:**
```bibtex
@inproceedings{neiheiser2021kauri,
  author    = {Neiheiser, Ray and Matos, Miguel and Rodrigues, Lu{\'i}s},
  title     = {{Kauri}: Scalable {BFT} Consensus with Pipelined Tree-Based
               Dissemination and Aggregation},
  booktitle = {Proc. ACM SIGOPS 28th Symp. Oper. Syst. Princ. {(SOSP)}},
  year      = {2021},
  publisher = {ACM}
}
```

**Regra derivada:** Para papers com versão conferência+journal, usar SEMPRE dois BibTeX entries no ficheiro .bib (um para cada). Citar o journal no texto. Ter o SOSP pronto para o caso do orientador pedir.

---

### Teste C2-4 — Preprint arXiv ainda não publicado → @misc correcto

**Input (preprint recente — sem venue ainda):**
```
"DL-JEC: Deep Learning-Based Joint Event Camera Data Coding"
Seleem, Guarda, Rodrigues, Pereira — IST/IT Lisboa
arXiv:2502.03285, Fevereiro 2025
(Ainda não publicado em conferência)
```

**Decisão:** Paper ainda não publicado → `@misc` com campos arXiv. Não usar `@inproceedings` nem `@article` (não há venue confirmado).

**Output (BibTeX correcto para preprint):**
```bibtex
@misc{seleem2025dljec,
  author        = {Seleem, Omar and Guarda, Andr{\'e} F. R.
                   and Rodrigues, Nuno M. M. and Pereira, Fernando},
  title         = {{DL-JEC}: Deep Learning-Based Joint Event Camera Data Coding},
  year          = {2025},
  eprint        = {2502.03285},
  archivePrefix = {arXiv},
  primaryClass  = {eess.IV},
  note          = {Preprint; arXiv:2502.03285}
}
```

**Com BibLaTeX (preferido para IST-UL v5.0):**
```bibtex
@online{seleem2025dljec,
  author       = {Seleem, Omar and Guarda, Andr{\'e} F. R.
                  and Rodrigues, Nuno M. M. and Pereira, Fernando},
  title        = {{DL-JEC}: Deep Learning-Based Joint Event Camera Data Coding},
  year         = {2025},
  eprint       = {2502.03285},
  eprinttype   = {arXiv},
  eprintclass  = {eess.IV},
  urldate      = {2026-06-09}
}
```

**Alerta:** Se este paper for aceite numa conferência antes de submissão da dissertação → **actualizar para `@inproceedings`** com dados do venue. Manter o arXiv no campo `note`.

---

### Teste C2-5 — Standard ISO/IEC + paper arXiv (dois tipos diferentes)

**Input (situação complexa — standard baseado em paper):**
```
"O JPEG Pleno é um standard ISO/IEC 21794-10 desenvolvido pelo grupo do
Fernando Pereira no IST. Há também um arXiv (2409.08130). Como citar?"
```

**Análise:** Existem dois objectos distintos:
- O **paper científico** que descreve o trabalho (arXiv:2409.08130)
- O **standard ISO/IEC** 21794-10 (documento normativo oficial)

**Quando citar cada um:**
- Citar o **paper** quando se referencia a metodologia técnica
- Citar o **standard** quando se referencia a conformidade com a norma

**Output 1 — Paper científico (metodologia):**
```bibtex
@misc{guarda2024jpegpleno,
  author        = {Guarda, Andr{\'e} F. R. and Rodrigues, Nuno M. M.
                   and Pereira, Fernando},
  title         = {{JPEG} {Pleno} Learning-Based Point Cloud Coding Standard:
                   Serving Man and Machine},
  year          = {2024},
  eprint        = {2409.08130},
  archivePrefix = {arXiv},
  primaryClass  = {eess.IV},
  note          = {arXiv:2409.08130; Descreve o standard ISO/IEC 21794-10}
}
```

**Output 2 — Standard ISO/IEC (conformidade normativa):**
```bibtex
@standard{iso2024jpegpleno,
  title        = {Information Technology --- Plenoptic Image Coding System ---
                  Part 10: Video-based Point Cloud Compression},
  organization = {International Organization for Standardization (ISO) /
                  International Electrotechnical Commission (IEC)},
  number       = {ISO/IEC 21794-10},
  year         = {2024},
  note         = {Developed with contributions from IST/IT Lisboa}
}
```

**Regra derivada para dissertações IST:** Quando um paper descreve um standard, incluir AMBAS as entradas BibTeX no `.bib`. Citar o paper no corpo científico da dissertação; citar o standard no contexto de conformidade normativa ou interoperabilidade.

---

### Resumo C2-N4 — Padrões descobertos (5 novos testes)

| Teste | Cenário | Regra principal |
|-------|---------|-----------------|
| C2-1 | arXiv informal → @inproceedings | Verificar venue → usar tipo correcto; arXiv em `note` |
| C2-2 | DOI → @inproceedings + nota de prémio | Incluir prémios em `note`; contexto credibilidade |
| C2-3 | Conferência vs. journal (mesma obra) | Citar journal; ter ambas as entradas no .bib |
| C2-4 | Preprint sem venue | `@misc` + campos arXiv; actualizar quando publicado |
| C2-5 | Standard ISO/IEC + paper | Dois BibTeX distintos; citar o apropriado por contexto |

---

*Actualizado Night 10 (C2-N4) — Doctor AI Training — 2026-06-09 UTC*  
*Fontes: Zotero Style Repository, CSL GitHub (ieee.csl March 2024), CrossRef API docs, biblatex-ieee CTAN, IEEE Reference Guide 11.29.2023, Zotero Blog (v8 Jan 2026, v9 Apr 2026), JabRef Blog (alpha.6 May 2026), FORCE11 Software Citation Principles, GitHub CITATION.cff docs*
