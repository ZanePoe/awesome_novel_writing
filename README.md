🌐 **English** · [简体中文](locales/zh/README.md) · [Español](locales/es/README.md) · [हिन्दी](locales/hi/README.md) · [Français](locales/fr/README.md)

# awesome_novel_writing

**A curated collection of AI novel-writing apps, long-form creation agents, writing skills, style-revision tools and screenplay-adaptation projects.**

Curated AI novel-writing apps, long-form fiction agents, writing skills, revision tools, and screenplay workflows — with evidence-linked descriptions and reproducible GitHub maintenance rankings.

Find tools by the actual creation workflow: from inspiration, settings and outlines to chapters, continuity checks, revision and adaptation. The focus is on projects whose implementation is inspectable on GitHub, while unverified licenses and additional license terms are labeled explicitly.

[Category index](#category-index) · [Project details](docs/projects.md) · [Ranking views](docs/rankings.md) · [Method](docs/methodology.md) · [Research log](docs/research.md) · [Contributing](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[Inspiration / worldbuilding / characters] --> B[Outline / chapter plan]
    B --> C[Chapter writing]
    C --> D[Facts / foreshadowing / continuity check]
    D --> E[Style revision / human review]
    E --> C
    E --> F[Screenplay adaptation / film narration]
```

The diagram is a selection path; individual projects cover different scopes. The first release is a curated starting point and does not claim to list every project; stars and development activity do not equal the quality of finished fiction.

## Jump to a category

[Novel-writing software and workbenches](#novel-writing-software-and-workbenches) · [Automated writing agents and creation engines](#automated-writing-agents-and-creation-engines) · [Long-form creation skills and method frameworks](#long-form-creation-skills-and-method-frameworks) · [Style extraction and voice modeling](#style-extraction-and-voice-modeling) · [Style revision, de-templating and quality checks](#style-revision-de-templating-and-quality-checks) · [Screenplays, short-drama adaptation and film narration](#screenplays-short-drama-adaptation-and-film-narration) · [Creative writing evaluation tools](#creative-writing-evaluation-tools)

## Current coverage

**68 projects, covering all 14 deduplicated reference projects.** Feature review: 2027-01-02; metrics snapshot: `2027-01-02T09:16:19+00:00` (UTC).

Within each category, projects are grouped by maintenance tier first, then ranked by a blend of stars (40%), 90-day commit activity (35%) and the most recent default-branch commit (25%); archived projects come last. **The maintenance score does not measure novel quality, literary level, or one-click book-completion success.**

## Category index

`★` marks a user-provided reference project. Each entry has exactly one primary category; software, Skills, method frameworks and evaluation tools are compared separately. Feature descriptions come from public documentation; no third-party project was installed or executed.

| Category | Count | Top-ranked projects |
| --- | --- | --- |
| Novel-writing software and workbenches | 19 | Pagekin, Biz Novel Studio, novelWriter |
| Automated writing agents and creation engines | 7 | InkOS, Openwrite, Fibb |
| Long-form creation skills and method frameworks | 12 | Oh Story, chinese-novelist, webnovel-writer |
| Style extraction and voice modeling | 6 | xin-skills Novel Style Lock, Writing Voice Skill, WriterDNA |
| Style revision, de-templating and quality checks | 13 | DeepSeek Harness Prose Standard, Humanizer, avoid-ai-writing |
| Screenplays, short-drama adaptation and film narration | 10 | Toonflow, drama-skills, shuohao-skills |
| Creative writing evaluation tools | 1 | Longform Writing Bench |

### Novel-writing software and workbenches

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Pagekin](https://github.com/EthanYoQ/Pagekin) ★ | Long-form writing workbench covering settings, chapter blueprints, drafting, review and revision. | Desktop app | 4,208 | 8,272 | 2027-01-02 | 89.0 | GPL-3.0 |
| [Biz Novel Studio](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant) ★ · License caution | Organizes whole-novel production around worldbuilding, characters, chapter-by-chapter writing and checks. | Desktop / self-hosted workbench | 3,994 | 1,590 | 2027-01-01 | 88.6 | AGPL-3.0 + commercial addendum |
| [novelWriter](https://github.com/saga-soft/novelWriter) | Plain-text novel editor using Markdown-like formatting and lightweight metadata tags for assembling multi-document long fiction and cross-references. | Desktop app (plain-text Markdown-style) | 3,309 | 416 | 2026-12-31 | 86.7 | GPL-3.0 |
| [Reveric](https://github.com/looplj/reveric) ★ · License caution | Desktop creation workbench that connects long-form novels, screenplay adaptation, storyboarding, a 3D director's desk and editing through agents. | Local-first desktop creation workbench | 1,298 | 594 | 2026-12-31 | 84.5 | AGPL-3.0 + Section 7 attribution |
| [StoryForge](https://github.com/yuanbw2025/storyforge) | Local-first storytelling tool covering novel creation, story adaptation and interactive experiences. | Creation workbench | 1,138 | 5,896 | 2027-01-02 | 84.5 | MIT |
| [NeuroBook](https://github.com/notnotype/neuro-book) | Organizes long-form writing with an editor, project files and extensible tools. | Creation IDE / preview | 897 | 14,722 | 2027-01-02 | 83.6 | AGPL-3.0 |
| [Denova](https://github.com/alfredxw/denova) ★ | Puts novels, interactive stories, a lore library and agent tools in one workspace. | Creation platform | 1,119 | 283 | 2026-12-30 | 80.3 | Apache-2.0 |
| [ZenStory Workbench](https://github.com/zenstory-ai/zenstory) | Browser-based AI novel/short-fiction/short-drama script workbench where chat directly reads and writes project files: file tree, Markdown editor and writing agent side by side; creates/rewrites outlines, character cards, world settings and chapter files, compares selection de-AI-flavor rewrites, supports undo, and keeps AI memory (about 32k recent chat + 32k relevant manuscript context); 14 built-in Skills (continuation, short-form writing, openings, hooks, short-drama adaptation/synopsis/episode outlines, polish, pacing, de-AI-flavor, characters, worldbuilding, etc.), SKILL.md import/export, reference-novel TXT analysis (up to 300k characters); available online at app.zenstory.ai with registration/login, self-hostable under AGPL-3.0, and connectable to external agents via the `npx zenstory` CLI (Claude Code/Codex/OpenClaw). | Conversational web creation workbench | 152 | 891 | 2026-12-29 | 76.4 | AGPL-3.0 (root) / MIT (CLI) |
| [OpenFic](https://github.com/syrizelink/OpenFic) | Supports long-form co-creation with settings, characters and customizable Prompt/Agent workflows. | Cross-platform app | 1,379 | 100 | 2027-01-02 | 76.1 | Apache-2.0 |
| [Goink](https://github.com/sigpanic/goink) | Writing system combining agent writing decisions, structured memory and post-writing state checks. | Desktop app | 580 | 304 | 2026-12-14 | 74.6 | AGPL-3.0 |
| [Easy Writing](https://github.com/yilujian/easy-writing) ★ | Local chapter editing, word-count statistics, AI-assisted creation and work management. | Desktop app | 1,084 | 17 | 2026-12-23 | 62.9 | AGPL-3.0 |
| [Novel Studio](https://github.com/bbaz123/novel-studio) | Editor combined with story settings, character state, foreshadowing management and continuity checks. | Local web workbench | 11 | 108 | 2026-12-27 | 58.5 | MIT |
| [AI Novel Generator](https://github.com/YILING0013/AI_NovelGenerator) | Keeps characters, relationships, story plans and manuscripts in a project; candidate text is generated, then reviewed and saved by the author. | Local workbench | 6,767 | 5 | 2026-11-05 | 53.9 | AGPL-3.0 |
| [NovelClaw](https://github.com/iLearn-Lab/NovelClaw) | Organizes long-running creation with chapter drafts, inspectable runs, review and editable memory. | Self-hosted workbench | 385 | 4 | 2026-12-26 | 52.9 | MIT |
| [Vela](https://github.com/heider-x/vela) | Combines outlining, drafting, rewriting and review with a local RAG library. | Desktop IDE | 595 | 10 | 2026-10-19 | 46.6 | GPL-3.0 |
| [51mazi](https://github.com/xiaoshengxianjun/51mazi) | Novel editor and creation-assistance tool with AI writing and writing-material features. | Desktop app | 525 | 0 | 2026-08-31 | 28.1 | MIT |
| [QingZhu](https://github.com/FlickeringLamp/ai-novelist) | Explores AI text co-creation through tool calling and human-in-the-loop review. | Desktop creation tool | 227 | 0 | 2026-07-25 | 23.0 | MIT |
| [xnovelist](https://github.com/giapnguyen74/xnovelist) | Organizes manuscripts locally in the browser while you supply models for AI writing assistance. | Browser-local app | 13 | 0 | 2026-06-08 | 11.7 | MIT |
| [Agnes Creative OS](https://github.com/MXD706/agnes) · License caution | Novel workbench spanning worldbuilding, characters, plot, chapters, review and long-term memory. | Local workbench | 3 | 0 | 2026-05-27 | 7.0 | Unverified |

### Automated writing agents and creation engines

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [InkOS](https://github.com/Narcooo/inkos) ★ | Creation-agent system supporting story planning, writing, review and revision. | Creation agent / workbench | 11,943 | 98 | 2026-12-13 | 78.5 | AGPL-3.0 |
| [Openwrite](https://github.com/LiPu-jpg/Openwrite) | Organizes novel creation, style processing and content review through AI workflows. | Creation engine | 1,160 | 181 | 2026-12-30 | 78.0 | Apache-2.0 |
| [Fibb](https://github.com/Ckokoski/Fibb) | Local-first autonomous AI writing agent for fiction and nonfiction authors, orchestrating research, outlining, drafting, revision, formatting, and launch prep with user keys. | Local-first autonomous writing Agent | 143 | 73 | 2026-11-02 | 54.2 | MIT |
| [novel-harness / Storyteller](https://github.com/Dankular/Storyteller) · License caution | Supports chaptered long-form writing with story settings, plot points, a foreshadowing ledger and continuity records. | Writing harness | 0 | 0 | 2026-09-12 | 7.2 | Unverified |
| [Novelist Agent](https://github.com/AxolDad/novelist) · License caution | Maintains characters, plot and voice across a long novel using database memory and multi-reviewer mechanisms. | Agent system / alpha | 2 | 0 | 2026-01-06 | 4.3 | Unverified |
| [Long-Novel-GPT](https://github.com/MaoXiaoYuZ/Long-Novel-GPT) · License caution | Organizes long-novel generation through layered expansion of outlines, chapters and text. | Long-form generator / agent | 1,268 | 0 | 2025-11-05 | 25.1 | Unverified |
| [Kimi Writing Agent](https://github.com/Doriandarko/kimi-writer) · License caution | Uses a model to plan, write, manage files and recover long-form work from context summaries. | CLI / agent | 604 | 0 | 2025-11-08 | 22.5 | MIT + commercial attribution clause |

### Long-form creation skills and method frameworks

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Oh Story](https://github.com/zenstory-ai/oh-story) | Web-fiction writing skill pack for coding agents (14 Skills): genre/market scan, long/short-form deconstruction, golden first three chapters and chapter outlines, long/short serial writing, old-manuscript import and continuation, multi-perspective review, publishing metadata, de-AI-flavor revision and cover generation; stores settings/outlines/body as files and tracks foreshadowing, character state and author-truth/reader-known timelines in `_tracking-state.json`. | Agent skill pack | 10,140 | 173 | 2027-01-02 | 86.1 | MIT |
| [chinese-novelist](https://github.com/PenglongHuang/chinese-novelist-skill) ★ | Assists Chinese-language novel creation through Q&A, creation memory and chapter constraints. | Agent Skill | 6,928 | 65 | 2026-12-31 | 78.8 | MIT |
| [webnovel-writer](https://github.com/lingfengQAQ/webnovel-writer) | Supports long serialized web-novel writing with layered planning, story state and retrieval. | Agent plugin / skill | 8,329 | 24 | 2026-12-31 | 74.0 | GPL-3.0 |
| [webnovel-writer-opencode](https://github.com/lujih/webnovel-writer-opencode) | Adapts the long-form web-novel workflow to OpenCode and adds writing-management features. | OpenCode port / extension | 234 | 218 | 2026-12-26 | 72.5 | GPL-3.0 |
| [Oh Story DSH](https://github.com/zenstory-ai/oh-story-dsh) | Open-source community plugin for DeepSeek Harness (DSH) v0.2.0 that adds four visual workbenches (novels, short dramas, interactive games, video recaps) to DSH Web: reuses native DSH agents/sessions/models/approval, keeps works as plain Markdown/JSON/media files in the local workspace, and bundles Oh Story 0.14.0 (14 Skills/7 Roles), Drama Skills 0.14.3 (12 Skills), NovelToGame 0.10.0 (5 Skills) and video-recap-skills 1.1.0 (2 Skills); provides editor-chat sync, an infinite drama canvas, a playable game sandbox, video preview with per-segment narration editing, and media API configuration with key masking. | Visual creation plugin (DeepSeek Harness) | 973 | 65 | 2027-01-02 | 72.5 | MIT |
| [NovelToGame](https://github.com/zenstory-ai/novel-to-game) | Five Agent Skills (v0.10.0) that adapt novels into playable games/interactive film-games: read the source into a SOURCE_BIBLE with chapter citations and adaptation red lines, compare gameplay and art plans, build a playable greybox and final build with local tools (Three.js, Blender, WeChat/Douyin mini-game toolchains, TapTap UrhoX+Lua, Godot/Unity, etc.), run fresh-player blind playtests and deliver design docs plus a playable project; supports web games, interactive film-games and WeChat/Douyin/TapTap mini-games. | Novel-to-game skill pack | 1,500 | 50 | 2026-12-31 | 72.0 | MIT |
| [QianBi-Novel](https://github.com/GLFzr/QianBi-Novel) | BYOK local web-fiction co-writing workbench combining structured worldbooks, deterministic regex gate checks, and three-layer review to guard long-form continuity. | Gated co-writing workbench (Desktop) | 54 | 9 | 2026-12-29 | 51.0 | MIT |
| [novel-workflow-skills](https://github.com/wind127/novel-workflow-skills) · License caution | Six Agent Skills for Chinese serial novel writing: worldbuilding, scene planning, drafting, continuity review, style revision and export checks. | Agent Skills | 2 | 13 | 2026-12-29 | 42.6 | Unverified |
| [FuFu](https://github.com/usagifufu/FuFu-Novel-Writing) · License caution | Long-form writing flow organizing research, worldbuilding, outlines, foreshadowing, chapters and review. | WorkBuddy skill pack | 5 | 4 | 2026-10-19 | 26.1 | Unverified |
| [novel-writing-framework](https://github.com/LAY-lgtm/novel-writing-framework) ★ | Turns outlining, chapter-by-chapter writing, self-checks and platform adaptation into an engineered writing method. | Methodology / agent skill | 291 | 0 | 2026-05-31 | 22.0 | MIT |
| [long-novel-writer](https://github.com/jiaw-Zh/long-novel-writer) · License caution | Organizes long serialization around layered summaries and story-fact management. | Long-form writing Skill | 94 | 0 | 2026-05-15 | 17.7 | Unverified |
| [Novel Writer Skill](https://github.com/xin-yi33/-novel-writer-skill) | Web-novel creation Skill spanning outlines, long-form memory, writer's-block helper and publishing flows, featuring an 8-dimension Chinese fiction craft and quality guide. | Skill pack | 3 | 0 | 2026-09-18 | 12.5 | MIT |

### Style extraction and voice modeling

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [xin-skills Novel Style Lock](https://github.com/oscar-wang-xin/xin-skills) | Extracts ten-dimensional style specifications and statistical prose baselines into runnable Agent Skills, bundling 139 style packs across Chinese web fiction and wuxia authors. | Skill pack | 66 | 27 | 2026-11-27 | 50.1 | MIT |
| [Writing Voice Skill](https://github.com/shannhk/writing-voice-skill) · License caution | Extracts writing-voice DNA via a 6-layer cognitive archaeology framework (surface patterns, psychological architecture, rhythms, syntax) into JSON profiles and markdown reports. | Skill | 32 | 1 | 2026-11-20 | 31.6 | Unverified |
| [WriterDNA](https://github.com/liangjfblue/writer-dna) · License caution | Dual-track style distiller (persona track and craft track) that builds a traceable style wiki from samples and compiles a personal writing Skill with runtime feedback overrides. | Skill distiller | 123 | 0 | 2026-04-13 | 18.1 | Unverified |
| [Style Alchemy](https://github.com/snowmays/style-alchemy) | Normalizes writing samples and distills five universal dimensions plus channel increments into a readable report, machine-readable style_profile.yaml, and a generated write-as Skill. | Skill package | 50 | 0 | 2026-05-15 | 15.6 | MIT |
| [ai-novel-workspace](https://github.com/cminn10/ai-novel-workspace) | Platform-agnostic AI novel workspace that extracts style guides across 9 general and 7 Chinese-specific dimensions, pairing a 4-tier rule hierarchy with consistency verification. | Workspace and Skill | 12 | 0 | 2026-02-25 | 9.7 | MIT |
| [style-extract-skill](https://github.com/atifmanzoorali/style-extract-skill) · License caution | Sample-free writing-voice extractor using a 15-question, 5-block editorial interview to output behavioral tone rules, a writer portrait, and an explicit Never Do This ban list. | Skill | 0 | 0 | 2026-05-13 | 1.9 | Unverified |

### Style revision, de-templating and quality checks

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [DeepSeek Harness Prose Standard](https://github.com/deepseek-ai/deepseek-harness) | DeepSeek's official `dsh-prose-standard` Skill inside the deepseek-harness repository: an editorial standard and review workflow for repo docs, JSDoc/code comments, test notes, READMEs, Agent Notes, prompts and UI copy that preserves every contract proposition while removing reasoning transcripts, repetition and decoration. | Repository-level prose-standard Agent Skill | 303,931 | 12,389 | 2027-01-01 | 99.7 | MIT |
| [Humanizer](https://github.com/blader/humanizer) | Checks and rewrites text against common AI writing features. | English polishing Skill | 86,632 | 75 | 2026-12-30 | 88.1 | MIT |
| [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) ★ | Diagnoses and rewrites templated AI style, with detect-only and in-place edit modes. | Agent Skill / checker | 7,144 | 297 | 2027-01-01 | 87.7 | MIT |
| [Humanize KR (im-not-ai)](https://github.com/epoko77-ai/im-not-ai) | Korean CLI skill that detects and rewrites translationese and mechanical parallelism across 10 categories and 85 sub-patterns without altering facts or numbers. | Korean humanizer CLI Skill | 7,250 | 141 | 2026-12-15 | 79.3 | MIT |
| [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) | An agent skill that makes LLMs write docs and replies in ASD-STE100 controlled English: short sentences, active voice, one meaning per word, plain by default and strict on request. | Controlled-English writing Skill | 4,965 | 58 | 2026-12-25 | 75.4 | MIT |
| [Sepia](https://github.com/Nanako0129/sepia) ★ | Repairs novel narrative structure before touching wording; rules for other genres apply by occasion. | Agent Skill | 4,284 | 107 | 2026-12-05 | 73.8 | MIT |
| [qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | Simplified Chinese humanizer skill that restructures phrasing to remove mechanical formulas and translationese while keeping facts, tone, and author voice intact. | Simplified-Chinese rewrite Skill | 1,271 | 36 | 2027-01-02 | 70.2 | MIT |
| [STE80 Humanizer](https://github.com/Dodaios/ste80-humanizer) | Two-pass rewrite: first strip the 26 AI tells from Wikipedia's Signs of AI writing list, then rebuild the sentences toward ASD-STE100 controlled English. | English rewrite Skill | 1,485 | 16 | 2026-12-21 | 63.2 | MIT |
| [novel-revision-checker](https://github.com/xgmt1234/novel-revision-checker) | Pre-delivery checks for Chinese web-novel revisions: word-count targets, sentence-identical rate against the original draft, longest identical span, repeated sentences, AI-cliché and emotion-label wording, and intro/body duplication, with reproducible pass/fail gates. | CLI / offline web checker / Agent Skill | 0 | 18 | 2026-12-30 | 40.8 | MIT |
| [Inkmoss AI Reducer](https://github.com/JunZhaoNathan/inkmoss-ai-reducer) | Bilingual Chinese-English de-AI writing skill: reviews manual-style prose, defensive hedging, false contrasts and translationese while keeping the author's judgement and evidence. | Agent Skill | 0 | 1 | 2026-12-09 | 23.0 | MIT |
| [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | Identifies and revises mechanical, vague AI expression patterns using Chinese-language rules. | Chinese polishing Skill | 26,075 | 0 | 2026-09-23 | 43.4 | MIT |
| [qifeng-writing](https://github.com/Yuriloll/qifeng-writing) ★ | Diagnoses factual, structural, narrative and language issues in Chinese posts and articles. | Chinese-writing Skill | 42 | 0 | 2026-08-31 | 19.4 | MIT |
| [llmlint](https://github.com/notnotype/llmlint) | Scans writing traces with rules, providing locatable issues for revision. | Text rule linter | 13 | 0 | 2026-08-15 | 14.4 | AGPL-3.0 |

### Screenplays, short-drama adaptation and film narration

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) | Open-source AI short-drama and motion-comic production platform combining an infinite canvas, scriptwriting, smart storyboarding, character & scene asset management, and image/video generation, with local deployment, bring-your-own-model, MCP and plugin extensibility. | Cross-platform desktop AI short-drama/motion-comic creation platform | 26,112 | 147 | 2026-12-31 | 88.0 | MIT |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | AI short-drama/motion-comic production skill pack for screenwriters and studios (12 Skills, v0.14.3): source analysis, episodic scripts, visual settings, image prompts and storyboards, video prompts, confirmed production, editing and review; maintains six Markdown documents (script, visual settings, storyboard, image prompts, video prompts, edit sheet) and checks cross-shot continuity locks and cross-document references. | Short-drama production skill pack | 6,572 | 135 | 2027-01-01 | 82.9 | MIT |
| [shuohao-skills](https://github.com/eternityspring/shuohao-skills) ★ | Seven short-drama production skills: novel-outline adaptation plans, novel-characters bibles, novel-art scene and prop bibles, novel-script screenplays, novel-staging opening blocking and novel-storyboard shot lists, plus standalone character-refs, which actually generates character reference images. | Short-drama production skill pack | 8,181 | 35 | 2026-12-29 | 75.4 | Apache-2.0 |
| [Story Architect (starc)](https://github.com/story-apps/starc) | Cross-platform C++/Qt screenwriting and story environment by the KIT Scenarist team, supporting scripts, novels, corkboard planning, Fountain, and Final Draft interchange. | Cross-platform screenwriting & story desktop app | 450 | 139 | 2026-12-30 | 73.3 | GPL-3.0 |
| [Video Recap Skills](https://github.com/zenstory-ai/video-recap-skills) | Video editing and recap skill pack for coding agents (2 Skills, v1.1.0: video-recap, video-reference): reads local videos/subtitles and supports four formats (high-energy beat montage 30-60s, original-dialogue fast cut 30-90s, fast-paced plot recap 1-2m, long multi-episode recap 15-40m) with screening, script writing, tight cuts, Demucs vocal separation, beat/spectrum alignment, landscape-to-portrait framing, YuNet/YOLOX person detection, voice/music mixing (-14 LUFS), Remotion kinetic text, hard subtitles and local QA review pages; exports editable Jianying/CapCut multi-track drafts (portrait framing, kinetic text, mixed audio and silent stems) and includes a reference-film analysis tool that writes spoiler-free notes. | Video recap and editing skill pack | 749 | 47 | 2026-12-31 | 69.2 | MIT |
| [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | Collection of 27 agentskills.io-compatible skills for screenwriting, television writing, and dramaturgy usable from Claude Code and OpenAI Codex. | Screenwriting & dramaturgy Agent Skills | 2,475 | 6 | 2026-11-24 | 54.3 | MIT |
| [Talking Head Script Skill](https://github.com/anvilreason/talking-head-script-skill) | Single-file Agent Skill (v4.9.0) for short-video talking-head scripts and verbatim voiceover copy: it uses Five Core Questions to lock audience and framing, separates 60:30:10 breakout/trust/private-conversion formats, combines 3–5 second hooks, two length modes (700–900 or 1,400–1,800 Chinese characters), de-AI spoken-language rules, platform-isolated CTAs and Xiaohongshu material guardrails into a spoken script, then outputs a uniformly formatted SimSun `.docx` for a teleprompter or print; works in Claude Code, Codex, Cursor, Antigravity and similar agents. | Talking-head script Agent Skill | 50 | 17 | 2026-12-25 | 52.9 | MIT |
| [juben / ai-juben](https://github.com/VanGong1999/juben) ★ | Assists film planning, screenplay creation and evaluation through professional agent workflows. | Screenplay agent platform | 209 | 9 | 2026-12-16 | 52.2 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) ★ | Guides an agent to drive a CLI for film-narration production. | Companion CLI Skill | 3,541 | 0 | 2026-07-05 | 31.8 | MIT |
| [ai-short-drama](https://github.com/Hao0321/ai-short-drama) | Plot design and screenplay creation skills for AI short dramas. | Screenwriting Skill | 96 | 0 | 2026-08-13 | 21.1 | MIT |

### Creative writing evaluation tools

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Longform Writing Bench](https://github.com/EQ-bench/longform-writing-bench) · License caution | Evaluates model creative planning, revision and short-to-medium story generation. | Research / evaluation tool | 51 | 0 | 2025-10-26 | 13.9 | Unverified |

## How to choose

- Want to open a tool and start writing: look at the novel workbenches; compare editing and review experience, model configuration and backup options.
- Want chapter-by-chapter writing as a repeatable pipeline: look at the creation agents and long-form skills; check state, foreshadowing and revision mechanisms first.
- Already have a manuscript and need revision: look at revision tools such as Sepia and avoid-ai-writing; general article rules do not always fit fiction.
- Want to turn a novel into a short drama: look at the screenplay and adaptation category; film narration is not an original screenplay.

More specific boundaries and sources are in [project details](docs/projects.md); creation stages and categorization are in [scope and taxonomy](docs/taxonomy.md).

## Rankings, data and maintenance

- [Balanced / stars / activity / recent-commit rankings](docs/rankings.md)
- [Ranking formula and limitations](docs/methodology.md)
- [Search process, project renames and seed mapping](docs/research.md)
- [Projects JSON](data/projects.json) · [Metrics JSON](data/metrics.json) · [Rankings CSV](data/rankings.csv)
- [Contributing guide](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py   # requires gh login or GH_TOKEN
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

GitHub Actions refreshes the metrics and rankings of included repositories daily. New projects, categories, feature and license judgments are updated only after manual review. When API queries come back incomplete, the previous full snapshot is kept.

## Licenses and acknowledgements

Original curation and scripts in this catalogue use the [MIT](LICENSE) license; linked projects follow their own licenses. Public source code, open-source claims in READMEs and GitHub-detected licenses must be read together with each project's additional terms. Unverified licenses are never defaulted to MIT.

The ranking and update implementation follows [awesome_bot](https://github.com/ZanePoe/awesome_bot). Discovery leads referenced [Awesome Novel Tools](https://github.com/yutingzhao1991/awesome-novel-tools) and [Awesome Novel Skills](https://github.com/UnderleveledBuilder/awesome-novel-skills); final descriptions were verified against the original repositories.

[Change records](record/) keep the original text as written at verification time (Chinese), so the source and wording of every judgment stay auditable.
