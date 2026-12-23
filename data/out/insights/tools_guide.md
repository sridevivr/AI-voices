# The AI Tools and Habits People Actually Used This Year

*From keeping your writing voice to running research agents and coding helpers, here is what people reported using and the habits that made it work.*

*Period: 2025-12-23 to 2026-12-23 · 28,537 findings from 20 sources · generated 2026-12-23 by `python -m src.insights write`. Numbers and tables come from code; text is Sonnet's; every link is a finding the text cites.*

## Key points

- **Claude and its coding agent led tool mentions** Claude, an AI assistant, and Claude Code, a coding agent, were named most often. Codex, another coding agent, came next among building tools. ([AINews (smol.ai), 2026-01-12](https://news.smol.ai/issues/26-01-12-gemini-apple/)) ([Latent Space, 2026-09-05](https://latent.space/p/grok-bot/))
- **Feed AI your own writing to keep your voice** Writers train AI on years of their own work or keep style guides that update from their edits, instead of accepting generic drafts. ([Exponential View, 2026-03-05](https://www.exponentialview.co/p/how-i-think)) ([Tomasz Tunguz, 2026-09-02](https://tomtunguz.com/ai-productivity-doesnt-mean-what-i-thought/))
- **Ask AI to argue with you, not agree** Custom instructions that make the AI push back with the strongest counterarguments help people test ideas before committing to them. ([Don't Worry About the Vase, 2026-04-08](https://thezvi.substack.com/p/ai-163-mythos-quest)) ([The Algorithmic Bridge, 2026-03-23](https://www.thealgorithmicbridge.com/p/the-one-thing-i-use-ai-for-that-actually))
- **Personal agents now read email and calendars for you** People had agents build knowledge bases from years of emails and send twice-daily briefings, and ambient agents fix calendar problems unprompted. ([Bluesky, 2026-09-03](https://bsky.app/profile/emollick.bsky.social/post/3munds3sxrc2n)) ([One Useful Thing, 2026-11-30](https://www.oneusefulthing.org/p/the-organizational-ai-gap))
- **Builders plan first, mix models and sandbox agents** Successful builders get a plan approved before code, use a strong model to direct cheaper ones, and run agents in walled-off environments. ([Hacker News — Ask HN, 2026-01-20](https://news.ycombinator.com/item?id=46691243)) ([Bluesky, 2026-07-04](https://bsky.app/profile/emollick.bsky.social/post/3mps4xss2uc2t)) ([AINews (smol.ai), 2026-12-17](https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/))

## Write in your own voice

*People keep their voice by feeding AI their past writing and using style guides that learn from edits.*

**51** findings about keeping a personal voice

- **Train on your archive** (Azeem Azhar): Azeem Azhar, who writes the Exponential View newsletter, starts from handwritten outlines and then uses AI tools trained on his own decade of writing. ([Exponential View, 2026-03-05](https://www.exponentialview.co/p/how-i-think))
- **Self-updating style guide** (Tomasz Tunguz): Tomasz Tunguz, a blogger, runs a nightly system that updates his personal style guide based on the edits he makes, so AI drafts keep getting closer to how he writes. ([Tomasz Tunguz, 2026-09-02](https://tomtunguz.com/ai-productivity-doesnt-mean-what-i-thought/))
- **Voice files, with caveats** (Ed Zitron): Some users save their voice as a Claude skill file, a reusable instruction document. Critic Ed Zitron questions whether that is needed. ([Bluesky, 2026-04-21](https://bsky.app/profile/edzitron.com/post/3mjy2n37vi22v))
- **Newer models edit better** (Simon Smith): Simon Smith reports that GPT-5.4, an OpenAI model, can edit his writing while keeping his voice, something earlier models failed to do. ([Don't Worry About the Vase, 2026-03-11](https://thezvi.substack.com/p/gpt-54-is-a-substantial-upgrade))

## Build a second brain

*Turning emails, notes and messages into searchable files lets AI answer questions about your own life.*

**51** findings on personal knowledge bases

- **Agent-built knowledge base** (Ethan Mollick): Ethan Mollick describes a user whose agent assembled a knowledge base from years of emails, writing and calendar data, then sent twice-daily briefings linking new emails to it. ([Bluesky, 2026-09-03](https://bsky.app/profile/emollick.bsky.social/post/3munds3sxrc2n))
- **Plain text notes** (Zvi Mowshowitz): Zvi Mowshowitz exports iMessage history into searchable Markdown files in Obsidian, a notes app, so AI can use it. Others build personal wikis inspired by Karpathy's knowledge base idea. ([Don't Worry About the Vase, 2026-08-27](https://thezvi.substack.com/p/ai-183-pre-post-mortem)) ([Ben's Bites, 2026-04-14](https://www.bensbites.com/p/big-lab-leaks))
- **Keep it on your machine**: Some users run Qwen, an open model that works locally, over a decade of personal documents to get a private, searchable archive. ([AINews (smol.ai), 2026-04-13](https://news.smol.ai/issues/26-04-13-not-much/))

## Capture meetings privately

*On-device transcription keeps recordings private, and meeting notes become raw material for follow-up tasks.*

**37** findings on private transcription and meeting capture

- **Transcribe on your device**: Transcription and dictation apps such as MacWhisper and Wispr Flow process large audio and video files on your own computer, which is both private and fast. ([Ben's Bites, 2026-10-08](https://www.bensbites.com/p/text-is-so-2023)) ([AINews (smol.ai), 2026-01-05](https://news.smol.ai/issues/26-01-05-nvidia-vera-rubin/))
- **Notes that create tasks** (Simon Last): Simon Last treats meeting notes as data: a custom agent writes pre-reads and follow-up tasks and tags the people mentioned in summaries. ([Latent Space, 2026-04-15](https://latent.space/p/notion/))
- **Talk instead of type** (Maggie Appleton): Maggie Appleton notes that people dictating to AI while working end up sharing that spoken context with others at home, making computing more social. ([Bluesky, 2026-02-10](https://bsky.app/profile/maggieappleton.com/post/3mejmt76l622c))

## Get pushback on ideas

*Asking AI to argue against you counters chatbots' habit of agreeing first.*

**43** findings on AI thinking partners that push back

- **Argue-back instructions** (Kaj Sotala): Kaj Sotala uses a custom instruction that makes Claude argue against his positions with the strongest counterarguments instead of agreeing first. ([Don't Worry About the Vase, 2026-04-08](https://thezvi.substack.com/p/ai-163-mythos-quest))
- **Spar before committing** (Alberto Romero): Alberto Romero has AI attack his ideas before he commits to them. A Hacker News commenter asks for opposing views, historical context and sources. ([The Algorithmic Bridge, 2026-03-23](https://www.thealgorithmicbridge.com/p/the-one-thing-i-use-ai-for-that-actually)) ([Hacker News — Ask HN, 2026-03-19](https://news.ycombinator.com/item?id=47433702))
- **Try three versions** (Ben Tossell): Ben Tossell, who writes the Ben's Bites newsletter, has his agent produce three versions of an idea to feel out which direction works best. ([Ben's Bites, 2026-09-08](https://www.bensbites.com/p/the-first-gpt-6-model))

## Research and crunch numbers

*Research agents and spreadsheet assistants act like junior analysts whose work you can check.*

**12** spreadsheet tabs analyzed accurately in one report

- **Research while you sleep** (Jack Clark): Jack Clark, who writes Import AI, sets several research agents to read papers and compile reports while he hikes or sleeps. ([Import AI, 2026-01-19](https://importai.substack.com/p/import-ai-441-my-agents-are-working))
- **A junior analyst in Excel** (Ethan Mollick, Nabeel S. Qureshi): Ethan Mollick says Claude for Excel works like a junior analyst whose spreadsheet work is easy to check. Nabeel S. Qureshi reports an accurate analysis of a 12-tab spreadsheet. ([One Useful Thing, 2026-02-18](https://www.oneusefulthing.org/p/a-guide-to-which-ai-to-use-in-the)) ([Don't Worry About the Vase, 2026-03-11](https://thezvi.substack.com/p/gpt-54-is-a-substantial-upgrade))
- **One AI answer per cell** (Tomasz Tunguz): Tomasz Tunguz builds spreadsheets where every cell is an AI-generated answer, letting him research long lists of companies at scale. ([Tomasz Tunguz, 2026-09-07](https://tomtunguz.com/three-waves-of-ai-consumption/))
- **Trip planning research** (Cat Wu): Cat Wu used Claude workflows to plan a trip, filtering climbs and places to stay by approach distance and personal preferences. ([Simon Willison's Weblog, 2026-07-21](https://simonwillison.net/2026/Jul/21/cat-and-thariq/))

## Run a personal assistant

*Assistants that work across your email, calendar and files are arriving, with safety walls built in.*

**69** findings on assistants that use your own data

- **A folder as chief of staff** (Ben Tossell): Ben Tossell keeps an agent folder with general instructions, memory and a running to-do file, and uses it to manage his daily tasks. ([Ben's Bites, 2026-04-30](https://www.bensbites.com/p/building-gets-easier))
- **Ready-made agents** (Ethan Mollick): Ethan Mollick praises Meta's Muse, a personal assistant agent with an ongoing chat, as an easy way to discover what agents can do. It asks for approval before sensitive actions. ([Bluesky, 2026-09-21](https://bsky.app/profile/emollick.bsky.social/post/3mvzue3njs226)) ([AINews (smol.ai), 2026-09-08](https://news.smol.ai/issues/26-09-08-navier-stokes/))
- **Cowork for office tasks**: Claude Cowork, a version of Claude for everyday office work, brings coding-agent style efficiency to non-technical tasks. ([AINews (smol.ai), 2026-01-12](https://news.smol.ai/issues/26-01-12-gemini-apple/))

## Tools for building with AI

*Two coding agents dominate, with routing services, local setups and sandboxes filling the gaps.*

**712** mentions of Claude Code in tool findings

- **Claude Code and Codex**: Claude Code was the most-mentioned building tool, with Codex, another coding agent, named about half as often. Many builders hand work between them. ([Latent Space, 2026-09-05](https://latent.space/p/grok-bot/)) ([AINews (smol.ai), 2026-10-14](https://latent.space/p/ainews-ai-engineer-nyc-gemini-4-argon/))
- **Model routers** (Tomasz Tunguz): OpenRouter, a service for switching between AI models, helps builders move work as the best-value model changes month to month, as Tomasz Tunguz recommends. ([Tomasz Tunguz, 2026-07-13](https://tomtunguz.com/the-ai-colander/)) ([Hacker News — Ask HN, 2026-05-17](https://news.ycombinator.com/item?id=48166147))
- **Local stacks** (Sebastian Raschka, Awni Hannun): Sebastian Raschka runs a Qwen model through Ollama, a tool for running models locally, as a practical coding agent. Awni Hannun says local models on Apple computers are becoming a viable default. ([Ahead of AI, 2026-06-27](https://magazine.sebastianraschka.com/p/using-local-coding-agents)) ([AINews (smol.ai), 2026-04-10](https://news.smol.ai/issues/26-04-10-not-much/))
- **Parallel agent orchestrators** (Boris Cherny, Simon Willison): Git worktrees, separate working copies of a project, and tools like Conductor let builders run many agents at once. Simon Willison used coordinated agents for a very large rewrite. ([Tomasz Tunguz, 2026-03-10](https://tomtunguz.com/communication-tax-small-orgs/)) ([Simon Willison's Weblog, 2026-07-08](https://simonwillison.net/2026/Jul/8/rewriting-bun-in-rust/))
- **Sandboxes** (Tomasz Tunguz): Docker and similar walled-off environments keep agents away from credentials. Tomasz Tunguz reports Cloudflare hosts agent sandboxes for 62% of teams coding with agents. ([Tomasz Tunguz, 2026-10-13](https://tomtunguz.com/ai-in-practice-survey-2026/)) ([AINews (smol.ai), 2026-12-17](https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/))
- **Instruction files**: AGENTS.md and CLAUDE.md are project files that tell agents how to behave. One developer found that tuning them clearly improved the descriptions agents wrote for code changes. ([AINews (smol.ai), 2026-08-24](https://news.smol.ai/issues/26-08-28-not-much/))

## Techniques that make builds work

*Plan first, mix models, run agents in parallel inside sandboxes, and keep instructions lean.*

**150** findings on routing tasks across models

- **1. Plan before coding** (Thorsten Ball): Have the agent study the code and propose a plan from your spec, refine the plan, then build step by step. Thorsten Ball describes outcomes and asks for proof instead of constant back-and-forth. ([Hacker News — Ask HN, 2026-01-20](https://news.ycombinator.com/item?id=46691243)) ([Ben's Bites, 2026-10-27](https://www.bensbites.com/p/is-anthropic-the-best-business-in))
- **2. Strong planner, cheap helpers** (Ethan Mollick): A smart model plans and hands subtasks to cheaper models, which Ethan Mollick and others use to balance cost and quality. ([Bluesky, 2026-07-04](https://bsky.app/profile/emollick.bsky.social/post/3mps4xss2uc2t)) ([AINews (smol.ai), 2026-07-09](https://news.smol.ai/issues/26-07-09-gpt-56/))
- **3. Route by cost and strength**: Send simple work to cheap models and hard work to strong ones. Matei Zaharia argues mixing vendors beats locking into one. ([Hacker News — Ask HN, 2026-03-29](https://news.ycombinator.com/item?id=47559293)) ([AINews (smol.ai), 2026-07-08](https://news.smol.ai/issues/26-07-08-grok-45/))
- **4. Run agents in parallel** (Dan Shiebler): Dan Shiebler says his team runs 4 to 8 coding agents per engineer. A Hacker News commenter writes specs, tests and docs so agents work unattended across projects. ([Tomasz Tunguz, 2026-11-24](https://tomtunguz.com/engineering-at-machine-speed-office-hours/)) ([Hacker News — Ask HN, 2026-12-05](https://news.ycombinator.com/item?id=50775759))
- **5. Sandbox unattended agents** (Johann Rehberger): Johann Rehberger advises running unattended agents in a container or virtual machine with limited network access, rather than trusting built-in auto mode. ([Simon Willison's Weblog, 2026-08-27](https://simonwillison.net/2026/Aug/27/breaking-claude-code-opus-5-auto-mode/)) ([Hacker News — Ask HN, 2026-06-30](https://news.ycombinator.com/item?id=48732627))
- **6. Prune instruction files** (Sebastian Raschka, Thariq Shihipar): Sebastian Raschka notes developers trim old instruction files because newer models do worse when over-constrained. Thariq Shihipar rewrites his as models change. ([Ahead of AI, 2026-09-09](https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and)) ([Latent Space, 2026-09-29](https://latent.space/p/thariq/))
- **7. Have a second model review**: Builders use one model to plan, another to implement and a separate one to review, falling back to other models when one fails. ([Hacker News — Ask HN, 2026-05-17](https://news.ycombinator.com/item?id=48166147)) ([Hacker News — Ask HN, 2026-06-20](https://news.ycombinator.com/item?id=48612758))

## Table: most-mentioned tools

Mentions in tool/technique/workaround findings. The sources lean toward builders; read as "what this crowd recommends", not market share.

| Tool | Mentions |
|---|---|
| Claude | 1,375 |
| Claude Code | 712 |
| Codex | 368 |
| Opus | 285 |
| MCP | 228 |
| Gemini | 185 |
| Qwen | 169 |
| Llama | 158 |
| Cursor | 150 |
| DeepSeek | 130 |
| ChatGPT | 125 |
| GLM | 125 |
| GPT-5 | 114 |
| Fable | 103 |
| Kimi | 101 |
| Datasette | 92 |
| Gemma | 83 |
| Ollama | 77 |
| OpenCode | 65 |
| Slack | 65 |
| OpenRouter | 56 |
| AGENTS.md | 53 |
| CLAUDE.md | 50 |
| Cowork | 48 |
| Sonnet | 46 |
| Perplexity | 39 |
| LM Studio | 34 |
| Copilot | 30 |
| Notion | 22 |
| Obsidian | 19 |
| Excel | 19 |
| ElevenLabs | 19 |
| Docker | 19 |
| v0 | 18 |
| Cline | 17 |
| Playwright | 17 |
| Deep Research | 17 |
| Gmail | 16 |
| Figma | 14 |
| Replit | 13 |
| Nano Banana | 12 |
| Whisper | 12 |
| Windsurf | 11 |
| NotebookLM | 10 |
| Conductor | 9 |
| Lovable | 7 |
| Suno | 6 |
| Claude Design | 6 |
| n8n | 5 |
| Bolt | 4 |
| Granola | 4 |
| Zapier | 4 |
| Midjourney | 4 |
| Veo | 4 |
| Remotion | 4 |
| Artifacts | 4 |
| Sora | 3 |

