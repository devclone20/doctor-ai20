# doctor-ai20

Multi-agent system for Claude Code — three specialist AI agents built on the Anthropic SDK: **Doctor**, **Hacker**, and **Rider**.

Each agent is a standalone Claude Code skill with a defined identity, domain expertise, and toolset. They are designed to work independently or as a coordinated team orchestrated by Rider.

---

## Agents

### Doctor — Academic Research & Dissertation Agent
Elite academic supervisor specialised in Instituto Superior Técnico (IST) Lisboa standards. Writes dissertations (BSc/MSc/PhD), scientific papers (IEEE/ACM/Springer), reviews academic work, and researches papers across arXiv, Semantic Scholar, IST Scholar, PubMed, and OpenAlex.

**Domains:** Machine Learning · Deep Learning · AI · Cloud Architecture  
**Output formats:** Markdown · LaTeX (IST v5.0, LuaLaTeX) · Word (.docx via python-docx)  
**Citation styles:** IEEE · APA 7th · BibTeX

### Hacker — Pre-Publication Security Agent
Sterilises codebases before they go public or to production. Hunts secrets, credentials, exposed configs, and every attack vector a real attacker would exploit.

**Standard:** OWASP Top 10 2025 · OWASP Secure Headers · TryHackMe Source Code Security · Mozilla Web Security  
**Covers:** Secret scanning · .gitignore hygiene · git history · dependency audit · injection vulnerabilities · HTTP headers

### Rider — Senior Orchestrator Agent (v2.0)
Decomposes complex missions into task DAGs, dispatches specialist agents in optimal order, enforces quality gates, and synthesises results. The strategist and director of the multi-agent team.

**Methodology:** requirements → spec → architecture → scaffold → implement → test → secure → deploy → docs  
**Inspired by:** wshobson/agents · dsifry/metaswarm · claude-swarm · bulletproof-react · system-design-primer

---

## Structure

```
doctor-ai20/
├── doctor/          # Doctor agent — core, CLI, skills, memory, knowledge
├── doctor.md        # Doctor Claude Code skill definition
├── hacker.md        # Hacker Claude Code skill definition
├── rider.md         # Rider Claude Code skill definition
├── scripts/         # Utility scripts
├── training_reports/# Agent training session logs
├── pyproject.toml   # Python package config (doctor-agent v1.0.0)
└── .pre-commit-config.yaml  # Security hooks (ggshield, bandit, pip-audit)
```

---

## Stack

| Layer | Technology |
|---|---|
| Runtime | Python 3.11+ |
| AI SDK | Anthropic SDK ≥ 0.54.0 |
| CLI | Typer + Rich |
| HTTP | HTTPX + Requests |
| Research | scholarly · BeautifulSoup4 · DuckDuckGo Search |
| Security hooks | ggshield · bandit · pip-audit · safety |

---

## Usage

These agents run as **Claude Code skills** — invoked via slash commands inside the Claude Code CLI or desktop app.

```bash
# Install as Claude Code skill
cp doctor.md ~/.claude/skills/doctor.md
cp hacker.md ~/.claude/skills/hacker.md
cp rider.md  ~/.claude/skills/rider.md
```

Then invoke inside Claude Code:
```
/doctor   — Academic research and dissertation writing
/hacker   — Security scan before any push
/rider    — Orchestrate a complex multi-step mission
```

---

## Part of the iCLONE Ecosystem

These agents are the research, security, and orchestration layer of the [iCLONE](https://github.com/devclone20/iclone) multi-agent system running on Virtuals Protocol (Base mainnet).

| Agent | Role in iCLONE |
|---|---|
| Doctor | Research quality review · training module audit |
| Hacker | Pre-deploy security scan · secret detection |
| Rider | Daily orchestration · code review · status reporting |

---

*Maintained by devclone20 · Part of the HigherMind agent ecosystem*
