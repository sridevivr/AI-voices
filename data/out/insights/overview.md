# The numbers: 2025-12-23 to 2026-12-23

*Generated 2026-12-23 by `python -m src.insights build`; every number is computed from `findings.csv` / `themes.json`. No model wrote this page.*

**28,537 findings** from 2,848 articles/threads by 20 sources; 97.9% of quotes verified word-for-word.

| Type | Findings |
|---|---|
| pain point | 10,496 |
| tool or technique | 7,831 |
| build request | 3,444 |
| debate | 2,812 |
| workaround | 2,061 |
| tool complaint | 1,405 |
| link shared | 488 |

## Biggest debates

- **Debate over AI coding value and human role**: 74 debate findings of 94, 11 sources. e.g. Whether agentic coding is net-positive: one side reports large speedups and value, the other reports it fails to scale to large or complex codebases without constant supervision. ([Hacker News — Ask HN, 2026-01-20](https://news.ycombinator.com/item?id=46691243))
- **AI bubble and sustainability debate**: 58 debate findings of 61, 12 sources. e.g. Whether AI revenue growth signals a sustainable bubble-free business, with Noah Smith arguing no bubble versus Marcus arguing revenue growth does not imply profitability or sustainability. ([Marcus on AI, 2026-06-26](https://garymarcus.substack.com/p/the-month-generative-ai-lost-its))
- **Frontier offensive cyber capability and open-weight debate**: 52 debate findings of 82, 12 sources. e.g. Debate over whether open-weight frontier models would meaningfully increase cyber risk, with the author arguing open models help balance offense-defense while safety advocates warn of disaster. ([Interconnects, 2026-10-30](https://www.interconnects.ai/p/was-i-wrong-about-open-models-and))
- **Debates over world models, scaling and AGI paths**: 50 debate findings of 54, 11 sources. e.g. Whether the next leap in AI requires self-modeling, world models, and agentic temporal grounding rather than simply scaling next-token prediction. ([Bluesky, 2026-09-12](https://bsky.app/profile/hardmaru.bsky.social/post/3mvdg3pillk22))
- **AI law, liability and government oversight debates**: 43 debate findings of 103, 11 sources. e.g. Whether government intervention in frontier AI deployment is good or bad: some see a precedent for oversight, others see arbitrary, spiteful, and destabilizing action. ([Don't Worry About the Vase, 2026-06-13](https://thezvi.substack.com/p/american-government-takes-down-claude))
- **Pause and pacing of frontier AI: policy debate**: 42 debate findings of 52, 10 sources. e.g. Whether a pause or pacing of frontier AI development is the right response to accelerating capabilities, versus pursuing AI-accelerated safety work and avoiding panic-driven overreaction. ([Don't Worry About the Vase, 2026-11-18](https://thezvi.substack.com/p/quickly-theres-no-time))
- **Debate over open versus closed frontier gap and geopolitics**: 40 debate findings of 64, 12 sources. e.g. Open-closed model gap debate: whether open models will always lag closed frontier models or are converging, with data showing a 4-6 month gap. ([Interconnects, 2026-09-11](https://www.interconnects.ai/p/open-source-ai-reading-list))
- **Monitorability, reward hacking and misalignment research limits**: 25 debate findings of 92, 9 sources. e.g. Whether fixing RL environments alone can solve alignment: some see it as a major prosaic hope, while others argue reward hacking persists and other problems remain. ([Don't Worry About the Vase, 2026-09-02](https://thezvi.substack.com/p/anthropic-has-some-alignment-problems))
- **AI consciousness, minds and anthropomorphism debates**: 25 debate findings of 32, 5 sources. e.g. Argument that intelligence can emerge from mathematics, so LLMs may show a form of intelligence, versus the view that consciousness, needs, and emotions are missing. ([Hacker News — Ask HN, 2026-11-06](https://news.ycombinator.com/item?id=50392695))
- **LLM commoditization squeezes frontier lab margins**: 22 debate findings of 30, 9 sources. e.g. Whether frontier labs will offer defensive security as cheap compute-priced models or build rival security products around their own APIs to recapture margin. ([Tomasz Tunguz, 2026-12-21](https://tomtunguz.com/security-saves-saas/))

## What practitioners use (themes with the most tool/technique + workaround findings)

*Building with AI:*
- **Routing tasks across models by cost and strength**: 150 findings from 12 sources (78 tool/technique, 44 workaround; 122 total). Named: Manual Claude/Codex handoffs, OpenCode, OpenRouter, per-task effort settings, cheaper subagent models.
- **Dashboards for managing many parallel agents**: 112 findings from 9 sources (73 tool/technique, 13 workaround; 86 total). Named: Git worktrees, tmux, Conductor, Cline Kanban, Claude Code agent teams, Antigravity Agent Manager.
- **Spec-first and plan-first agent workflows**: 106 findings from 9 sources (60 tool/technique, 18 workaround; 78 total). Named: Plan mode, BMAD, Kiro specs, grill-me skills, plan.md files, README-driven development.
- **Wiring local coding agent stacks and harnesses**: 75 findings from 10 sources (51 tool/technique, 15 workaround; 66 total). Named: OpenCode, Roo, Cline, Pi, Claude Code with llama-server or LM Studio, Ollama Modelfiles, Unsloth guides
- **Strong planner with cheaper executor subagents**: 75 findings from 9 sources (40 tool/technique, 22 workaround; 62 total). Named: Opus with Sonnet or Haiku subagents, advisor strategy, Codex review, local Qwen workers
- **Orchestrators for parallel coding agents and worktrees**: 74 findings from 10 sources (57 tool/technique, 4 workaround; 61 total). Named: Git worktrees, Gas Town, Claude Code agent teams, Kimi swarms, Omnigent, Replit Parallel Agents
- **Agent instruction files drift, get ignored and don't sync**: 105 findings from 10 sources (34 tool/technique, 25 workaround; 59 total). Named: Short corrective files, hooks, pre-commit linters, symlinks between files, manual pruning.
- **Sandboxing coding agents on local machines**: 91 findings from 10 sources (37 tool/technique, 16 workaround; 53 total). Named: Docker, bubblewrap, Agent Safehouse, microVMs, separate Linux users, Cowork VM.
- **Speculative decoding is fragmented and hard to tune**: 66 findings from 6 sources (49 tool/technique, 3 workaround; 52 total). Named: MTP in llama-server, Luce DFlash, vLLM DSpark, ik_llama.cpp, GGUF surgery scripts, manual flag tuning
- **Model routing, failover and provider portability**: 92 findings from 12 sources (43 tool/technique, 8 workaround; 51 total). Named: OpenRouter, Cline Pareto routing, classifier routers, Factory Router, LangChain

*Everyday & business:*
- **Personal knowledge bases and second brains for agents**: 51 findings from 6 sources (27 tool/technique, 15 workaround; 42 total). Named: Obsidian with Claude Code, Karpathy-style markdown wikis, custom MCP servers, SyncThing and git hooks, SQLite FTS5 indexers, local Qwen search, QMD playbooks, Notion workers
- **Preserving personal voice when writing and editing with AI**: 51 findings from 10 sources (24 tool/technique, 11 workaround; 35 total). Named: Voice skill files, custom GPTs trained on past writing, AI used only as critic, diff-based review, nightly style-guide updaters, Kagi proofreading
- **Text-to-game prototyping with coding agents**: 36 findings from 8 sources (22 tool/technique, 6 workaround; 28 total). Named: Claude Code, Opus, Fable 5, Astra, Three.js, procedural WebAudio and WebGL
- **Private local transcription, dictation and meeting capture**: 37 findings from 7 sources (20 tool/technique, 6 workaround; 26 total). Named: MacWhisper, Parakeet, Spokenly, Wispr Flow, Typeless, Granola Briefs, Radiant, Alter
- **Local-first personal assistants over own data**: 69 findings from 11 sources (18 tool/technique, 7 workaround; 25 total). Named: Mac mini agents, OpenJarvis, Clicky, Muse isolated VMs, Bee wearable
- **AI thinking partners that push back**: 43 findings from 8 sources (16 tool/technique, 9 workaround; 25 total). Named: Adversarial custom instructions, steelmanning, persona debates, Absolute Mode prompts, devil's advocate requests, meta-prompting
- **Research and analyst agents for reports and monitoring**: 32 findings from 14 sources (19 tool/technique, 4 workaround; 23 total). Named: Per-deal CLAUDE.md with MCP subagents, Monitor by Parallel, research-agent armies, Codex for papers, Refine, tabular review tools
- **Reliable spreadsheet, BI and financial analyst agents**: 35 findings from 9 sources (20 tool/technique, 3 workaround; 23 total). Named: Claude for Excel, ChatGPT in Excel/Sheets, Shortcut, Sheets Canvas, Interpreter, Crunched, Claude Cowork, Workspace Studio
- **Personal AI chief of staff and proactive daily assistant**: 44 findings from 10 sources (13 tool/technique, 8 workaround; 21 total). Named: Markdown agent folders, Claude Code and Cowork as chief of staff, Gmail briefing agents, ChatGPT scheduled tasks, Dots, Bond, Daily Brief
- **Agents for non-technical knowledge work**: 48 findings from 10 sources (13 tool/technique, 8 workaround; 21 total). Named: Claude Cowork, ChatGPT Work, Codex for non-coding work, Openwork, Claude Chrome extension, Telegram-driven harnesses

**Most-mentioned tools** (in tool/technique/workaround findings): Claude 1,375, Claude Code 712, Codex 368, Opus 285, MCP 228, Gemini 185, Qwen 169, Llama 158, Cursor 150, DeepSeek 130, ChatGPT 125, GLM 125, GPT-5 114, Fable 103, Kimi 101

## Who drives the conversation

| Person | Findings | Mostly about | Via |
|---|---|---|---|
| Simon Willison | 1,711 | devtools & IDEs, coding agents, safety & governance | Simon Willison's Weblog, Bluesky |
| Zvi Mowshowitz | 865 | safety & governance, evals & testing, productivity & knowledge work | Don't Worry About the Vase |
| Tomasz Tunguz | 845 | business & markets, agents & orchestration, observability & cost | Tomasz Tunguz, Don't Worry About the Vase |
| Ethan Mollick | 702 | research & capabilities, creative & media, agents & orchestration | Bluesky, One Useful Thing |
| Nathan Lambert | 650 | model training & fine-tuning, local & open models, coding agents | Interconnects, Bluesky |
| Ben Tossell | 630 | coding agents, agents & orchestration, productivity & knowledge work | Ben's Bites |
| Gary Marcus | 509 | safety & governance, research & capabilities, business & markets | Marcus on AI, Bluesky |
| Ed Zitron | 277 | business & markets, observability & cost, inference & infra | Bluesky |
| Alberto Romero | 274 | productivity & knowledge work, safety & governance, consumer apps | The Algorithmic Bridge |
| antirez | 212 | coding agents, local & open models, inference & infra | Bluesky, Simon Willison's Weblog |
| Gergely Orosz | 199 | coding agents, productivity & knowledge work, devtools & IDEs | Bluesky, Tomasz Tunguz |
| swyx | 172 | agents & orchestration, coding agents, productivity & knowledge work | Latent Space, AINews (smol.ai) |
| Emily M. Bender | 166 | safety & governance, research & capabilities, productivity & knowledge work | Bluesky |
| Sebastian Raschka | 128 | inference & infra, local & open models, model training & fine-tuning | Ahead of AI, Bluesky |
| swyx & Alessio Fanelli | 107 | research & capabilities, agents & orchestration, evals & testing | Latent Space |
| Mike Caulfield | 107 | productivity & knowledge work, consumer apps, education & learning | Bluesky |
| Anil Dash | 101 | consumer apps, safety & governance, coding agents | Bluesky |
| Hamel Husain | 100 | evals & testing, coding agents, devtools & IDEs | Hamel Husain, AINews (smol.ai) |
| Sayash Kapoor, Arvind Narayanan | 95 | evals & testing, safety & governance, research & capabilities | AI as Normal Technology |
| emilymbender.bsky.social | 77 | safety & governance, productivity & knowledge work, research & capabilities | Bluesky |

## Trends (2025-12-23..2026-06-23 vs 2026-06-24..2026-12-23, per 1,000 findings)

**Rising** (≥15% change and ≥4 of the 6 biggest sources agree): safety & governance 80.0→123.5; creative & media 25.1→31.2; cyber 4.6→14.2; Fable 6.9→16.0; computer use/browser agents 3.2→5.0; local/open weights 22.7→32.8

**Falling** (≥15% change and ≥4 of the 6 biggest sources agree): consumer apps 52.2→45.2; coding agents 142.7→99.8; voice 10.8→9.2; Skills (agent) 26.1→20.3; pricing/rate limits 27.6→20.0; Codex 25.9→16.5; image generation 12.8→7.8; hallucination 9.1→5.2; ads 4.2→2.1; Nano Banana 1.6→0.7; RAG 10.2→5.3; healthcare 11.0→5.7; Claude Code 56.0→23.1; Gemini 22.5→9.1; GitHub Copilot 5.1→1.8; Cursor 15.6→5.2; OpenClaw 10.7→1.1

**Spikes** (one month far above usual): Fable in 2026-06 (49.9 vs median 2.1); OpenClaw in 2026-02 (28.6 vs median 2.4); Kimi in 2026-07 (26.5 vs median 4.3); Cursor in 2026-01 (31.5 vs median 7.7); robotics in 2026-10 (25.1 vs median 6.5); healthcare in 2026-05 (26.7 vs median 7.8); Gemini in 2026-01 (33.0 vs median 11.8); MCP in 2025-12 (32.6 vs median 12.3); cyber in 2026-09 (20.3 vs median 7.8)

