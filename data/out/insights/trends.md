# AI Commentary Trends, Dec 2025 to Dec 2026

*Across 28,537 findings from a year of AI commentary, safety and cyber worries rose sharply while chatter about specific coding tools faded.*

*Period: 2025-12-23 to 2026-12-23 · 28,537 findings from 20 sources · generated 2026-12-23 by `python -m src.insights write`. Numbers and tables come from code; text is Sonnet's; every link is a finding the text cites.*

## Key points

- **Cyber risk talk nearly tripled** Discussion of AI-driven cyberattacks went from rare to common, peaking in September 2026, with writers asking for defensive tools and benchmarks of dangerous model behavior. ([Simon Willison's Weblog, 2026-09-27](https://simonwillison.net/2026/Sep/27/2026-in-llms-so-far/)) ([AI as Normal Technology, 2026-09-14](https://www.normaltech.ai/p/the-ai-as-normal-technology-view)) ([Interconnects, 2026-09-10](https://www.interconnects.ai/p/one-resignation-turned-the-embers))
- **Safety and governance overtook coding as the top topic** Safety and governance rose by about half, and every large source that changed moved the same way. Calls for sandboxed permissions and lab monitoring grew. ([Don't Worry About the Vase, 2026-09-30](https://thezvi.substack.com/p/a-morally-binding-white-house-accord)) ([Marcus on AI, 2026-02-01](https://garymarcus.substack.com/p/openclaw-aka-moltbot-is-everywhere))
- **Open-weight models gained steady ground** Talk of models anyone can download and run grew by more than a third, helped by competitive Chinese releases and worries about restrictions on closed models. ([Don't Worry About the Vase, 2026-07-31](https://thezvi.substack.com/p/ai-179-part-2-hearing-the-fire-alarm)) ([Don't Worry About the Vase, 2026-06-25](https://thezvi.substack.com/p/ai-174-youre-it))
- **Coding tool chatter faded after a busy spring** Coding agents shrank as a topic, and mentions of Claude Code and Cursor, two AI coding tools, fell by more than half. ([Simon Willison's Weblog, 2026-01-19](https://simonwillison.net/2026/Jan/19/scaling-long-running-autonomous-coding/)) ([AINews (smol.ai), 2026-05-06](https://news.smol.ai/issues/26-05-06-anthropic-xai/))
- **Personal AI agents boomed, then vanished** OpenClaw, a personal AI agent that runs on your own hardware, dominated February, then dropped to zero mentions by November amid security and trust worries. ([Bluesky, 2026-02-21](https://bsky.app/profile/simonwillison.net/post/3mfdf5v7bns2b)) ([Simon Willison's Weblog, 2026-02-21](https://simonwillison.net/2026/Feb/21/claws/)) ([Ben's Bites, 2026-02-24](https://www.bensbites.com/p/gemini-tops-benchmarks-again))

## Key moments

- **2025-12**: MCP debated as agent tool standard ([Ahead of AI, 2025-12-30](https://magazine.sebastianraschka.com/p/state-of-llms-2025)) ([Understanding AI, 2025-12-31](https://www.understandingai.org/p/17-predictions-for-ai-in-2026))
- **2026-01**: Cursor proposes agent code tracing standard ([AINews (smol.ai), 2026-01-29](https://news.smol.ai/issues/26-01-29-xai-grok-imagine-api/))
- **2026-01**: Gemini pushed across Google apps ([Bluesky, 2026-01-23](https://bsky.app/profile/edzitron.com/post/3md4itxjqmk2y)) ([Don't Worry About the Vase, 2026-01-22](https://thezvi.substack.com/p/ai-152-brought-to-you-by-the-torment))
- **2026-02**: OpenClaw personal agents surge, raise security fears ([Bluesky, 2026-02-21](https://bsky.app/profile/simonwillison.net/post/3mfdf5v7bns2b)) ([Simon Willison's Weblog, 2026-02-21](https://simonwillison.net/2026/Feb/21/claws/))
- **2026-05**: Calls for validated medical AI peak ([Marcus on AI, 2026-05-03](https://garymarcus.substack.com/p/have-llms-improved-patient-outcomes))
- **2026-06**: Fable 5 draws attention and credit complaints ([Bluesky, 2026-06-11](https://bsky.app/profile/simonwillison.net/post/3mnzstv7b5k2x)) ([AINews (smol.ai), 2026-06-30](https://news.smol.ai/issues/26-06-30-sonnet5/))
- **2026-07**: Kimi K3 open model seen as competitive ([Don't Worry About the Vase, 2026-07-31](https://thezvi.substack.com/p/ai-179-part-2-hearing-the-fire-alarm))
- **2026-09**: Cyber risk discussion hits its peak ([AI as Normal Technology, 2026-09-14](https://www.normaltech.ai/p/the-ai-as-normal-technology-view)) ([Interconnects, 2026-09-10](https://www.interconnects.ai/p/one-resignation-turned-the-embers))
- **2026-10**: Robotics deployment debate peaks ([Latent Space, 2026-10-13](https://latent.space/p/dyna/)) ([Don't Worry About the Vase, 2026-10-15](https://thezvi.substack.com/p/ai-190-scion-of-the-times))

## Confirmed shifts

*Safety, cyber and open models rose clearly, while talk of specific coding tools fell.*

**x2.87** Change in cyber discussion, first half to second

- **Cyber risk surged** (Sayash Kapoor, Arvind Narayanan, Nathan Lambert): Cyber talk nearly tripled. Sayash Kapoor and Arvind Narayanan said defenders lack access to cyber-capable models, and Nathan Lambert, who writes Interconnects, called for tools to harden infrastructure. ([AI as Normal Technology, 2026-09-14](https://www.normaltech.ai/p/the-ai-as-normal-technology-view)) ([Interconnects, 2026-09-10](https://www.interconnects.ai/p/one-resignation-turned-the-embers)) ([Simon Willison's Weblog, 2026-09-27](https://simonwillison.net/2026/Sep/27/2026-in-llms-so-far/))
- **Safety moved center stage** (Gary Marcus): Safety and governance rose by about half and became the biggest topic. Gary Marcus, who writes Marcus on AI, asked for sandboxed permissions that keep personal agents away from passwords and system files. ([Marcus on AI, 2026-02-01](https://garymarcus.substack.com/p/openclaw-aka-moltbot-is-everywhere)) ([Don't Worry About the Vase, 2026-09-30](https://thezvi.substack.com/p/a-morally-binding-white-house-accord))
- **Open models on the rise**: Models you can download and run yourself drew more attention all year. Commentators saw Chinese models like Kimi K3 as competitive and wanted a better American open alternative. ([Don't Worry About the Vase, 2026-07-31](https://thezvi.substack.com/p/ai-179-part-2-hearing-the-fire-alarm)) ([Don't Worry About the Vase, 2026-06-25](https://thezvi.substack.com/p/ai-174-youre-it)) ([Interconnects, 2026-07-22](https://www.interconnects.ai/p/open-models-recap-more-on-kimi-k3))
- **Coding tools went quiet**: Coding agents lost their spot as the top topic. Claude Code, a coding tool, and Cursor, an AI code editor, were mentioned far less in the second half than the first. ([Simon Willison's Weblog, 2026-01-19](https://simonwillison.net/2026/Jan/19/scaling-long-running-autonomous-coding/)) ([AINews (smol.ai), 2026-05-06](https://news.smol.ai/issues/26-05-06-anthropic-xai/))
- **OpenClaw rose and fell** (Andrej Karpathy): OpenClaw went from nothing to a February peak and back to nothing. Andrej Karpathy saw a new category of personal agents emerging, but users stayed wary of its security. ([Bluesky, 2026-02-21](https://bsky.app/profile/simonwillison.net/post/3mfdf5v7bns2b)) ([Simon Willison's Weblog, 2026-02-21](https://simonwillison.net/2026/Feb/21/claws/)) ([Ben's Bites, 2026-02-24](https://www.bensbites.com/p/gemini-tops-benchmarks-again))
- **Fewer complaints about made-up answers**: Mentions of hallucination, when AI invents facts, fell by about two fifths, and grumbles about pricing and usage limits also declined.

## Uncertain changes

*These moved a lot, but sources disagreed, so treat them as uncertain.*

**x1.97** Robotics change, with sources split

- **Security talk up, unevenly**: General security discussion grew and peaked in April 2026, but the rise was not consistent enough across sources to call it a trend. ([Marcus on AI, 2026-02-01](https://garymarcus.substack.com/p/openclaw-aka-moltbot-is-everywhere))
- **Testing AI got attention**: Evals, ways of testing how well AI performs, drew more attention and peaked in September, yet some major sources wrote about them less. ([Simon Willison's Weblog, 2026-09-27](https://simonwillison.net/2026/Sep/27/2026-in-llms-so-far/)) ([AINews (smol.ai), 2026-10-15](https://latent.space/p/ainews-modals-1b-arr-16b-series-d/))
- **Robotics flared in autumn**: Robotics nearly doubled overall with a big October burst, but sources split evenly, so it may be a passing wave rather than a lasting shift. ([Latent Space, 2026-10-13](https://latent.space/p/dyna/)) ([Don't Worry About the Vase, 2026-10-15](https://thezvi.substack.com/p/ai-190-scion-of-the-times))
- **Chinese models came up more**: Chinese models, including DeepSeek, an AI model family, were mentioned more often, but the signal was mixed across sources. ([Don't Worry About the Vase, 2026-07-31](https://thezvi.substack.com/p/ai-179-part-2-hearing-the-fire-alarm))
- **Developer tools dipped**: Talk of developer tools and coding editors dropped by about a quarter, but not every source agreed, so the decline stays uncertain. ([Hamel Husain, 2026-01-18](https://hamel.dev/blog/posts/ai-stack/)) ([Ben's Bites, 2026-01-27](https://www.bensbites.com/p/skills-are-taking-over))
- **MCP cooled, maybe** (Simon Willison): Mentions of MCP, a standard for connecting AI to tools, fell, and Simon Willison, who writes a popular weblog, said he rarely uses it now. Sources were split. ([Simon Willison's Weblog, 2025-12-31](https://simonwillison.net/2025/Dec/31/the-year-in-llms/)) ([Understanding AI, 2025-12-31](https://www.understandingai.org/p/17-predictions-for-ai-in-2026))

## Steady concerns

*Some topics stayed large all year without clearly growing or shrinking.*

**x1.05** Change in agent mentions, essentially flat

- **Agents remain the backdrop**: Agents, AI that carries out multi-step tasks, came up in roughly 1 in 4 findings in both halves of the year. ([Bluesky, 2026-02-21](https://bsky.app/profile/simonwillison.net/post/3mfdf5v7bns2b))
- **Problems dominate the talk**: More than a third of all findings described a problem people hit, such as answers getting worse in long chats, and that share held steady. ([Hacker News — Ask HN, 2026-01-26](https://news.ycombinator.com/item?id=46770887)) ([Bluesky, 2026-01-23](https://bsky.app/profile/edzitron.com/post/3md4itxjqmk2y))
- **Jobs worry holds level**: Concern about jobs and layoffs stayed flat. One Hacker News commenter described displaced workers turning to gig apps that robotaxis may later replace. ([Hacker News — Ask HN, 2026-10-10](https://news.ycombinator.com/item?id=50036432))
- **Chips and costs steady** (Nathan Lambert): Talk about GPUs and Nvidia, the chips that run AI, and about AI costs stayed level, with writers noting how expensive services raise their own costs. ([Interconnects, 2026-06-17](https://www.interconnects.ai/p/state-of-the-blog-mid-2026))

## Hype spikes: tools and models

*Product buzz arrived in short bursts that usually faded within a month or two.*

**49.9** Fable's June peak, the year's biggest spike

- **OpenClaw, February** (Andrej Karpathy, Gary Marcus, Ben Tossell): OpenClaw briefly dominated. Andrej Karpathy saw a new category of personal agents, while Gary Marcus raised security concerns and some users had Google accounts banned for running it. ([Bluesky, 2026-02-21](https://bsky.app/profile/simonwillison.net/post/3mfdf5v7bns2b)) ([Marcus on AI, 2026-02-01](https://garymarcus.substack.com/p/openclaw-aka-moltbot-is-everywhere)) ([Ben's Bites, 2026-02-24](https://www.bensbites.com/p/gemini-tops-benchmarks-again))
- **Fable 5, June** (Simon Willison): Fable 5, an AI model, drew a burst of attention as Simon Willison used it to build a demo tool. Users objected to extra usage credits and identity checks. ([Bluesky, 2026-06-11](https://bsky.app/profile/simonwillison.net/post/3mnzstv7b5k2x)) ([AINews (smol.ai), 2026-06-30](https://news.smol.ai/issues/26-06-30-sonnet5/))
- **Kimi K3, July** (Simon Willison): Kimi K3, a Chinese open-weight model, was seen as competitive. Simon Willison criticized its license for adding commercial restrictions. ([Don't Worry About the Vase, 2026-07-31](https://thezvi.substack.com/p/ai-179-part-2-hearing-the-fire-alarm)) ([Simon Willison's Weblog, 2026-07-27](https://simonwillison.net/2026/Jul/27/kimi-k3/))
- **Cursor, January**: Cursor proposed an open standard for tracing which agent wrote which code, but its agent-built browser drew skepticism for shipping with failing automated checks. ([AINews (smol.ai), 2026-01-29](https://news.smol.ai/issues/26-01-29-xai-grok-imagine-api/)) ([Simon Willison's Weblog, 2026-01-19](https://simonwillison.net/2026/Jan/19/scaling-long-running-autonomous-coding/))
- **Gemini, January** (Olivia Moore): Gemini, Google's AI, drew attention as people wanted AI that searches across Gmail, Drive and Calendar, while others found it pushed into Google Docs intrusively. ([Don't Worry About the Vase, 2026-01-22](https://thezvi.substack.com/p/ai-152-brought-to-you-by-the-torment)) ([Bluesky, 2026-01-23](https://bsky.app/profile/edzitron.com/post/3md4itxjqmk2y))
- **MCP, December 2025** (Sebastian Raschka, Andrew Lee): Sebastian Raschka called MCP the de facto standard for connecting agents to tools, while Andrew Lee questioned whether it is needed when models can use normal APIs. ([Ahead of AI, 2025-12-30](https://magazine.sebastianraschka.com/p/state-of-llms-2025)) ([Understanding AI, 2025-12-31](https://www.understandingai.org/p/17-predictions-for-ai-in-2026))

## Hype spikes: big topics

*Cyber, robotics and healthcare each had one month where they suddenly dominated.*

**20.3** Cyber's September peak, its highest month

- **Cyber, September** (Sayash Kapoor, Arvind Narayanan, Gary Marcus): Sayash Kapoor and Arvind Narayanan said defenders lack access to cyber-capable models, and Gary Marcus proposed US-China cooperation on AI safety in cybersecurity. ([AI as Normal Technology, 2026-09-14](https://www.normaltech.ai/p/the-ai-as-normal-technology-view)) ([Marcus on AI, 2026-09-23](https://garymarcus.substack.com/p/dear-president-trump-heres-a-deal))
- **Robotics, October** (Jason Ma): Jason Ma listed skills robots still need before wide deployment, and commenters debated whether humanoid robots are real progress or gimmicks. ([Latent Space, 2026-10-13](https://latent.space/p/dyna/)) ([Don't Worry About the Vase, 2026-10-15](https://thezvi.substack.com/p/ai-190-scion-of-the-times))
- **Healthcare, May** (Gary Marcus): Gary Marcus called for clinically validated medical AI instead of general chatbots, and a Hacker News commenter wanted a better way to find clinical trials actively recruiting. ([Marcus on AI, 2026-05-03](https://garymarcus.substack.com/p/have-llms-improved-patient-outcomes)) ([Hacker News — Ask HN, 2026-05-13](https://news.ycombinator.com/item?id=48122103))

## What this means for you

*Expect safety questions, wait out the hype, and keep open models on your radar.*

- **Expect safety questions**: If you use AI at work, expect more questions about security and permissions, since safety and cyber topics grew the most this year. ([Marcus on AI, 2026-02-01](https://garymarcus.substack.com/p/openclaw-aka-moltbot-is-everywhere)) ([Don't Worry About the Vase, 2026-09-30](https://thezvi.substack.com/p/a-morally-binding-white-house-accord))
- **Let hype settle**: Spikes like OpenClaw and Fable faded within months, so judge a new tool after the first wave of attention passes. ([Bluesky, 2026-02-21](https://bsky.app/profile/simonwillison.net/post/3mfdf5v7bns2b)) ([AINews (smol.ai), 2026-06-30](https://news.smol.ai/issues/26-06-30-sonnet5/))
- **Open models are an option**: Models you can download and run yourself drew steadily more interest, which may matter if your organization worries about cost or provider restrictions. ([Don't Worry About the Vase, 2026-06-25](https://thezvi.substack.com/p/ai-174-youre-it)) ([Don't Worry About the Vase, 2026-07-31](https://thezvi.substack.com/p/ai-179-part-2-hearing-the-fire-alarm))

## Table: domains (2025-12-23..2026-06-23 vs 2026-06-24..2026-12-23)

| | Findings | Early (per 1k) | Late (per 1k) | Change | Big sources ↑ / ↓ | Verdict |
|---|---|---|---|---|---|---|
| safety & governance | 2,859 | 80.0 | 123.5 | ×1.54 | 5 / 0 | **rising** |
| evals & testing | 2,444 | 75.8 | 97.0 | ×1.28 | 3 / 2 | mixed |
| creative & media | 797 | 25.1 | 31.2 | ×1.24 | 4 / 1 | **rising** |
| research & capabilities | 1,546 | 50.3 | 58.6 | ×1.16 | 3 / 1 | mixed |
| observability & cost | 1,244 | 41.3 | 46.3 | ×1.12 | 4 / 2 | flat |
| jobs & careers | 413 | 13.8 | 15.2 | ×1.09 | 2 / 3 | flat |
| data & pipelines | 501 | 17.0 | 18.2 | ×1.06 | 3 / 3 | flat |
| agents & orchestration | 2,653 | 92.5 | 93.5 | ×1.01 | 3 / 0 | flat |
| business & markets | 1,284 | 45.4 | 44.5 | ×0.98 | 1 / 2 | flat |
| model training & fine-tuning | 894 | 31.6 | 31.0 | ×0.98 | 3 / 2 | flat |
| enterprise adoption | 1,020 | 36.2 | 35.2 | ×0.97 | 0 / 2 | flat |
| local & open models | 1,421 | 50.9 | 48.6 | ×0.96 | 3 / 1 | flat |
| education & learning | 472 | 16.9 | 16.1 | ×0.95 | 2 / 4 | flat |
| inference & infra | 1,449 | 51.9 | 49.5 | ×0.95 | 1 / 2 | flat |
| productivity & knowledge work | 1,660 | 59.9 | 56.1 | ×0.94 | 1 / 2 | flat |
| consumer apps | 1,398 | 52.2 | 45.2 | ×0.87 | 1 / 5 | **falling** |
| other | 288 | 10.8 | 9.3 | ×0.87 | 2 / 3 | mixed |
| hardware & compute | 516 | 19.3 | 16.6 | ×0.86 | 2 / 3 | mixed |
| devtools & IDEs | 1,829 | 72.2 | 54.7 | ×0.76 | 0 / 3 | mixed |
| RAG & retrieval | 344 | 14.0 | 9.8 | ×0.71 | 3 / 2 | mixed |
| coding agents | 3,505 | 142.7 | 99.8 | ×0.7 | 0 / 5 | **falling** |

## Table: finding types

| | Findings | Early (per 1k) | Late (per 1k) | Change | Big sources ↑ / ↓ | Verdict |
|---|---|---|---|---|---|---|
| build_request | 3,444 | 116.1 | 126.0 | ×1.09 | 1 / 1 | flat |
| debate | 2,812 | 94.7 | 102.9 | ×1.09 | 1 / 1 | flat |
| pain_point | 10,496 | 362.4 | 374.0 | ×1.03 | 0 / 0 | flat |
| workaround | 2,061 | 71.5 | 73.1 | ×1.02 | 1 / 0 | flat |
| tool_or_technique | 7,831 | 284.3 | 262.9 | ×0.92 | 0 / 1 | flat |
| link_shared | 488 | 18.3 | 15.7 | ×0.86 | 2 / 3 | mixed |
| tool_complaint | 1,405 | 52.6 | 45.4 | ×0.86 | 1 / 3 | mixed |

## Table: terms (50+ findings; keyword matches, approximate)

| | Findings | Early (per 1k) | Late (per 1k) | Change | Big sources ↑ / ↓ | Verdict |
|---|---|---|---|---|---|---|
| cyber | 259 | 4.6 | 14.2 | ×2.87 | 4 / 1 | **rising** |
| Fable | 317 | 6.9 | 16.0 | ×2.22 | 5 / 0 | **rising** |
| robotics | 252 | 5.9 | 12.2 | ×1.97 | 3 / 3 | mixed |
| Chinese models | 211 | 5.8 | 9.2 | ×1.54 | 4 / 2 | mixed |
| evals | 1,013 | 29.0 | 43.0 | ×1.48 | 3 / 2 | mixed |
| computer use/browser agents | 115 | 3.2 | 5.0 | ×1.48 | 5 / 0 | **rising** |
| local/open weights | 781 | 22.7 | 32.8 | ×1.44 | 5 / 0 | **rising** |
| security | 878 | 25.8 | 36.5 | ×1.41 | 3 / 0 | mixed |
| DeepSeek | 235 | 6.9 | 9.8 | ×1.4 | 3 / 1 | mixed |
| regulation/policy | 345 | 10.3 | 14.1 | ×1.35 | 3 / 1 | mixed |
| sandbox | 472 | 14.3 | 19.1 | ×1.33 | 4 / 2 | mixed |
| AGI/superintelligence | 127 | 3.9 | 5.1 | ×1.26 | 3 / 2 | mixed |
| slop | 160 | 5.2 | 6.1 | ×1.14 | 3 / 3 | flat |
| GPUs/Nvidia | 772 | 26.1 | 28.1 | ×1.08 | 5 / 0 | flat |
| education/students | 270 | 9.1 | 9.8 | ×1.07 | 2 / 2 | flat |
| agents/agentic | 7,072 | 242.5 | 254.0 | ×1.05 | 2 / 0 | flat |
| vibe coding | 202 | 7.0 | 7.2 | ×1.03 | 2 / 3 | flat |
| Kimi | 213 | 7.5 | 7.4 | ×0.99 | 4 / 2 | flat |
| prompt injection | 102 | 3.6 | 3.6 | ×0.99 | 3 / 2 | flat |
| background/async agents | 235 | 8.6 | 7.8 | ×0.91 | 3 / 2 | flat |
| jobs/layoffs | 375 | 13.8 | 12.4 | ×0.9 | 1 / 3 | flat |
| subagents/parallel agents | 338 | 12.8 | 10.7 | ×0.85 | 1 / 3 | mixed |
| voice | 287 | 10.8 | 9.2 | ×0.85 | 0 / 4 | **falling** |
| memory | 632 | 24.2 | 19.8 | ×0.82 | 1 / 3 | mixed |
| Qwen | 505 | 19.5 | 15.7 | ×0.81 | 2 / 3 | mixed |
| MCP | 374 | 14.6 | 11.4 | ×0.79 | 3 / 3 | mixed |
| Skills (agent) | 669 | 26.1 | 20.3 | ×0.78 | 0 / 4 | **falling** |
| ChatGPT | 396 | 15.9 | 11.6 | ×0.74 | 2 / 3 | mixed |
| OpenRouter | 140 | 5.7 | 4.0 | ×0.73 | 3 / 1 | mixed |
| AGENTS.md/CLAUDE.md | 130 | 5.3 | 3.7 | ×0.73 | 2 / 3 | mixed |
| pricing/rate limits | 687 | 27.6 | 20.0 | ×0.73 | 0 / 4 | **falling** |
| fine-tuning | 279 | 11.4 | 7.9 | ×0.71 | 1 / 3 | mixed |
| context window/compaction | 216 | 8.9 | 6.1 | ×0.7 | 2 / 4 | mixed |
| sycophancy | 67 | 2.9 | 1.7 | ×0.66 | 1 / 3 | mixed |
| Codex | 615 | 25.9 | 16.5 | ×0.64 | 1 / 4 | **falling** |
| image generation | 299 | 12.8 | 7.8 | ×0.62 | 1 / 5 | **falling** |
| hallucination | 208 | 9.1 | 5.2 | ×0.6 | 0 / 6 | **falling** |
| ads | 92 | 4.2 | 2.1 | ×0.56 | 0 / 5 | **falling** |
| RAG | 226 | 10.2 | 5.3 | ×0.54 | 0 / 4 | **falling** |
| healthcare | 243 | 11.0 | 5.7 | ×0.54 | 1 / 4 | **falling** |
| Perplexity | 127 | 6.0 | 2.6 | ×0.48 | 3 / 3 | mixed |
| Claude Code | 1,163 | 56.0 | 23.1 | ×0.42 | 0 / 5 | **falling** |
| Gemini | 465 | 22.5 | 9.1 | ×0.42 | 0 / 5 | **falling** |
| Ollama/LM Studio | 161 | 7.9 | 3.0 | ×0.42 | 4 / 1 | mixed |
| GitHub Copilot | 102 | 5.1 | 1.8 | ×0.41 | 0 / 6 | **falling** |
| Cursor | 308 | 15.6 | 5.2 | ×0.36 | 1 / 5 | **falling** |
| OpenClaw | 179 | 10.7 | 1.1 | ×0.15 | 0 / 6 | **falling** |
| Manus | 54 | 3.5 | 0.0 | ×0.12 | 0 / 2 | mixed |

## Table: monthly shape (per 1,000 findings)

| | 25/12 | 26/01 | 26/02 | 26/03 | 26/04 | 26/05 | 26/06 | 26/07 | 26/08 | 26/09 | 26/10 | 26/11 | 26/12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cyber | 1 | 2 | 1 | 1 | 14 | 4 | 9 | 18 | 14 | 20 | 14 | 6 | 8 |
| Fable | 0 | 0 | 0 | 0 | 0 | 0 | 50 | 38 | 8 | 16 | 2 | 26 | 4 |
| robotics | 5 | 4 | 5 | 8 | 10 | 2 | 7 | 6 | 11 | 19 | 25 | 3 | 3 |
| Chinese models | 10 | 4 | 4 | 5 | 6 | 7 | 12 | 14 | 6 | 9 | 5 | 8 | 10 |
| evals | 25 | 22 | 31 | 29 | 32 | 33 | 35 | 44 | 44 | 60 | 33 | 32 | 37 |
| local/open weights | 11 | 14 | 22 | 24 | 29 | 26 | 38 | 48 | 35 | 21 | 31 | 24 | 28 |
| security | 10 | 11 | 28 | 14 | 51 | 27 | 37 | 37 | 39 | 42 | 40 | 27 | 28 |
| DeepSeek | 7 | 4 | 3 | 5 | 13 | 10 | 7 | 11 | 13 | 9 | 8 | 10 | 8 |
| regulation/policy | 10 | 8 | 10 | 11 | 9 | 10 | 19 | 14 | 11 | 21 | 13 | 8 | 14 |
| sandbox | 13 | 13 | 11 | 13 | 10 | 25 | 22 | 24 | 24 | 16 | 23 | 8 | 8 |
| slop | 6 | 3 | 4 | 7 | 2 | 9 | 6 | 6 | 9 | 6 | 5 | 6 | 6 |
| GPUs/Nvidia | 39 | 38 | 22 | 22 | 18 | 26 | 22 | 27 | 32 | 14 | 33 | 46 | 25 |
| education/students | 11 | 8 | 7 | 9 | 5 | 18 | 10 | 10 | 9 | 5 | 12 | 12 | 10 |
| agents/agentic | 186 | 194 | 272 | 284 | 237 | 276 | 246 | 247 | 277 | 272 | 248 | 235 | 218 |
| vibe coding | 19 | 6 | 4 | 5 | 8 | 8 | 6 | 5 | 6 | 5 | 12 | 4 | 12 |
| Kimi | 19 | 12 | 9 | 4 | 6 | 4 | 4 | 26 | 4 | 2 | 6 | 0 | 1 |
| background/async agents | 6 | 4 | 7 | 10 | 8 | 14 | 12 | 14 | 6 | 6 | 7 | 3 | 8 |
| jobs/layoffs | 14 | 14 | 14 | 13 | 16 | 15 | 8 | 13 | 13 | 9 | 11 | 18 | 16 |
| subagents/parallel agents | 5 | 12 | 21 | 11 | 10 | 12 | 12 | 17 | 8 | 10 | 14 | 10 | 2 |
| voice | 8 | 8 | 10 | 13 | 12 | 14 | 10 | 7 | 9 | 11 | 7 | 6 | 17 |
| memory | 19 | 22 | 23 | 30 | 24 | 25 | 22 | 26 | 26 | 15 | 20 | 14 | 17 |
| Qwen | 20 | 15 | 17 | 24 | 23 | 28 | 13 | 10 | 27 | 12 | 15 | 14 | 15 |
| MCP | 33 | 25 | 10 | 12 | 7 | 12 | 10 | 13 | 13 | 16 | 10 | 14 | 3 |
| Skills (agent) | 23 | 20 | 27 | 38 | 27 | 26 | 22 | 26 | 26 | 18 | 10 | 21 | 22 |
| ChatGPT | 13 | 26 | 13 | 18 | 10 | 15 | 7 | 15 | 21 | 9 | 9 | 9 | 7 |
| pricing/rate limits | 24 | 24 | 23 | 27 | 36 | 30 | 26 | 23 | 15 | 18 | 23 | 26 | 16 |
| fine-tuning | 19 | 18 | 8 | 12 | 12 | 6 | 6 | 7 | 8 | 12 | 8 | 6 | 4 |
| context window/compaction | 7 | 12 | 10 | 8 | 8 | 8 | 5 | 4 | 8 | 8 | 5 | 8 | 5 |
| Codex | 10 | 14 | 37 | 29 | 37 | 26 | 22 | 30 | 19 | 11 | 15 | 9 | 9 |
| image generation | 24 | 15 | 10 | 8 | 19 | 8 | 11 | 10 | 7 | 10 | 5 | 7 | 7 |
| hallucination | 18 | 11 | 12 | 7 | 9 | 4 | 8 | 8 | 3 | 5 | 5 | 2 | 5 |
| RAG | 13 | 16 | 6 | 11 | 8 | 11 | 6 | 8 | 7 | 4 | 4 | 4 | 1 |
| healthcare | 11 | 10 | 4 | 7 | 13 | 27 | 12 | 2 | 7 | 4 | 3 | 8 | 8 |
| Claude Code | 52 | 57 | 62 | 63 | 68 | 45 | 38 | 29 | 23 | 15 | 29 | 20 | 14 |
| Gemini | 28 | 33 | 23 | 20 | 17 | 26 | 8 | 12 | 8 | 5 | 9 | 12 | 10 |
| Ollama/LM Studio | 11 | 14 | 5 | 7 | 10 | 4 | 5 | 3 | 6 | 0 | 2 | 3 | 2 |
| Cursor | 28 | 32 | 9 | 15 | 10 | 7 | 8 | 7 | 9 | 3 | 5 | 1 | 4 |
| OpenClaw | 0 | 4 | 29 | 16 | 10 | 5 | 3 | 2 | 2 | 2 | 1 | 0 | 0 |

