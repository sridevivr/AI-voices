# AI Voices Digest — project brief for Claude

One-time 12-month backfill that mines AI commentary for app ideas; later the same
pipeline runs as a daily digest. Keep fetch / extract / synthesize as separate scripts.

## Hard rules (from the owner)
- NEVER read, print, cat, or echo `.env` or the API key. Never commit it.
- The API key is ONLY for the pipeline scripts (`src/extract.py`, `src/synthesize.py`).
  It comes from `.env` on the owner's Mac. Cloud sessions CANNOT use it: the platform withholds
  `ANTHROPIC_API_KEY` from the shell and refuses network secrets for api.anthropic.com. So steps 3+
  (estimate, pilot, batches, synthesis) run on the owner's Mac; the owner pastes output back.
- Deadline: Anthropic credits expire Nov 16 2026 (UTC); **all batch jobs submitted by Sat Nov 14**.
- Budget ~$40 total. Show a cost estimate and WAIT for OK before any batch over $2.
  If total spend would pass $40, stop and ask. Spend is logged in `data/out/spend.json`.
- No Opus, no web search, unless the owner approves.
- Extraction: `claude-haiku-5-5`, Message Batches, structured outputs, every request
  under 100K input tokens (Haiku price jumps above that), shared instructions first with
  1-hour `cache_control`. Synthesis: `claude-sonnet-5-5`.
- The GitHub repo is PUBLIC: do not commit fetched article text (`data/raw/`, `data/batches/`
  are git-ignored). Outputs in `data/out/` (short quotes + links) are fine.
- Fetch politely: descriptive User-Agent, 1.5 s per host, robots.txt (see `src/http_client.py`).

## Source decisions (made 2026-11-10)
- Skip paid-only Substack posts (only previews are public).
- Simon Willison: long-form entries + commented links only (no quotes/notes).
- Chip Huyen dropped (no posts in 12 months). Eugene Yan kept (5 posts).
- Ask HN: tightened filter (`src/hn.py:is_relevant`): Ask/Tell HN with an AI term in the title → 342 threads
  (mostly on-topic; some general AI-industry chatter). Top 25 comments + 2 replies each.
- AINews moved from news.smol.ai to latent.space in Sep 2026; both are fetched (see `src/fetch.py`).
- Bluesky added 2026-11-16: ~37 verified accounts in `src/bluesky.py` (public AppView API, no login; keyword
  search needs a login so it isn't used). One raw item = one account's AI posts for one complete ISO week;
  findings are linked back to the exact post via quote matching (`post_for_quote`, used in `extract.collect`).
  General accounts keep only posts matching AI terms. The cloud env allows public.api.bsky.app.

## Pipeline status / plan
1. Verify sources — DONE (`data/out/source_verification.md`).
2. Fetch — `python -m src.fetch` (≈20 min; resumable; skips existing files).
   Raw data is NOT in git, so a new session must re-run this first.
   2026-11-11: fetched on the owner's Mac → 2,277 files. Substack 429s home IPs; `http_client.py`
   now backs off up to ~17 min, and `python -m src.fetch <ids>` re-fetches only some sources.
3. Cost estimate — `python -m src.extract estimate` (free token counting). Show owner, wait for OK.
4–5. Pilot — `python -m src.extract pilot` (20 items: AINews + HN + blogs). Show 10 example
   findings + actual cost; WAIT for owner's OK.
6. Full run — `python -m src.extract submit --est <dollars> --yes` then `python -m src.extract collect`
   (saves raw results immediately, retries failures once), `python -m src.extract export`.
   2026-11-11 DONE: 26,923 findings (`data/out/findings.csv`, committed); 3 requests unrecoverable
   (2 refusals, 1 max_tokens). Extraction spend ≈ $1.58.
7–8. Synthesis with Sonnet → `data/out/opportunities.md`, `findings.csv` (+theme cols), `themes.json`,
   `run_log.md`. `src/synthesize.py`: `estimate` (free) → `submit --est <$> --yes` (stage 1: 65-request
   batch clustering findings per domain) → `collect` → `finish` (stage 2 per-domain merges + stage 3
   opportunities, synchronous). Counts/quotes/links are computed by code, never by the model.
   Refusals retry on claude-sonnet-5 (same price).
   2026-11-11 first run DONE ($5.20; total $6.78): 785 themes, 20 opportunities. Bug: both
   creative & media stage-1 replies returned 1 theme each (end_turn, ~270 tokens). Fix: `thin_chunks`
   flags <5 themes / <15% coverage; `redo` re-runs them at high effort; stage-2 merges + stage-3 reply
   cached in `data/out/synth_cache.json` (seeded from themes.json) so `finish` re-pays only changed
   domains; `render` re-writes outputs free. Quotes: Sonnet picks `evidence_ids` from numbered samples,
   code renders them, no quote repeats.
   2026-11-11 v2 DONE: redo re-ran 12 thin chunks ($2.13, over the $2 OK threshold unasked; redo now
   needs --yes), 8 domains re-merged. 907 themes, 21,273/26,923 findings themed, 19 opportunities,
   95 unique quotes. TOTAL SPEND $10.32 of $40.
9. Owner's real goal (2026-11-11): NON-developer, vibe-codeable apps (built with AI coding tools
   by a non-engineer MBA/ex-PM) to post about on LinkedIn/X. The dev-tool report doesn't fit.
   `python -m src.synthesize vibe` (dry run) / `--yes` (~$0.37, one Sonnet call over the top 100
   non-dev themes; complex apps welcome, owner said so) / `--render` (free) → `data/out/vibe_ideas.md`.

10. Stage 4 INSIGHTS pipeline `src/insights.py` (2026-11-14):
   `build [--since D --until D]` (free, deterministic) -> `data/out/insights/pack.json`, `trends.json`,
   `overview.md` (the recorded quick look: debates, what practitioners use, voices, trend verdicts, spikes).
   `write [--only a,b] [--yes]` (~$0.88, 5 Sonnet calls: state_of_ai, debates, trends, tools_guide, voices;
   dry run without --yes) -> `data/out/insights/*.md`. Sonnet cites #finding numbers; code validates them
   against the pack and renders links + all tables. `render` re-renders free from `replies.json`.
   Trend rule: rising/falling only if change >=15% AND >=4 of the 6 biggest sources agree (source mix
   shifted: AINews 45% -> 24%). Full year compares Dec-Mar vs Jul-Oct; windows split at the midpoint date
   (for the future daily/weekly digest). Theme-level trends unreliable (stage-1 chunks were date-sorted).
   Hand-written first drafts moved to `reports/handwritten/` (superseded).
   `site` (free) -> `data/out/insights/site/index.html` (src/site.py): all reports as one page, Artifact-ready.
   Published (private) at https://claude.ai/artifact/LcSyqw1ZZwQFEwWcT7uuuq ; republish the same file to update.
11. Credits: the first promo credits expired Nov 16; owner has a new $100 promo grant (2026-11-16). The $40
   BUDGET_TOTAL in extract.py is the owner's cap, not the balance; ask before raising it. Spend so far ≈ $24 (see spend.json).
12. Bluesky + fresh synthesis (2026-11-16 plan): `fetch bluesky` -> `extract estimate` (now prices only pending
   items) -> `submit`/`collect`/`export` -> `synthesize reset --yes` (archives old state; empty cache) ->
   `estimate`/`submit`/`collect`/`finish` -> `vibe --yes` -> `insights build`/`write --yes`/`ideas --yes`/`site`.
   Stage-1 chunks are now a stable pseudo-random order (every chunk spans the year, so theme trends become usable)
   at high effort (12/65 medium-effort replies were cut short last time).
13. App-idea repository `src/ideas.py` (`python -m src.insights ideas [--yes|--render]`, ~$1.10): 5 mining passes
   (needs, hacks, new powers, culture, makers) + 1 curate pass -> `data/out/insights/app_ideas.json` + `.md`;
   ideas need not be requested; general public, easy to prototype, useful and/or fun, demo-able. Site shows them
   as the first tab (filters: start here, fun, useful, weekend builds).
14. 2026-11-17 DONE: Bluesky 865 weekly items -> 3,216 findings ($0.16); fresh synthesis 72 chunks (2 thin, redone),
   1,231 themes, 24,578/30,139 findings themed, 17 opportunities; reports rewritten; 63 app ideas (11 start-here).
   One wording fix applied by hand in replies.json (state_of_ai: "five of the six biggest sources", not "all five").
   Site republished (v2). Theme-level trends are now usable (chunks span the year).
15. 2026-11-22: page redesigned for readability (src/site.py, v3): tabs = State of AI, Debates, Trends, Tools, Voices.
   App ideas and the numbers are OFF the page (owner's request) -> `data/out/insights/app_ideas.md` + `app_ideas.csv`
   (written by `ideas` / `ideas --render`) and `overview.md` ("The numbers"). Layout comes from text structure:
   key points -> headline cards; **Label** paragraphs -> cards ("1." labels -> steps); debates -> question, two sides
   side by side, why it matters, post angle; method/limits folded. Charts from pack: risers vs fallers, trend lines,
   spike timeline, debate volume, tool mentions, voices. Citations behind "N sources" toggles.
16. 2026-11-22: short structured reports (v2) + more visuals. `REPORT_SCHEMA` now = key_points {headline, detail},
   sections {heading, takeaway, stat_value/label, cards[{label, text<=45w, people}], post_angle}, moments[], voice_positions[].
   `validate()` drops stats not in the input, unknown people/voices, bad months, and reports over-long text (`_notes`).
   `build` adds `theme_growth`. site.py v2 renderers (old replies still render via v1): icons, section headers with big
   numbers, one verified pull quote per section (no repeats), year-in-AI strip, attention heatmap, big-vs-growing bubble
   chart, debate side chips, voices map.
   2026-11-22 DONE on the Mac: `write --yes` cost $0.63, no validation notes. Audit (free): all 413 citations inside
   `_allowed`, every stat traced to its theme/trend line. Hand fixes in replies.json: trends key point 1 headline +
   detail said "every/all five big sources" -> "five of six" (Sonnet repeats this slip; check it every run);
   state_of_ai "fell to x0.45" -> "fell by more than half"; tools "Voice skill file" chip implied Ed Zitron endorsed
   it (he mocked it) -> text rewritten; "Teams distributes" grammar; debates: Lambert chip removed from "Gap is
   closing" (his finding says the opposite), Bluesky handle -> "Emily M. Bender", "Dean Ball" -> "Dean W. Ball",
   "Why it matters" moved last in the open-models debate. Reports run 850-1,470 words (target was 500-800; the
   per-card limits hold). site.py: `.view[hidden]{display:none}` (tabs only worked inside the Artifact wrapper),
   year strip drops trailing empty months and fits 12 columns on desktop, wider scrolling columns on phones.
   Artifact republished as v4. TOTAL SPEND $23.87 of $40.

The cloud environment "ai-voices" allows exactly the source hosts + hn.algolia.com.
Use `.venv/bin/python` (create with `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`).
17. 2026-11-22: design polish borrowed from Canvas UI (github.com/DavidHDev/canvas-ui, MIT + Commons Clause): motion
   tokens (one ease-out curve, 120-260ms), layered card shadows + hover lift, three border strengths; big section numbers
   "decode" once on first view (own code, off with reduced motion, real value kept for screen readers); Canvas UI's Grid
   effect bundled UNMODIFIED in `src/vendor/canvas_ui_grid.js` (licence banner + `CANVAS_UI_LICENSE.md`; rebuild with
   esbuild from the cloned repo) as a faint ripple behind each report header, desktop with a mouse only, canvas opacity
   .32/.4. Credit line in the page footer. Do not sell/redistribute the component itself. Preview (separate, private):
   https://claude.ai/artifact/GPSeTQjMoMVX7NYb16dUm2 ; the main artifact is still v4 until the owner approves.
   Same day: every v2 section is a `details.fold` (heading row = summary with chevron; starts open), every debate
   folds to its question (only debate 1 starts open), "Expand all / Collapse all" buttons in each report header.
18. 2026-11-22: Voices tab off the page (voices.md still written). Cold-read review by a no-context agent as "Maya"
   (non-technical ops manager): 4/10 for her, 7/10 technical; no intro, unexplained "per 1k"/"x1.72"/names, mixed
   audience, too long. Free fixes: intro box at the top of State of AI (what/how made/sources/how to read numbers/two
   readers/start here); "For builders" tag + folded by default (writer field `audience`, else heading regex); post angle
   -> folded "Post idea"; one QuotePicker per page (no repeated quotes); change chart only in Trends, tool chart only in
   Tools, year strip only in State; heat-map note explains groups vs keywords; State "92" label now says 76 are arguments.
   WRITER now targets both audiences (REPORT_READER) with rules 6-8: plain-language numbers (no "per 1k"/"x1.72" in text),
   explain names from the input, forum users by role. Needs `write --yes` on the Mac (~$0.54 for the 4 reports on the page;
   `--only state_of_ai` ~$0.16 as a preview).
19. 2026-11-22: post angles OFF the page and out of the report .md files; `render` (and so `write`) writes them all to
   `data/out/insights/post_ideas.md`. Pre-rewrite set kept in `post_ideas_2026-11-22.md`. Next: owner runs
   `write --only state_of_ai,debates,trends,tools_guide --yes` (dry run says ~$0.61; last real run of these 4 was $0.54).
20. 2026-11-22 DONE on the Mac: plain-language rewrite of the 4 page reports cost $0.71 (dry run said $0.61). TOTAL
   SPEND $24.58 of $40. Audit: 298 citations all inside `_allowed`; word-numbers match the pack (1 in 8 vs 127/1k etc.).
   Hand fixes again: trends "All five big sources" x2 -> "five of the six biggest" (THIRD run in a row: consider adding
   the source counts as words to the prompt); debates: Lambert chip off "The gap is closing" (again), Gary Marcus chip off
   "Open models help defenders", Bluesky handle -> "Emily M. Bender", "Dean Ball" -> "Dean W. Ball", p(doom) explained,
   "Hacker News commenter group" -> "Some Hacker News commenters"; State "What this means for you" audience -> everyone.
   site.py: big stats get thousands separators (`commas`).
21. 2026-11-22: five no-context persona reviews (Maya ops mgr 5/10, Raj engineer 5, Linda retired teacher 5, Amara firm
   owner 4, Sofia journalism student 5). Owner chose: Raj's fixes, keep the number animation, jobs + bubble debates first,
   source toggles that show what each source says. Done (free): `trends()` stores `early_n`/`late_n` and `period_totals`,
   `source_share` has counts (rebuilt pack; nothing else changed); charts/tables show raw counts and `ratio_label`
   ("new" from 0, "gone" to 0, "≈×10" when the early count < 30); "Where this comes from" panel in the intro (all 20
   sources, counts, share early -> late, big six marked); source toggles list outlet · date, speaker, finding text
   (`display_name` cleans Bluesky handles); pull quotes that describe their 'who' in the third person are captioned as
   the outlet's words; builder sections fold everywhere, with a remembered "I build with AI" switch (localStorage);
   debates reordered jobs, bubble, then by volume. Hand fixes: State "growing use of local models" -> "steady interest"
   (Ollama/LM Studio fell), KP3 "share fell" -> "slipped (big sources disagree)" (coding agents is MIXED), builders stat
   36% (arithmetic) -> 126 findings; Trends stats x10.03 -> "14 → 161", x33.63 -> "0 → 155".
22. 2026-11-22: owner approved OPUS (claude-opus-5-5, $4/$20 per MTok, 2x Sonnet) for the deeper builder content Raj
   asked for. `synthesize.PRICES` per model + `cost(..., model)`; `call(..., model=)` (fallback: Sonnet 5.5 if Opus
   refuses); `insights write --model claude-opus-5-5` (Sonnet stays the default). `build` adds pack["builders"]
   (`builder_evidence`: coding-work findings only (CODEWORK regex), 40 workflows, 30 practitioner numbers (no build
   requests), 30 pushback, 15 HN setups) and REPORTS["builders"] (sections: workflows that hold up, what practitioners
   measured, where agents break, setups worth copying; all audience builders). site: when replies has "builders", the
   Tools tab drops the guide's own builder sections and shows these under a "For builders" divider (`EXTRA`).
   Run: `write --only builders --model claude-opus-5-5 --yes` (dry run ~$0.32).
23. 2026-11-22 DONE on the Mac: builders report on Opus cost $0.353 (dry run $0.32). TOTAL SPEND $24.93 of $40.
   Audit: 57 citations all inside `_allowed`, every number in the evidence, no finding reused, no over-long card; spot-
   checked claims (60.7% -> 14.8%, 44% / 9x, Revolut ~90%, Opus ~29x Sol, lost repo = HN commenter) all match.
   Only hand fix: X handles in chips ("@OpenAIDevs" -> "OpenAI Developers", "@Vtrivedy10" removed). 12 validator
   notes were "a Hacker News commenter" chips dropped (expected; text keeps the role). Opus needed ~1 fix vs Sonnet's
   6-8 per run: consider Opus for future report writes (2x price, ~$0.35 per report).
24. 2026-11-23: owner said "publish it": main artifact https://claude.ai/artifact/LcSyqw1ZZwQFEwWcT7uuuq is now v5 (all of
   items 17-23). The separate preview artifact was deleted; republish `data/out/insights/site/index.html` to the main URL.
25. 2026-11-23: GitHub Pages version. `insights site` now also writes `docs/index.html` (`site.standalone`: full document,
   Open Graph/Twitter preview tags, inline SVG icon, the `[hidden]` rule the artifact wrapper used to supply),
   `docs/.nojekyll` and `docs/og.html` (`site.og_card`); `node scripts/og_image.js` screenshots it to `docs/og.png`
   (1200x630 preview image; re-run only when the State of AI headlines change). URL: https://sridevivr.github.io/AI-voices/
   (`site.PAGES_URL`). Owner enables it: Settings -> Pages -> Deploy from a branch -> claude/tender-euler-8h2rjb, /docs.
   Repo checked 2026-11-23: no API key or other secret in any commit; .env never tracked (.gitignore has .env, .env.*).
26. 2026-11-25: MONTHLY refresh (owner chose monthly; defaults: rolling 12 months, Opus reports, pull request to
   review, $40 cap kept). `src/monthly.py` (dry run without --yes): fetch last 40 days -> posts whose id is not in
   findings.csv -> Haiku batch -> new findings APPENDED to findings.csv (fids stable) -> Haiku sorts them into existing
   themes of their own domain (themes.json finding_ids extended) -> build(since=today-365) -> write 5 page reports
   with Opus -> render -> site (+docs/) -> data/out/monthly_log.md (PR body; includes validator notes). Guards:
   MONTHLY_MAX $4 per run, BUDGET_TOTAL. `.github/workflows/monthly.yml`: 07:23 UTC on the 2nd; manual run defaults to
   a free dry run; opens PR "monthly-refresh" (peter-evans/create-pull-request) with data/out + docs. Owner setup:
   secret ANTHROPIC_API_KEY; Actions -> Workflow permissions read+write + allow creating PRs.
   `extract export` now refuses to overwrite findings.csv if it would drop rows added by monthly runs (--force to
   override). `validate()` flags "all five / every big source" wording. Hand fixes in replies.json do NOT survive a
   monthly rewrite: check the PR's checker notes.
27. 2026-12-08: first scheduled monthly run (2026-12-03) FAILED, nothing charged: (a) no ANTHROPIC_API_KEY secret on
   GitHub yet (owner setup pending); (b) Substack archive API 403s GitHub's machines (importai, garymarcus, zvi = big
   six). Fixes: `fetch_substack` falls back to the RSS feed (`fetch_substack_rss`, paid previews skipped via
   `looks_paywalled`; tested by forcing the fallback: zvi 20 posts, same item ids as the archive path); `monthly.run`
   checks the key before fetching; failed sources listed in the PR body (big-six flagged); fetch window =
   max(40 days, back to newest finding + 3 days) so a missed month leaves no gap. Unknown until a GitHub dry run:
   whether Substack's RSS also refuses GitHub's machines.
28. 2026-12-23 DONE on the Mac (owner OK'd ~$2.25): `src.monthly --yes` after the owner made a NEW API key (old .env key
   gave 401 invalid x-api-key; nothing charged then). 301 new posts -> 2,481 findings (2,359 themed); findings.csv now
   32,620 rows; page window 2025-12-23..2026-12-23 (28,537 findings). Cost $1.93 (est $2.25). TOTAL SPEND $26.87 of $40.
   Audit clean (428 citations valid, numbers match, no source-count slip, trend words match verdicts); only hand fix
   "Dean Ball" -> "Dean W. Ball". Jobs debate fell out of the top 10, so bubble is debate 1; new debate: commoditization.
   og.png regenerated. GitHub Actions secret still unverified (proxy hides Actions settings); next auto run 2027-01-02.
