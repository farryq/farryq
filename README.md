<div align="center">

# Hi, I'm Farry Q 👋

**Building lightweight, local-first CLI tools for AI coding agents, DevSecOps engineering & scientific researchers.**

Zero backend · Single-command UX · 100% open source (MIT)

</div>

---

### 19 Open-Source Developer & Research CLIs

#### AI Context, Prompts & Cost Suite (`npm` / TypeScript)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[⚖️ mcpweigh](https://github.com/mcpweigh/mcpweigh)** | Weigh MCP servers in tokens + 1-command lazy-load meta-MCP proxy (`--install`) cutting agent context overhead by up to 99%. | `npx @farryq/mcpweigh --demo` |
| **[📏 ruleweigh](https://github.com/farryq/ruleweigh)** | Weigh, lint & auto-fix (`--fix`) `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and `SKILL.md` — catch token bloat, broken refs, conflicts & leaked secrets. | `npx @farryq/ruleweigh --demo` |
| **[🔬 tokendiff](https://github.com/farryq/tokendiff)** | Weigh any `git diff` or PR in exact LLM tokens & USD (`--model`, `--stdin`) — strip lockfile/dist/SVG noise with `--filter` to cut AI review tokens by 80–95%. | `npx @farryq/tokendiff --demo` |
| **[💸 llmbill](https://github.com/farryq/llmbill)** | 1-second local AI coding agent cost & token ledger — scan Claude Code & Codex JSONL logs for daily USD spend, prompt-cache hit rates & CSV/HTML dashboards. | `npx @farryq/llmbill --demo` |
| **[📝 promptlint](https://github.com/farryq/promptlint)** | Zero-dependency LLM prompt & template static analyzer — catches unclosed `{{var}`, unisolated `{{user_input}}`, conflicting rules, secrets & token overflows. | `npx @farryq/promptlint --demo` |

#### AI Security, Privacy, Evals & DevSecOps (`npm` / TypeScript)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[🛡️ mcpshield](https://github.com/farryq/mcpshield)** | Local security & supply-chain auditor for MCP configs & `SKILL.md` — catches tool-poisoning prompt injections, unpinned `npx`, plaintext env secrets & unsafe HTTP. | `npx @farryq/mcpshield --demo` |
| **[🧹 piiscrub](https://github.com/farryq/piiscrub)** | Zero-dependency local PII & secret scrubber for LLM prompts, CSV/JSONL datasets & logs — Luhn credit cards, SSNs, emails, phones, IPs, JWTs & API keys with `--scrub`. | `npx @farryq/piiscrub --demo` |
| **[📊 evaldiff](https://github.com/farryq/evaldiff)** | 1-second local LLM eval & benchmark diff CLI — compare baseline vs. candidate JSON/JSONL runs to catch accuracy regressions, latency/token spikes & broken cases. | `npx @farryq/evaldiff --demo` |
| **[🔐 envguard](https://github.com/farryq/envguard)** | `.env.example` vs. codebase env-var contract checker (TS/JS/Python/Go) — catches missing keys, orphans & leaked secrets, with `--sync` auto-updater. | `npx @farryq/envguard --demo` |
| **[🔌 apidiff](https://github.com/farryq/apidiff)** | 1-second local OpenAPI 3.x YAML/JSON breaking-change detector — catches removed endpoints, required params, type narrowing & response-code drops in CI. | `npx @farryq/apidiff --demo` |
| **[📜 licenselint](https://github.com/farryq/licenselint)** | 1-second local dependency license & copyleft auditor (GPL/AGPL/SSPL/UNKNOWN) + automatic `THIRD_PARTY_NOTICES.md` generator and CI gate. | `npx @farryq/licenselint --demo` |
| **[🐳 docklint](https://github.com/farryq/docklint)** | Zero-dependency Dockerfile & `docker-compose.yml` security & bloat auditor — catches `:latest`, root users, `ENV` secrets, `curl\|sh`, `privileged`, `docker.sock` & exposed DB ports. | `npx @farryq/docklint --demo` |
| **[🗄️ migdiff](https://github.com/farryq/migdiff)** | Zero-dependency SQL migration zero-downtime linter — catches `DROP TABLE/COLUMN`, `TRUNCATE`, `NOT NULL` without `DEFAULT`, `ALTER TYPE` locks & non-`CONCURRENTLY` indexes. | `npx @farryq/migdiff --demo` |
| **[⚙️ ghalint](https://github.com/farryq/ghalint)** | Zero-dependency GitHub Actions workflow security auditor — catches `pull_request_target` pwn-requests, script injection, `write-all` perms & unpinned third-party actions. | `npx @farryq/ghalint --demo` |
| **[☸️ k8slint](https://github.com/farryq/k8slint)** | Zero-dependency Kubernetes YAML security & readiness auditor — catches `privileged`, `hostNetwork`, `hostPath`, root pods, `:latest`, missing `limits` & missing probes. | `npx @farryq/k8slint --demo` |

#### AI Harness & Scientific Research Suite (Python & TypeScript)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[⚡ slimharness](https://github.com/farryq/slimharness)** | Anti-context-snowball AI harness with **30 zero-conflict composable plugins** across Python, TypeScript, Go, DevOps & Research Rigor (`--dry-run` & `--resume`). | `slimharness plugins doctor` |
| **[🎨 figforge](https://github.com/farryq/figforge)** | Turn messy experiment CSVs into Nature / NeurIPS / IEEE / Cell / Science / Dark-Slides figures in one command — with standalone reproducible `.fig.py`. | `pip install git+https://github.com/farryq/figforge.git` |
| **[👀 tabpeek](https://github.com/farryq/tabpeek)** | Peek inside any CSV, Parquet, SQLite, or JSONL file in 1 second via embedded DuckDB — with standalone HTML reports, SQL/JSON schema inference & PR data diff. | `tabpeek demo` |
| **[📚 bibcheck](https://github.com/farryq/bibcheck)** | Zero-dependency BibTeX & LaTeX citation auditor — catches duplicate keys/DOIs/titles, missing fields, unescaped `&/%`, broken `\cite{}` refs & uncited `.bib` entries. | `npx @farryq/bibcheck --demo` |

---

### Focus Areas
- **AI Agent Infrastructure**: Context-window optimization, prompt static analysis, MCP tooling, PII/security/DevSecOps & eval regression CLIs
- **Research Automation**: Reproducible publication-grade visualization, DuckDB profiling & BibTeX/LaTeX verification

### Sponsorship & Consulting
- Interested in **AI coding team cost & security audits**, **custom lazy-loading MCP gateways**, or **automated lab figure pipelines**? Open a Discussion in [mcpweigh](https://github.com/mcpweigh/mcpweigh/discussions) or [slimharness](https://github.com/farryq/slimharness/discussions).
