<div align="center">

# Hi, I'm Farry Q 👋

**Building lightweight, local-first CLI tools for AI coding agents, DevSecOps engineering & scientific researchers.**

Zero backend · Single-command UX · SARIF 2.1.0 & Baseline PR Diffing · 100% open source (MIT)

</div>

---

### 103 Open-Source Developer & Research CLIs

> **40,200+ monthly npm downloads · 100 `@farryq/*` npm packages · 100/100 native GitHub Composite Actions (`action.yml`, 100% coverage!) · Start with one command**: `npx @farryq/repoguard .` or `npx @farryq/agentguard .`

#### Flagship AI Agent & Repo Suite (`npm` / TypeScript)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[🛡️ agentguard](https://github.com/farryq/agentguard)** | 1-command AI Agent repo auditor & CI gatekeeper — scans MCP configs, `CLAUDE.md`/`AGENTS.md`/`SKILL.md`, prompts, tool schemas & eval coverage (0–100 Grade A–F, SARIF 2.1.0, `.agentguardignore`, `--init-ci`, `--init-hook`, HTML dashboard & native GitHub Action). | `npx @farryq/agentguard --demo` |
| **[🧪 promptinj](https://github.com/farryq/promptinj)** | Zero-dependency OWASP LLM01 Prompt Injection red-team payload suite & system-prompt guardrail auditor — `harden` auto-fixer, dark HTML report, JSONL payloads, Markdown/SARIF 2.1.0 & native GitHub Action. | `npx @farryq/promptinj --demo` |
| **[🛠️ mcpgen](https://github.com/farryq/mcpgen)** | Zero-dependency OpenAPI 3.x JSON → MCP tool manifest & runnable stdio JSON-RPC 2.0 server generator (`--filter-tag`, `--exclude-method`, `--markdown` & native GitHub Action). | `npx @farryq/mcpgen --demo` |
| **[🧮 tokencap](https://github.com/farryq/tokencap)** | Zero-dependency LLM context-window budget & truncation simulator — `prune` auto-trimmer, dark HTML report, system/tools/RAG/history breakdown & native GitHub Action. | `npx @farryq/tokencap --demo --window 12000` |
| **[🚦 evalgate](https://github.com/farryq/evalgate)** | Zero-dependency declarative Go/No-Go release gate for AI Agent & LLM eval suites (`--junit`, dark `--html`, `--init-ci`, `--markdown` & native GitHub Action). | `npx @farryq/evalgate --demo --markdown` |
| **[🃏 toolmock](https://github.com/farryq/toolmock)** | Zero-dependency local mock MCP stdio server runner — deterministic JSON-RPC 2.0 responses, `{{arg}}` interpolation, `--error-rate` chaos faults, `--strict-args`, `--log` JSONL & native GitHub Action. | `npx @farryq/toolmock init` |
| **[🔀 mcpdiff](https://github.com/farryq/mcpdiff)** | Zero-dependency MCP `tools/list` snapshot diff & breaking-change detector — nested array `items[]`, silent `DESCRIPTION_RUG_PULL` alerts, dark `--html`, Markdown/SARIF 2.1.0 & native GitHub Action. | `npx @farryq/mcpdiff a.json b.json` |
| **[🪪 agentcard](https://github.com/farryq/agentcard)** | Zero-dependency A2A Agent Card (`agent.json`) validator, security linter & scaffolder — HTTPS/auth/MIME/SemVer/skill checks, dark `--html`, `--min-score`, Markdown/SARIF 2.1.0 & native GitHub Action. | `npx @farryq/agentcard --demo` |
| **[📡 llmlog](https://github.com/farryq/llmlog)** | Zero-dependency local LLM API JSONL log analyzer — error rate, P50/P95/P99 latency, cache hit %, `--model`/`--only-errors` filters, `--max-cost-usd`, dark `--html` & native GitHub Action. | `npx @farryq/llmlog --demo` |
| **[🎯 ragdiff](https://github.com/farryq/ragdiff)** | Zero-dependency RAG retrieval eval diff & regression gate — Recall@K, Precision@K, MRR, NDCG@K & Hit@K across embedding/chunking/reranker changes, dark `--html`, Markdown & native GitHub Action. | `npx @farryq/ragdiff --demo` |
| **[🔄 mcpsync](https://github.com/farryq/mcpsync)** | Zero-dependency cross-client MCP config converter & sync CLI — Claude Desktop, Cursor, VS Code, Windsurf & Cline from one `mcp.json` (`--exclude`, `--check`, `--fail-on-warn`, JSON & native GitHub Action). | `npx @farryq/mcpsync --demo` |
| **[✅ evalcov](https://github.com/farryq/evalcov)** | Zero-dependency AI Agent tool & skill eval coverage analyzer — MCP `tools/list` / A2A `agent.json`, uncovered tools, orphan refs, `--ignore`, dark `--html`, `--min-coverage` & native GitHub Action. | `npx @farryq/evalcov --demo` |
| **[🔤 promptvar](https://github.com/farryq/promptvar)** | Zero-dependency LLM prompt template variable contract checker & renderer — `{{var}}`/`{var}`/`${var}`, `--format markdown`, `--strict` render guard & native GitHub Action. | `npx @farryq/promptvar --demo` |
| **[✂️ evalsplit](https://github.com/farryq/evalsplit)** | Zero-dependency deterministic LLM/RAG eval dataset splitter (`--seed`, `--stratify`) & exact/normalized leakage checker (`--format markdown`, `--max-leak-rate` & native GitHub Action). | `npx @farryq/evalsplit --demo` |
| **[🗂️ jsonldiff](https://github.com/farryq/jsonldiff)** | Zero-dependency keyed JSONL diff CLI for AI eval datasets & prediction logs — added/removed/changed rows, `--ignore-fields`, `--out`, Markdown PR tables & native GitHub Action. | `npx @farryq/jsonldiff --demo` |
| **[🧱 chunkdiff](https://github.com/farryq/chunkdiff)** | Zero-dependency RAG chunking strategy comparator — chunk count, token stats, overlap overhead %, `--max-overhead`, `--out` & native GitHub Action. | `npx @farryq/chunkdiff --demo` |
| **[🧹 evaldedupe](https://github.com/farryq/evaldedupe)** | Zero-dependency LLM/RAG dataset deduplicator & near-duplicate detector — exact, normalized & Jaccard similarity, `--format markdown` & native GitHub Action. | `npx @farryq/evaldedupe --demo --threshold 0.75` |
| **[📋 evalschema](https://github.com/farryq/evalschema)** | Zero-dependency JSONL eval dataset validator — required fields, unique IDs, enums, `--max-len`, `--out` & JSON syntax + native GitHub Action. | `npx @farryq/evalschema --demo` |
| **[📦 promptpack](https://github.com/farryq/promptpack)** | Zero-dependency LLM prompt bundle compiler & SHA-256 checksum locker — deterministic JSON bundles, `--max-tokens`, `--format markdown` & `--check` CI drift gate. | `npx @farryq/promptpack --demo` |
| **[🎚️ toolbudget](https://github.com/farryq/toolbudget)** | Zero-dependency MCP tool-count & schema token budget gate — `--top`, `--fail-on-bloated`, `--max-tools`/`--max-tokens` & native GitHub Action. | `npx @farryq/toolbudget --demo` |
| **[💵 llmbudget](https://github.com/farryq/llmbudget)** | Zero-dependency LLM API spend estimator & CI budget gate — 9 models, prompt-cache hit rates, `--days`, dark `--html` dashboard & native GitHub Action. | `npx @farryq/llmbudget --demo` |
| **[📐 toolschema](https://github.com/farryq/toolschema)** | Zero-dependency MCP / OpenAI / Anthropic tool JSON Schema linter — strict-mode readiness, missing descriptions, untyped params, unknown `required` keys, SARIF 2.1.0 & native GitHub Action. | `npx @farryq/toolschema --demo --strict` |
| **[💓 mcphealth](https://github.com/farryq/mcphealth)** | Zero-dependency live stdio MCP server health & contract probe — spawns any MCP server, checks `initialize` + `tools/list` latency, JSON-RPC 2.0 conformance, SLO gates & native GitHub Action. | `npx @farryq/mcphealth --cmd "npx -y @farryq/toolmock --demo"` |
| **[📏 ctxbudget](https://github.com/farryq/ctxbudget)** | Zero-dependency AI context-file token budget gate for `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `.cursor/rules/*.mdc` & `SKILL.md` (`--max-file-tokens`, `--max-total-tokens` & native GitHub Action). | `npx @farryq/ctxbudget --demo` |
| **[🔀 a2adiff](https://github.com/farryq/a2adiff)** | Zero-dependency A2A Agent Card (`agent.json`) snapshot diff & breaking-change detector — removed skills, URL/auth changes, narrowed MIME modes, Markdown/SARIF 2.1.0 & native GitHub Action. | `npx @farryq/a2adiff --demo` |
| **[💸 evalcost](https://github.com/farryq/evalcost)** | Zero-dependency LLM eval cost analyzer & CI regression gate — total spend, `$/pass`, cache hit %, P95 latency, `--baseline` deltas, `--price` overrides & native GitHub Action. | `npx @farryq/evalcost --demo` |
| **[🧹 mcpfilter](https://github.com/farryq/mcpfilter)** | Zero-dependency MCP `tools/list` filter & schema budget slicer — `--profile readonly/safe/compact`, allow/deny globs, `--max-tokens`/`--max-tools` & native GitHub Action. | `npx @farryq/mcpfilter --demo --profile readonly` |
| **[🔍 skilldiff](https://github.com/farryq/skilldiff)** | Zero-dependency AI Agent `SKILL.md` diff & security drift detector — frontmatter, `allowed-tools` expansion, removed sections, risky commands, token bloat, SARIF 2.1.0 & native GitHub Action. | `npx @farryq/skilldiff --demo` |
| **[🧩 promptmerge](https://github.com/farryq/promptmerge)** | Zero-dependency LLM prompt assembler & include resolver — inlines `{{include: path}}`/`{{> path}}`, detects cycles & missing partials, enforces `--max-tokens` & native GitHub Action. | `npx @farryq/promptmerge --demo` |
| **[🔀 mcpmerge](https://github.com/farryq/mcpmerge)** | Zero-dependency multi-file MCP config (`mcp.json`) merger & conflict detector — deterministic precedence, secret-masked env conflict reports, unpinned `npx` alerts & native GitHub Action. | `npx @farryq/mcpmerge --demo` |
| **[🏆 evalrank](https://github.com/farryq/evalrank)** | Zero-dependency pairwise LLM/Agent eval Elo ranker — win/loss/tie matrix, category leaderboards, head-to-head `--min-win-rate` CI gate & native GitHub Action. | `npx @farryq/evalrank --demo` |
| **[🔬 llmdiff](https://github.com/farryq/llmdiff)** | Zero-dependency LLM response diff & structural evaluator — exact/normalized match, Jaccard similarity, length delta, JSON-validity regressions, `--min-similarity` & native GitHub Action. | `npx @farryq/llmdiff --demo` |
| **[📖 mcpdoc](https://github.com/farryq/mcpdoc)** | Zero-dependency MCP `tools/list` & A2A `agent.json` Markdown doc generator — parameter tables, badges, `--check` CI drift gate & native GitHub Action. | `npx @farryq/mcpdoc --demo` |
| **[✨ promptfmt](https://github.com/farryq/promptfmt)** | Zero-dependency LLM prompt formatter & XML-tag linter — normalizes CRLF/whitespace/blank lines, catches unclosed `<rules>`/`<context>` tags, `--check`/`--write` & native GitHub Action. | `npx @farryq/promptfmt --demo` |
| **[🗺️ tokenmap](https://github.com/farryq/tokenmap)** | Zero-dependency repository token footprint heatmap & top-offender reporter — ASCII bar chart by dir/extension, `--max-total-tokens`/`--max-file-tokens` CI gate & native GitHub Action. | `npx @farryq/tokenmap .` |
| **[🔗 evalmerge](https://github.com/farryq/evalmerge)** | Zero-dependency multi-shard JSONL eval dataset merger & ID collision resolver — `keep-first`/`keep-last`/`fail`, `_source` tagging, Markdown summary & native GitHub Action. | `npx @farryq/evalmerge --demo` |
| **[🔒 promptlock](https://github.com/farryq/promptlock)** | Zero-dependency prompt-file integrity lockfile CLI — CRLF-normalized SHA-256 checksums & token counts in `prompt.lock.json` (`lock`/`check` drift gate) & native GitHub Action. | `npx @farryq/promptlock --help` |
| **[📊 agentstat](https://github.com/farryq/agentstat)** | Zero-dependency AI Agent repository inventory & readiness scorecard (Repo **#100**!) — counts context files, `SKILL.md`, MCP servers, A2A cards, prompts, eval rows & Grade A–F score. | `npx @farryq/agentstat .` |
| **[🔎 toolgrep](https://github.com/farryq/toolgrep)** | Zero-dependency MCP `tools/list` & A2A `agent.json` search CLI — query by keyword, param, `read-only`/`destructive` hints, `--fail-on-match` policy check & native GitHub Action. | `npx @farryq/toolgrep --demo` |
| **[✂️ promptslice](https://github.com/farryq/promptslice)** | Zero-dependency LLM prompt XML section extractor & token budgeter — `--keep`/`--drop` `<rules>`/`<examples>`, per-section token stats & native GitHub Action. | `npx @farryq/promptslice --demo --drop examples` |
| **[✅ evalpass](https://github.com/farryq/evalpass)** | Zero-dependency `pass@k` & `pass^k` reliability calculator (**npm #100 / Action #100**!) — unbiased estimator, flaky-case detection, CI gates & native GitHub Action. | `npx @farryq/evalpass --demo --k 3` |
| **[🧮 contextdiff](https://github.com/farryq/contextdiff)** | Zero-dependency AI Agent context bundle diff CLI — compares dirs or `git ref..ref` (`CLAUDE.md`/`AGENTS.md`, prompts, `mcp.json`, tool schemas) for token delta, cache-prefix reuse %, `--markdown` PR comments & USD impact. | `npx @farryq/contextdiff --demo` |
| **[💰 agentcost](https://github.com/farryq/agentcost)** | Zero-dependency multi-model LLM router cost planner & monthly spend forecaster — `--recommend` auto-optimizer, cache-aware pricing, HTML dashboard & CI budget gates. | `npx @farryq/agentcost --demo` |
| **[🔐 agentlock](https://github.com/farryq/agentlock)** | Zero-dependency AI Agent integrity lockfile CLI — pins SHA-256 hashes of `CLAUDE.md`/`AGENTS.md`, prompts, `mcp.json` & tool schemas (`--allow-added`, `--markdown` & `--init-hook`). | `npx @farryq/agentlock --demo` |
| **[🩺 agentprobe](https://github.com/farryq/agentprobe)** | Zero-dependency LLM & AI Agent HTTP endpoint smoke-tester, P50/P95 SLA latency profiler, `--matrix` runner, `--markdown` report & contract validator (OpenAI, Anthropic, Ollama). | `npx @farryq/agentprobe --demo` |
| **[🔬 toolaudit](https://github.com/farryq/toolaudit)** | Zero-dependency static security analyzer for AI Agent tool handlers & MCP servers (9 rules: shell exec, `eval`, path traversal, SSRF, deserialization, SQLi, SARIF 2.1.0, `--markdown`, `--init-ci`). | `npx @farryq/toolaudit --demo` |
| **[🧩 skilllint](https://github.com/farryq/skilllint)** | Zero-dependency validator, `init` scaffolder, token profiler & security linter for `SKILL.md` packages (frontmatter, broken refs, secrets, prompt injection, `--markdown`, SARIF 2.1.0). | `npx @farryq/skilllint --demo` |
| **[⚖️ modeldiff](https://github.com/farryq/modeldiff)** | Zero-dependency LLM model upgrade & output regression comparator — pass-rate, JSON validity, P50/P95 latency, token/cost deltas, `--max-cost-delta-pct` & dark-mode HTML dashboard. | `npx @farryq/modeldiff --demo` |
| **[✂️ tokentrim](https://github.com/farryq/tokentrim)** | Zero-dependency LLM context & log trimmer — collapses duplicate logs, truncates stack traces, strips HTML, minifies JSON & enforces `--max-tokens` budgets. | `npx @farryq/tokentrim --demo` |
| **[🧾 promptdiff](https://github.com/farryq/promptdiff)** | Zero-dependency semantic prompt template diff & variable-contract checker — `--git` ref diff, `{{vars}}`, dropped guardrails, cache-prefix reuse % & HTML report. | `npx @farryq/promptdiff --demo` |
| **[🩹 jsonmend](https://github.com/farryq/jsonmend)** | Zero-dependency LLM JSON & JSONL repair CLI & library — strips fences/prose/comments, fixes quotes, unquoted keys, Python literals, trailing commas, truncation & `--check`. | `npx @farryq/jsonmend --demo` |
| **[🛡️ toolcallguard](https://github.com/farryq/toolcallguard)** | Zero-dependency runtime validator & safety gate for LLM tool calls (OpenAI `tool_calls`, Anthropic `tool_use`, MCP `tools/call`) with self-correction hints. | `npx @farryq/toolcallguard --demo` |
| **[🏆 agentbench](https://github.com/farryq/agentbench)** | Zero-dependency local AI Agent & LLM benchmark leaderboard aggregator — ranks models by composite score (quality, P95 latency, cost-per-pass) in terminal/Markdown. | `npx @farryq/agentbench --demo` |
| **[🛡️ repoguard](https://github.com/farryq/repoguard)** | 1-command full-stack repository security, DevSecOps & FinOps auditor (30 rules, 0–100 Grade A–F, `--init-ci`, `--init-hook`, SARIF 2.1.0). | `npx @farryq/repoguard --demo` |
| **[🔥 agenttrace](https://github.com/farryq/agenttrace)** | Local AI agent execution trace & tool-call debugger — `--latest` Claude Code/Codex discovery, `--diff` comparison, infinite-loop/cliff detection, SARIF 2.1.0 & interactive HTML flamegraphs. | `npx @farryq/agenttrace --demo` |
| **[📦 ctxpack](https://github.com/farryq/ctxpack)** | Smart token-budget repository context packer — import-graph centrality, `.gitignore`, `--entry` closure, `--signatures` skeleton mode, `--model` presets & `--copy` clipboard pipe. | `npx @farryq/ctxpack . --signatures --format summary` |
| **[⚡ mcpbench](https://github.com/farryq/mcpbench)** | Local stdio MCP server benchmark, P50/P95/P99 latency profiler, `tools/call` & concurrency burst stress tester, schema validator & HTML report. | `npx @farryq/mcpbench --demo` |
| **[🎭 llmmock](https://github.com/farryq/llmmock)** | Zero-dependency local OpenAI (`/v1/chat/completions`, `/v1/responses`) & Anthropic (`/v1/messages`) mock server for CI — real SSE streaming, `tool_calls`, 429 chaos & cassette replay. | `npx @farryq/llmmock --port 4141` |
| **[🔎 ragcheck](https://github.com/farryq/ragcheck)** | Zero-dependency local RAG chunking, Markdown-aware `rechunk`, BM25 Recall@K/MRR retrieval evaluator, citation verifier & dark-mode HTML report. | `npx @farryq/ragcheck --demo` |
| **[🧬 schemaforge](https://github.com/farryq/schemaforge)** | Zero-dependency JSON Schema strict-mode linter, auto-fixer (OpenAI/Anthropic/Gemini), breaking-change `diff`, TypeScript `from-ts` extractor & MCP/LLM tool converter. | `npx @farryq/schemaforge --demo` |
| **[🧱 mcpproxy](https://github.com/farryq/mcpproxy)** | Zero-dependency local MCP stdio transparent proxy, JSON-RPC latency/audit recorder, security firewall (`rm -rf`/`.env`/IMDS), per-tool `--rate-limit`, `--redact-response` & HTML report. | `npx @farryq/mcpproxy --demo` |
| **[🧪 evalsynth](https://github.com/farryq/evalsynth)** | Zero-dependency local AI Agent & RAG eval dataset synthesizer (`from-md`), seeded adversarial mutator (typo/negation/prompt-injection/distractor), `--dedupe` & Promptfoo/OpenAI Evals exporters. | `npx @farryq/evalsynth --demo` |
| **[⚡ promptcache](https://github.com/farryq/promptcache)** | Zero-dependency LLM Prompt Caching prefix-breakpoint auditor, OpenAI/Anthropic normalizer, wasted-spend calculator, HTML waterfall report & `cache_control` auto-optimizer. | `npx @farryq/promptcache --demo` |

#### AI Context, Prompts & Cost Suite (`npm` / TypeScript)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[⚖️ mcpweigh](https://github.com/mcpweigh/mcpweigh)** | Weigh MCP servers in tokens + 1-command lazy-load meta-MCP proxy (`--install`) cutting agent context overhead by up to 99%. | `npx @farryq/mcpweigh --demo` |
| **[📏 ruleweigh](https://github.com/farryq/ruleweigh)** | Weigh, lint & auto-fix (`--fix`) `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and `SKILL.md` — catch token bloat, broken refs, conflicts & leaked secrets. | `npx @farryq/ruleweigh --demo` |
| **[🔬 tokendiff](https://github.com/farryq/tokendiff)** | Weigh any `git diff` or PR in exact LLM tokens & USD (`--model`, `--stdin`) — strip lockfile/dist/SVG noise with `--filter` to cut AI review tokens by 80–95%. | `npx @farryq/tokendiff --demo` |
| **[💸 llmbill](https://github.com/farryq/llmbill)** | 1-second local AI coding agent cost & token ledger — scan Claude Code & Codex JSONL logs for daily USD spend, prompt-cache hit rates & CSV/HTML dashboards. | `npx @farryq/llmbill --demo` |
| **[📝 promptlint](https://github.com/farryq/promptlint)** | Zero-dependency LLM prompt & template static analyzer — unclosed `{{var}`, injection boundaries, `--required-vars`, SARIF 2.1.0 & baseline diffing. | `npx @farryq/promptlint --demo` |

#### AI Security, Privacy, Evals & DevSecOps (`npm` / TypeScript)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[🛡️ mcpshield](https://github.com/farryq/mcpshield)** | Local security & supply-chain auditor for MCP configs & `SKILL.md` — tool-poisoning injections, unpinned `npx`, env secrets, SARIF 2.1.0 & baseline diffing. | `npx @farryq/mcpshield --demo` |
| **[🧹 piiscrub](https://github.com/farryq/piiscrub)** | Zero-dependency local PII & secret scrubber for LLM prompts, datasets & logs — reversible token round-trips (`--mode token` + `--restore`), SARIF & baseline diffing. | `npx @farryq/piiscrub --demo` |
| **[📊 evaldiff](https://github.com/farryq/evaldiff)** | Local LLM eval & benchmark diff CLI — accuracy regressions, P95 latency delta, exact McNemar significance p-value, JUnit XML & SARIF 2.1.0. | `npx @farryq/evaldiff --demo` |
| **[🔐 envguard](https://github.com/farryq/envguard)** | `.env.example` vs. codebase env-var contract checker (TS/JS/Python/Go) — missing keys, orphans, leaked secrets, `--sync`, SARIF 2.1.0 & baseline diffing. | `npx @farryq/envguard --demo` |
| **[🔌 apidiff](https://github.com/farryq/apidiff)** | 1-second local OpenAPI 3.x YAML/JSON breaking-change detector — removed endpoints, required params, type narrowing, SARIF 2.1.0 & baseline diffing. | `npx @farryq/apidiff --demo` |
| **[📜 licenselint](https://github.com/farryq/licenselint)** | 1-second local dependency license & copyleft auditor (GPL/AGPL/SSPL/UNKNOWN) + `THIRD_PARTY_NOTICES.md` generator, SARIF 2.1.0 & allowlist baseline. | `npx @farryq/licenselint --demo` |
| **[🐳 docklint](https://github.com/farryq/docklint)** | Zero-dependency Dockerfile & `docker-compose.yml` security & bloat auditor (20 rules) — `--init-dockerignore`, inline suppression, SARIF 2.1.0 & baseline diffing. | `npx @farryq/docklint --demo` |
| **[🗄️ migdiff](https://github.com/farryq/migdiff)** | Zero-dependency SQL migration zero-downtime linter (12 rules, Postgres/MySQL/SQLite) — table locks, volatile defaults, SARIF 2.1.0 & baseline diffing. | `npx @farryq/migdiff --demo` |
| **[⚙️ ghalint](https://github.com/farryq/ghalint)** | Zero-dependency GitHub Actions workflow security auditor (12 rules) — pwn-requests, script/env injection, unpinned actions, SARIF 2.1.0 & baseline diffing. | `npx @farryq/ghalint --demo` |
| **[☸️ k8slint](https://github.com/farryq/k8slint)** | Zero-dependency Kubernetes YAML security & RBAC auditor (12 rules) — privileged, wildcard RBAC, dangerous caps, limits/probes, SARIF 2.1.0 & baseline diffing. | `npx @farryq/k8slint --demo` |
| **[☁️ iacguard](https://github.com/farryq/iacguard)** | Zero-dependency Terraform (`.tf`) multi-cloud security auditor (20 rules) — public S3, `0.0.0.0/0` CIDR, public RDS, IMDSv1, wildcard IAM, SARIF 2.1.0 & baseline diffing. | `npx @farryq/iacguard --demo` |
| **[⏰ cronguard](https://github.com/farryq/cronguard)** | Zero-dependency Cron & Kubernetes `CronJob` static auditor — impossible dates (`Feb 31`), every-minute storms, midnight stampedes, DOM+DOW traps & SARIF 2.1.0. | `npx @farryq/cronguard --demo` |
| **[🔍 regexguard](https://github.com/farryq/regexguard)** | Zero-dependency ReDoS (catastrophic backtracking) & regex security auditor across 7 languages — nested quantifiers, overlapping alternations, dynamic `RegExp` & SARIF 2.1.0. | `npx @farryq/regexguard --demo` |
| **[🚦 corslint](https://github.com/farryq/corslint)** | Zero-dependency CORS, CSP & HTTP Security Headers static auditor — wildcard+credentials, Origin reflection, `unsafe-inline`/`unsafe-eval` CSP, weak cookies & SARIF 2.1.0. | `npx @farryq/corslint --demo` |
| **[🔑 jwtlint](https://github.com/farryq/jwtlint)** | Zero-dependency JWT security & misconfiguration auditor — `alg: "none"`, `jwt.decode()` without verify, weak secrets, algorithm confusion, raw `--token` audit & SARIF 2.1.0. | `npx @farryq/jwtlint --demo` |
| **[🕸️ graphlint](https://github.com/farryq/graphlint)** | Zero-dependency GraphQL schema (`.graphql`/`.gql`) & server security auditor — unbounded list DoS, circular self-refs, exposed secret fields, prod introspection & SARIF 2.1.0. | `npx @farryq/graphlint --demo` |
| **[🪝 webhooklint](https://github.com/farryq/webhooklint)** | Zero-dependency Webhook handler & HMAC signature security auditor — missing signature verify, non-timing-safe `===`, replay checks, `whsec_` leaks & SARIF 2.1.0. | `npx @farryq/webhooklint --demo` |
| **[⏱️ ratelint](https://github.com/farryq/ratelint)** | Zero-dependency API Rate-Limit & Brute-Force Protection auditor — unprotected `/login` & LLM `/chat` routes, `skipFailedRequests`, missing `trust proxy` & SARIF 2.1.0. | `npx @farryq/ratelint --demo` |
| **[🔒 ssllint](https://github.com/farryq/ssllint)** | Zero-dependency TLS/SSL & certificate security auditor — `rejectUnauthorized: false`, Python `verify=False`, Go `InsecureSkipVerify`, legacy TLSv1/1.1, `curl -k` & SARIF 2.1.0. | `npx @farryq/ssllint --demo` |
| **[⎈ helmlint](https://github.com/farryq/helmlint)** | Zero-dependency Helm Chart (`Chart.yaml`, `values.yaml`, `templates/`) security auditor — `:latest` tags, plaintext secrets, deprecated K8s APIs, unquoted templates & SARIF 2.1.0. | `npx @farryq/helmlint --demo` |
| **[💉 sqllint](https://github.com/farryq/sqllint)** | Zero-dependency SQL Injection & Dangerous Query auditor across 7 languages — template/concat SQLi, `DELETE`/`UPDATE` without `WHERE`, dynamic `ORDER BY` & SARIF 2.1.0. | `npx @farryq/sqllint --demo` |
| **[🌐 nginxguard](https://github.com/farryq/nginxguard)** | Zero-dependency Nginx (`nginx.conf`) security auditor — off-by-slash `alias` traversal, `proxy_pass` SSRF, `autoindex`, weak TLS & missing headers. | `npx @farryq/nginxguard --demo` |
| **[💰 ciquotaguard](https://github.com/farryq/ciquotaguard)** | Zero-dependency GitHub Actions FinOps & timeout auditor — missing `timeout-minutes`, 10× macOS runner waste, missing `concurrency` cancel & cache gaps. | `npx @farryq/ciquotaguard --demo` |
| **[📦 depshield](https://github.com/farryq/depshield)** | Zero-dependency `package.json` supply-chain auditor — `*`/`latest` ranges, non-registry tarball URLs, suspicious `postinstall` scripts & typosquats. | `npx @farryq/depshield --demo` |
| **[🪵 logscrub](https://github.com/farryq/logscrub)** | Zero-dependency application logging PII/secret-leak auditor across 7 languages — catches logged tokens, passwords, `req.body`, `process.env` & PCI/PII. | `npx @farryq/logscrub --demo` |
| **[🪣 s3guard](https://github.com/farryq/s3guard)** | Zero-dependency AWS S3 / GCS / R2 SDK & bucket policy auditor — `public-read` ACLs, `Principal: "*"`, >24h presigned URLs, wildcard CORS & HTTP endpoints. | `npx @farryq/s3guard --demo` |
| **[🛰️ ssrfguard](https://github.com/farryq/ssrfguard)** | Zero-dependency SSRF static auditor across 6 languages — user-controlled `fetch`/`axios`/`requests` URLs, cloud IMDS `169.254.169.254`, `file://` schemes & open redirects. | `npx @farryq/ssrfguard --demo` |
| **[♿ a11ylint](https://github.com/farryq/a11ylint)** | Zero-dependency HTML/JSX/TSX/Vue Accessibility (WCAG) static auditor — missing `img alt`, clickable `<div>`, missing `<html lang>`, positive `tabIndex` & `target="_blank"`. | `npx @farryq/a11ylint --demo` |
| **[🌍 i18nlint](https://github.com/farryq/i18nlint)** | Zero-dependency i18n locale JSON (`en.json`/`zh.json`) parity auditor — missing keys, orphan keys, empty strings, mismatched `{{vars}}` & `TODO` placeholders. | `npx @farryq/i18nlint --demo` |
| **[🟥 redisguard](https://github.com/farryq/redisguard)** | Zero-dependency Redis (`redis.conf` & client) security auditor — `protected-mode no`, `bind 0.0.0.0`, missing auth, blocking `KEYS *`, `FLUSHALL` & `redis://` URLs. | `npx @farryq/redisguard --demo` |
| **[🌿 gitguard](https://github.com/farryq/gitguard)** | Zero-dependency Git repository hygiene & `.gitignore` security auditor — missing `.env`/`*.pem` ignores, committed secrets, `sslVerify=false` & missing `LICENSE`. | `npx @farryq/gitguard --demo` |

#### AI Harness & Scientific Research Suite (Python & TypeScript)
| Project | What It Does | Quick Start |
| :--- | :--- | :--- |
| **[⚡ slimharness](https://github.com/farryq/slimharness)** | Anti-context-snowball AI harness with **30 zero-conflict composable plugins** across Python, TypeScript, Go, DevOps & Research Rigor (`--dry-run` & `--resume`). | `slimharness plugins doctor` |
| **[🎨 figforge](https://github.com/farryq/figforge)** | Turn messy experiment CSVs into Nature / NeurIPS / IEEE / Cell / Science / Dark-Slides figures in one command — with standalone reproducible `.fig.py`. | `pip install git+https://github.com/farryq/figforge.git` |
| **[👀 tabpeek](https://github.com/farryq/tabpeek)** | Peek inside any CSV, Parquet, SQLite, or JSONL file in 1 second via embedded DuckDB — with standalone HTML reports, SQL/JSON schema inference & PR data diff. | `tabpeek demo` |
| **[📚 bibcheck](https://github.com/farryq/bibcheck)** | Zero-dependency BibTeX & LaTeX citation auditor — duplicate keys/DOIs, broken `\cite{}`, `--sort-bib` auto-deduper, SARIF 2.1.0 & baseline diffing. | `npx @farryq/bibcheck --demo` |

---

### Focus Areas
- **AI Agent Infrastructure**: Context-window optimization, prompt static analysis, MCP tooling, PII/security/DevSecOps & statistical eval CLIs
- **Research Automation**: Reproducible publication-grade visualization, DuckDB profiling & BibTeX/LaTeX verification

### Sponsorship & Consulting
- Interested in **AI coding team cost & security audits**, **custom lazy-loading MCP gateways**, or **automated lab figure pipelines**? Open a Discussion in [mcpweigh](https://github.com/mcpweigh/mcpweigh/discussions) or [slimharness](https://github.com/farryq/slimharness/discussions).

---

### 6 Zero-Upload Browser-Local Web Tool Suites (467+ Free Utilities)

All tools run 100% locally in your browser (WebAssembly / JS) — zero server uploads, zero sign-up, zero paywalls:

| Suite | Tools | Live URL |
| :--- | :--- | :--- |
| **[🔗 GoLink](https://go.qufengyu.com/)** | Free URL shortener, instant QR codes & real-time country/device click analytics | [go.qufengyu.com](https://go.qufengyu.com/) |
| **[📄 NoUploadPDF](https://pdf.qufengyu.com/)** | 82+ private PDF tools (merge, split, redact, Bates stamp, compress, visual diff) | [pdf.qufengyu.com](https://pdf.qufengyu.com/) · [Edge Add-on](https://microsoftedge.microsoft.com/addons/detail/igodimfmilkbnlobhcjbmaemdipelkfc) |
| **[🧹 SafeParse](https://safeparse.qufengyu.com/)** | 100+ AI PII/secret scrubbers & local JSON/CSV/YAML/SQL/JWT converters | [safeparse.qufengyu.com](https://safeparse.qufengyu.com/) · [Edge Add-on](https://microsoftedge.microsoft.com/addons/detail/bfnlgppcecohiedokmabmhehfnmiiocm) |
| **[🧾 1099Calc](https://1099.qufengyu.com/)** | 93+ 2025/2026 US 1099, self-employment, QBI & 50-state tax calculators | [1099.qufengyu.com](https://1099.qufengyu.com/) |
| **[🏦 LoanPayoffCalc](https://loan.qufengyu.com/)** | 64+ US mortgage, extra-payment, debt snowball/avalanche & 401(k) calculators | [loan.qufengyu.com](https://loan.qufengyu.com/) |
| **[🖼️ ListingPix](https://pix.qufengyu.com/)** | 68+ bulk photo resizers & EXIF scrubbers for Etsy, Poshmark, Airbnb & MLS | [pix.qufengyu.com](https://pix.qufengyu.com/) |
| **[📋 LocalBizDocs](https://docs.qufengyu.com/)** | 60+ browser-local invoices, estimates, lien waivers & contractor templates | [docs.qufengyu.com](https://docs.qufengyu.com/) |
| **[🤖 Zero-Upload MCP Hub](https://github.com/farryq/zero-upload-tools-mcp)** | Open-source MCP server & `llms.txt` directory for AI agents | [farryq.github.io/zero-upload-tools-mcp](https://farryq.github.io/zero-upload-tools-mcp/) |

---

### ⚡ Support / 爱发电赞助主页
- **爱发电（AI Skills 效率工坊）**：[https://afdian.com/a/aiskillsstudio](https://afdian.com/a/aiskillsstudio)
