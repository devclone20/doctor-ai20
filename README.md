<p align="center">
  <img src="docs/assets/hero.svg" width="100%" alt="doctor-ai20 — three Claude Code agents in one repository, one of which also ships a runtime">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.11%2B-6ea8ff?style=flat-square" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/package-doctor--agent%20v1.0.0-8b949e?style=flat-square" alt="doctor-agent v1.0.0">
  <img src="https://img.shields.io/badge/anthropic%20SDK-0.54%2B-6ea8ff?style=flat-square" alt="Anthropic SDK 0.54+">
  <img src="https://img.shields.io/badge/agents-doctor%20%C2%B7%20hacker%20%C2%B7%20rider-b18bf5?style=flat-square" alt="Three agents: doctor, hacker, rider">
  <img src="https://img.shields.io/badge/memory-SQLite%20%2B%20FTS5-6fb7d9?style=flat-square" alt="SQLite + FTS5 memory">
  <img src="https://img.shields.io/badge/pre--commit-gitleaks%20%C2%B7%20bandit-f0a14a?style=flat-square" alt="pre-commit: gitleaks, bandit">
</p>

# doctor-ai20

Three Claude Code agent definitions — **Doctor**, **Hacker** and **Rider** — living in one
repository. Each is a self-contained persona file that installs as a Claude Code skill.
One of them, Doctor, is also an installable Python package with its own CLI, tool loop
and persistent memory.

**Doctor is academic, not medical.** It is an academic supervisor for engineering
coursework: dissertations, scientific papers, citations and literature review, held to
the standards of Instituto Superior Técnico (IST) Lisboa. It gives no medical advice and
makes no clinical claims.

---

## The three agents

<p align="center">
  <img src="docs/assets/01-agents.svg" width="100%" alt="The three persona files: Doctor (academic supervisor), Hacker (defensive security review) and Rider (mission orchestrator), with what each one covers">
</p>

### Doctor — academic research and dissertation agent

An elite academic supervisor specialised in IST Lisboa standards. Writes dissertations
(BSc / MSc / PhD), scientific papers (IEEE / ACM / Springer), reviews and annotates
academic work, and researches references across arXiv, Semantic Scholar, OpenAlex,
PubMed, IST Scholar and CrossRef.

**Domains:** Machine Learning · Deep Learning · AI · Cloud Architecture
**Output:** Markdown and LaTeX (IST template v5.0, LuaLaTeX)
**Citations:** IEEE · APA 7th · BibTeX

### Hacker — pre-publication security review

A **defensive** reviewer. It reads a codebase before it is published or deployed and
reports what should not leave the building: hardcoded secrets, weak `.gitignore` rules,
credentials in git history, vulnerable dependencies, and OWASP Top 10 exposure. Its
output is a findings report with severities — CRITICAL blocks publication. It hardens;
it does not attack.

**Standards:** OWASP Top 10 2025 · OWASP Secure Headers · Mozilla Web Security
**Covers:** secret scanning · `.gitignore` hygiene · git history · dependency and
supply-chain audit · SBOM and SARIF reporting · HTTP security headers

### Rider — senior orchestration agent (v2.0)

Decomposes a mission into a task DAG, dispatches specialist agents in the right order,
enforces quality gates between waves, and synthesises the results. Its roster is
`architect`, `engineer`, `designer`, `validator`, `qa`, `ingestor` and `hacker`.

**Methodology:** requirements → spec → architecture → scaffold → implement → test →
secure → deploy → docs
**Modules:** state machine · section DAG · per-agent token budget · reproducibility
manifest · prompt-injection guard

### Installing them as Claude Code skills

```bash
cp doctor.md ~/.claude/skills/doctor.md
cp hacker.md ~/.claude/skills/hacker.md
cp rider.md  ~/.claude/skills/rider.md
```

Then invoke `/doctor`, `/hacker` or `/rider` inside Claude Code.

---

## Doctor as a standalone CLI

<p align="center">
  <img src="docs/assets/02-session.svg" width="100%" alt="One session of the doctor CLI: doctor chat, initialize(), system prompt assembly, the streaming tool loop, and end_session() synthesis">
</p>

```bash
pip install -e .
export ANTHROPIC_API_KEY=sk-...   # or put it in a local .env
doctor status
```

| Command | What it does |
|---|---|
| `doctor chat` | Interactive streamed session, persistent memory on by default |
| `doctor write` | Writes a full dissertation or one `--section`, in Markdown or LaTeX |
| `doctor template` | Prints or saves the IST-DEI structure for `bsc`, `msc` or `phd` |
| `doctor review` | Structured review of a file: structure, citations, language, technical |
| `doctor cite` | Searches references, or formats a `--doi` in IEEE / APA / BibTeX |
| `doctor search` | Direct query against the academic sources |
| `doctor ingest` | Indexes papers or a URL into the local knowledge base |
| `doctor status` | Counts of wiki pages, papers, sessions and observations |
| `doctor memory` | Lists sessions, searches the knowledge base, lists indexed papers |

Every turn runs against the Anthropic Messages API with 11 tools bound, streams text
back as it arrives, and stops after at most 15 tool iterations. The model is a variable,
not a constant — `DOCTOR_MODEL` or `--model` overrides the default.

| Variable | Default | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | — | Required. Read from the environment or a local `.env` |
| `DOCTOR_MODEL` | `claude-sonnet-4-6` | Model used for the main loop |
| `DOCTOR_MEMORY_DIR` | `~/.doctor` | Where the SQLite database lives |

Generated documents are written to `~/doctor-work` unless `--output` says otherwise.

---

## Knowledge and memory

<p align="center">
  <img src="docs/assets/03-memory.svg" width="100%" alt="Sources, store and recall: the wiki and academic sources feed a SQLite database with four tables and two FTS5 indexes, which is read back into the next system prompt">
</p>

There is no vector database. Knowledge is Markdown the author can read and edit, indexed
with SQLite FTS5:

- `doctor/knowledge/wiki/` holds 92 Markdown pages — IST standards, scientific writing,
  citation styles, ML and cloud notes, orchestration and security notes, plus 73
  developer roadmaps. The 13 top-level pages are loaded into the database as
  `core-knowledge` and re-indexed only when their mtime changes.
- Papers found through `search_academic` or `doctor ingest` are stored with their IEEE,
  APA and BibTeX forms already built.
- Every session logs its messages, and on exit `claude-haiku` synthesises a summary that
  is written back and injected into later sessions.

The database file is gitignored and never committed.

---

## Repository map

<p align="center">
  <img src="docs/assets/04-map.svg" width="100%" alt="Repository layout alongside the two safety gates: the pre-commit hook chain and the run_command allowlist">
</p>

---

## Stack

| Layer | Technology |
|---|---|
| Runtime | Python 3.11+ |
| AI SDK | `anthropic` >= 0.54.0 |
| CLI | Typer + Rich |
| HTTP | HTTPX + Requests |
| Research | scholarly · BeautifulSoup4 + lxml · ddgs |
| Storage | SQLite (WAL) + FTS5 |
| Security hooks | gitleaks · detect-secrets · ggshield · bandit · pip-audit · safety |

---

## Security

Two gates, and they are independent of each other.

**Before a commit.** `.pre-commit-config.yaml` chains gitleaks, detect-secrets, an
optional ggshield pass, bandit at medium severity and up, and the standard hygiene hooks
including `detect-private-key` and a 500 kB file-size cap. Install them with:

```bash
./scripts/setup-hooks.sh
```

**At runtime.** The agent's `run_command` tool is not a shell. It accepts 18 allowed
command prefixes — the LaTeX toolchain plus `ls`, `cat`, `head`, `tail`, `echo`, `pwd`,
`find`, `grep`, `python`, `pip` and `wc` — refuses 29 blocked patterns, and times out
after 60 seconds.

---

## Training reports

`training_reports/` holds 35 logs from the automatic training runs that keep the three
persona files current — 25 dated reports and 10 numbered nights — plus `LATEST.md` as
the pointer to the most recent one. Each report records what was searched, what changed
per agent, and the diffs proposed for approval.

---

## Part of the iCLONE ecosystem

These agents are the research, security and orchestration layer of the
[iCLONE](https://github.com/devclone20/iclone) multi-agent system running on Virtuals
Protocol (Base mainnet).

| Agent | Role in iCLONE |
|---|---|
| Doctor | Research quality review · training module audit |
| Hacker | Pre-deploy security review · secret detection |
| Rider | Daily orchestration · code review · status reporting |

---

*Maintained by devclone20 · Part of the HigherMind agent ecosystem*
