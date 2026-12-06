<div align="center">

# Hi, I'm Farry Q 👋

**Building lightweight, local-first CLI tools for AI coding agents, security/eval engineering & scientific researchers.**

Zero backend · Single-command UX · 100% open source (MIT)

</div>

---

### 10 Open-Source Developer & Research CLIs

#### AI Context & Cost Suite (`npm` / TypeScript)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[⚖️ mcpweigh](https://github.com/mcpweigh/mcpweigh)** | Weigh MCP servers in tokens + 1-command lazy-load meta-MCP proxy (`--install`) cutting agent context overhead by up to 99%. | `npx @farryq/mcpweigh --demo` |
| **[📏 ruleweigh](https://github.com/farryq/ruleweigh)** | Weigh, lint & auto-fix (`--fix`) `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and `SKILL.md` — catch token bloat, broken refs, conflicts & leaked secrets. | `npx @farryq/ruleweigh --demo` |
| **[🔬 tokendiff](https://github.com/farryq/tokendiff)** | Weigh any `git diff` or PR in exact LLM tokens & USD (`--model`, `--stdin`) — strip lockfile/dist/SVG noise with `--filter` to cut AI review tokens by 80–95%. | `npx @farryq/tokendiff --demo` |
| **[💸 llmbill](https://github.com/farryq/llmbill)** | 1-second local AI coding agent cost & token ledger — scan Claude Code & Codex JSONL logs for daily USD spend, prompt-cache hit rates & CSV/HTML dashboards. | `npx @farryq/llmbill --demo` |

#### AI Security, Evals & Developer Hygiene (`npm` / TypeScript)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[🛡️ mcpshield](https://github.com/farryq/mcpshield)** | Local security & supply-chain auditor for MCP configs & `SKILL.md` — catches tool-poisoning prompt injections, unpinned `npx`, plaintext env secrets & unsafe HTTP. | `npx @farryq/mcpshield --demo` |
| **[📊 evaldiff](https://github.com/farryq/evaldiff)** | 1-second local LLM eval & benchmark diff CLI — compare baseline vs. candidate JSON/JSONL runs to catch accuracy regressions, latency/token spikes & broken cases. | `npx @farryq/evaldiff --demo` |
| **[🔐 envguard](https://github.com/farryq/envguard)** | `.env.example` vs. codebase env-var contract checker (TS/JS/Python/Go) — catches missing keys, orphans & leaked secrets, with `--sync` auto-updater. | `npx @farryq/envguard --demo` |

#### AI Harness & Scientific Research Suite (Python)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[⚡ slimharness](https://github.com/farryq/slimharness)** | Anti-context-snowball AI harness with **30 zero-conflict composable plugins** across Python, TypeScript, Go, DevOps & Research Rigor (`--dry-run` & `--resume`). | `slimharness plugins doctor` |
| **[🎨 figforge](https://github.com/farryq/figforge)** | Turn messy experiment CSVs into Nature / NeurIPS / IEEE / Cell / Science / Dark-Slides figures in one command — with standalone reproducible `.fig.py`. | `pip install git+https://github.com/farryq/figforge.git` |
| **[👀 tabpeek](https://github.com/farryq/tabpeek)** | Peek inside any CSV, Parquet, SQLite, or JSONL file in 1 second via embedded DuckDB — with standalone HTML reports, SQL/JSON schema inference & PR data diff. | `tabpeek demo` |

---

### Focus Areas
- **AI Agent Infrastructure**: Context-window optimization, MCP tooling, security & eval regression CLIs
- **Research Automation**: Reproducible publication-grade visualization, DuckDB profiling & LaTeX workflows

### Sponsorship & Consulting
- Interested in **AI coding team cost & security audits**, **custom lazy-loading MCP gateways**, or **automated lab figure pipelines**? Open a Discussion in [mcpweigh](https://github.com/mcpweigh/mcpweigh/discussions) or [slimharness](https://github.com/farryq/slimharness/discussions).
