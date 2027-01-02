🌐 [English](../../README.md) · **简体中文** · [Español](../es/README.md) · [हिन्दी](../hi/README.md) · [Français](../fr/README.md)

# awesome_novel_writing

**AI 小说写作、长篇创作 Agent、写作技能、文风修订与剧本改编项目合集。**

Curated AI novel-writing apps, long-form fiction agents, writing skills, revision tools, and screenplay workflows — with evidence-linked descriptions and reproducible GitHub maintenance rankings.

从灵感、设定与大纲，到章节、连续性检查、修订和改编，按实际创作环节寻找工具。收录重心是 GitHub 上可查看实现的项目，同时明确标注许可待核验与附加许可条件。

[分类目录](#分类目录) · [项目详表](docs/projects.md) · [排序视图](docs/rankings.md) · [方法](docs/methodology.md) · [检索记录](docs/research.md) · [贡献](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[灵感 / 世界观 / 人物] --> B[大纲 / 章节计划]
    B --> C[章节写作]
    C --> D[事实 / 伏笔 / 连续性检查]
    D --> E[文风修订 / 人工审稿]
    E --> C
    E --> F[剧本改编 / 影视解说]
```

图示是选型路径，各项目的覆盖范围不同。首版为精选起点，不声称穷尽全部项目；star 和开发活动不等于作品质量。

## 分类导航

[小说创作软件与工作台](#小说创作软件与工作台) · [自动写作 Agent 与创作引擎](#自动写作-agent-与创作引擎) · [长篇创作技能与方法框架](#长篇创作技能与方法框架) · [文风提炼与写作风格管理](#文风提炼与写作风格管理) · [文风修订、去模板化与质量检查](#文风修订去模板化与质量检查) · [剧本、短剧改编与影视解说](#剧本短剧改编与影视解说) · [创意写作评测工具](#创意写作评测工具)

## 当前收录

**68 个项目，覆盖全部 14 个去重后的参考项目。** 功能核验：2027-01-02；指标快照：`2027-01-02T09:16:19+00:00`（UTC）。

每类先按维护状态分层，再综合 star（40%）、90 天提交活动（35%）和最近默认分支提交（25%）排序。归档项目后置。**维护分不代表小说质量、文学水平或一键成书成功率。**

## 分类目录

`★` 表示用户提供的参考项目。每项只有一个主分类；软件、Skill、方法框架与评测工具分开比较。功能介绍来自公开文档，未安装执行第三方项目。

| 分类 | 数量 | 排序靠前的项目 |
| --- | --- | --- |
| 小说创作软件与工作台 | 19 | 书童 Pagekin、Biz Novel Studio、novelWriter |
| 自动写作 Agent 与创作引擎 | 7 | InkOS、Openwrite、Fibb |
| 长篇创作技能与方法框架 | 12 | Oh Story、chinese-novelist、webnovel-writer |
| 文风提炼与写作风格管理 | 6 | xin-skills 小说文风锁定、Writing Voice Skill、WriterDNA |
| 文风修订、去模板化与质量检查 | 13 | DeepSeek Harness Prose Standard、Humanizer、avoid-ai-writing |
| 剧本、短剧改编与影视解说 | 10 | Toonflow、drama-skills、shuohao-skills |
| 创意写作评测工具 | 1 | Longform Writing Bench |

### 小说创作软件与工作台

| 项目 | 用途 | 形态 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [书童 Pagekin](https://github.com/EthanYoQ/Pagekin) ★ | 从设定、章节蓝图到正文、审稿与修订的长篇写作工作台。 | 桌面应用 | 4,208 | 8,272 | 2027-01-02 | 89.0 | GPL-3.0 |
| [Biz Novel Studio](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant) ★ · 许可注意 | 围绕世界、角色、逐章写作与检查组织整本小说生产。 | 桌面 / 自托管工作台 | 3,994 | 1,590 | 2027-01-01 | 88.6 | AGPL-3.0 + 商用附加说明 |
| [novelWriter](https://github.com/saga-soft/novelWriter) | 使用类 Markdown 与轻量元数据语法编写长篇小说、分片文档与交叉引用的本地纯文本编辑器。 | 桌面应用（Markdown 式纯文本） | 3,309 | 416 | 2026-12-31 | 86.7 | GPL-3.0 |
| [Reveric 幻界](https://github.com/looplj/reveric) ★ · 许可注意 | 以智能体连接长篇小说、剧本改编、分镜、3D 导演台和剪辑流程的桌面创作工作台。 | 本地优先桌面创作工作台 | 1,298 | 594 | 2026-12-31 | 84.5 | AGPL-3.0 + Section 7 署名要求 |
| [StoryForge 故事熔炉](https://github.com/yuanbw2025/storyforge) | 覆盖小说创作、故事改编与互动体验的本地优先叙事工具。 | 创作工作台 | 1,138 | 5,896 | 2027-01-02 | 84.5 | MIT |
| [NeuroBook](https://github.com/notnotype/neuro-book) | 用编辑器、项目文件与可扩展工具组织长篇写作。 | 创作 IDE / 预览版 | 897 | 14,722 | 2027-01-02 | 83.6 | AGPL-3.0 |
| [Denova](https://github.com/alfredxw/denova) ★ | 把小说、互动故事、资料库和 Agent 工具放进同一工作区。 | 创作平台 | 1,119 | 283 | 2026-12-30 | 80.3 | Apache-2.0 |
| [ZenStory 工作台](https://github.com/zenstory-ai/zenstory) | 在浏览器中以对话直接读写项目文件的 AI 小说/短篇小说/短剧剧本工作台：左侧文件树、Markdown 编辑器与右侧写作 Agent 同屏；支持新建/改写大纲、角色卡、世界观与按章保存正文、选区去 AI 味对比、撤销，以及约 32k 最近聊天 + 32k 相关稿件上下文的 AI 记忆；内置 14 个技能（续写、短篇写作、开头、钩子、短剧改编/概要/分集、润色、节奏、去 AI 味、角色、世界观等），可导入/导出 SKILL.md；支持参考小说 TXT（≤30 万字）拆解；在线版 app.zenstory.ai 注册登录使用，也可按 AGPL-3.0 自部署，并通过 npx zenstory CLI 接入 Claude Code/Codex/OpenClaw 等外部 Agent。 | 对话式 Web 创作工作台 | 152 | 891 | 2026-12-29 | 76.4 | AGPL-3.0（根仓库）/ MIT（CLI） |
| [OpenFic](https://github.com/syrizelink/OpenFic) | 用设定、角色和可定制 Prompt / Agent 工作流支持长篇共创。 | 跨平台应用 | 1,379 | 100 | 2027-01-02 | 76.1 | Apache-2.0 |
| [Goink](https://github.com/sigpanic/goink) | 结合 Agent 写作决策、结构化记忆和写后状态检查的写作系统。 | 桌面应用 | 580 | 304 | 2026-12-14 | 74.6 | AGPL-3.0 |
| [易创 easy-writing](https://github.com/yilujian/easy-writing) ★ | 本地章节编辑、码字统计、AI 辅助创作与作品管理。 | 桌面应用 | 1,084 | 17 | 2026-12-23 | 62.9 | AGPL-3.0 |
| [Novel Studio](https://github.com/bbaz123/novel-studio) | 编辑器结合故事设定、角色状态、伏笔管理与连续性检查。 | 本地 Web 工作台 | 11 | 108 | 2026-12-27 | 58.5 | MIT |
| [AI Novel Generator](https://github.com/YILING0013/AI_NovelGenerator) | 把人物、关系、故事计划和正文放在项目里，生成候选后由人审阅保存。 | 本地工作台 | 6,767 | 5 | 2026-11-05 | 53.9 | AGPL-3.0 |
| [NovelClaw](https://github.com/iLearn-Lab/NovelClaw) | 以章节草稿、可检查运行、审稿和可编辑记忆组织长期创作。 | 自托管工作台 | 385 | 4 | 2026-12-26 | 52.9 | MIT |
| [Vela](https://github.com/heider-x/vela) | 把大纲、起草、重写和审阅与本地 RAG 资料库结合。 | 桌面 IDE | 595 | 10 | 2026-10-19 | 46.6 | GPL-3.0 |
| [51mazi 我要码字](https://github.com/xiaoshengxianjun/51mazi) | 小说编辑与创作辅助工具，包含 AI 写作及创作素材能力。 | 桌面应用 | 525 | 0 | 2026-08-31 | 28.1 | MIT |
| [青烛 ai-novelist](https://github.com/FlickeringLamp/ai-novelist) | 探索工具调用与人在回路的 AI 文本共创。 | 桌面创作工具 | 227 | 0 | 2026-07-25 | 23.0 | MIT |
| [xnovelist](https://github.com/giapnguyen74/xnovelist) | 在浏览器本地组织文稿，自选模型提供 AI 写作辅助。 | 浏览器本地应用 | 13 | 0 | 2026-06-08 | 11.7 | MIT |
| [Agnes Creative OS](https://github.com/MXD706/agnes) · 许可注意 | 覆盖世界观、角色、剧情、章节、审查与长期记忆的小说工作台。 | 本地工作台 | 3 | 0 | 2026-05-27 | 7.0 | 待核验 |

### 自动写作 Agent 与创作引擎

| 项目 | 用途 | 形态 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [InkOS](https://github.com/Narcooo/inkos) ★ | 支持故事规划、写作、审稿和修订的创作 Agent 系统。 | 创作 Agent / 工作台 | 11,943 | 98 | 2026-12-13 | 78.5 | AGPL-3.0 |
| [Openwrite](https://github.com/LiPu-jpg/Openwrite) | 以 AI 工作流组织小说创作、文风处理和内容审核。 | 创作引擎 | 1,160 | 181 | 2026-12-30 | 78.0 | Apache-2.0 |
| [Fibb](https://github.com/Ckokoski/Fibb) | 面向作者的本地优先自主写作代理，用自有模型 Key 串起调研、大纲、撰稿、修订、排版到宣发筹备。 | 本地优先自主写作 Agent | 143 | 73 | 2026-11-02 | 54.2 | MIT |
| [novel-harness / Storyteller](https://github.com/Dankular/Storyteller) · 许可注意 | 用故事设定、情节点、伏笔账本与连续性记录支持长篇分章写作。 | 写作 Harness | 0 | 0 | 2026-09-12 | 7.2 | 待核验 |
| [Novelist Agent](https://github.com/AxolDad/novelist) · 许可注意 | 用数据库记忆与多路审稿机制维护长篇中的人物、情节和语调。 | Agent 系统 / Alpha | 2 | 0 | 2026-01-06 | 4.3 | 待核验 |
| [Long-Novel-GPT](https://github.com/MaoXiaoYuZ/Long-Novel-GPT) · 许可注意 | 以大纲、章节与正文的分层扩写组织长篇小说生成。 | 长篇生成器 / Agent | 1,268 | 0 | 2025-11-05 | 25.1 | 待核验 |
| [Kimi Writing Agent](https://github.com/Doriandarko/kimi-writer) · 许可注意 | 使用模型规划、写作、管理文件并从上下文摘要恢复长篇创作。 | CLI / Agent | 604 | 0 | 2025-11-08 | 22.5 | MIT + 商用署名条款 |

### 长篇创作技能与方法框架

| 项目 | 用途 | 形态 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Oh Story](https://github.com/zenstory-ai/oh-story) | 面向编程 Agent 的网文写作技能包（14 个 Skill）：扫榜选材、长篇/短篇拆文、黄金三章与逐章大纲细纲、长短篇连载写作、旧稿导入续写、多视角审稿、发布资料、去 AI 味与封面生成；以文件系统保存设定/大纲/正文，并用 `_tracking-state.json` 维护伏笔、角色状态与作者真相/读者已知时间线。 | Agent 技能包 | 10,140 | 173 | 2027-01-02 | 86.1 | MIT |
| [chinese-novelist](https://github.com/PenglongHuang/chinese-novelist-skill) ★ | 通过问答、创作记忆和章节约束辅助中文小说创作。 | Agent Skill | 6,928 | 65 | 2026-12-31 | 78.8 | MIT |
| [webnovel-writer](https://github.com/lingfengQAQ/webnovel-writer) | 用分层规划、故事状态与检索支持长篇网文连载。 | Agent 插件 / 技能 | 8,329 | 24 | 2026-12-31 | 74.0 | GPL-3.0 |
| [webnovel-writer-opencode](https://github.com/lujih/webnovel-writer-opencode) | 将长篇网文工作流适配到 OpenCode，并增加写作管理能力。 | OpenCode 移植 / 扩展 | 234 | 218 | 2026-12-26 | 72.5 | GPL-3.0 |
| [Oh Story DSH](https://github.com/zenstory-ai/oh-story-dsh) | DeepSeek Harness（DSH）的开源社区插件（v0.2.0），把小说、短剧、互动游戏与视频解说四个可视化工作台装进 DSH Web：复用原生 Agent/会话/模型/权限审批，作品以普通 Markdown/JSON/媒体文件保存在本地工作区；随插件固定打包 Oh Story 0.14.0（14 Skills/7 Roles）、Drama Skills 0.14.3（12 Skills）、NovelToGame 0.10.0（5 Skills）与 video-recap-skills 1.1.0（2 Skills）；提供本地编辑与对话联动、短剧无限画布、游戏试玩沙箱、视频预览与解说词逐段改写、媒体生成 API 配置与密钥遮蔽。 | 可视化创作插件（DeepSeek Harness） | 973 | 65 | 2027-01-02 | 72.5 | MIT |
| [NovelToGame](https://github.com/zenstory-ai/novel-to-game) | 把小说改编为可玩游戏/互动影游的 5 个 Agent Skill（v0.10.0）：通读原著整理带章回出处与改编红线的 SOURCE_BIBLE、比选玩法与美术策划、用本机工具（Three.js、Blender、微信/抖音小游戏工具链、TapTap UrhoX+Lua、Godot/Unity 等）做可玩灰盒与正式构建、由独立新会话盲玩验收并产出策划文档与可玩工程；支持网页、互动影游及微信/抖音/TapTap 小游戏。 | 小说改编游戏技能包 | 1,500 | 50 | 2026-12-31 | 72.0 | MIT |
| [千笔一文 QianBi-Novel](https://github.com/GLFzr/QianBi-Novel) | BYOK 本地网文共写工作台，以条目化世界书、正则确定性复检门控与三层审校约束长篇设定一致性。 | 门控共写流水线工作台（桌面端） | 54 | 9 | 2026-12-29 | 51.0 | MIT |
| [novel-workflow-skills](https://github.com/wind127/novel-workflow-skills) · 许可注意 | 六个中文长篇连载创作 Agent Skills：设定、场景规划、正文起草、连续性审校、文风修订与导出校验。 | Agent Skills | 2 | 13 | 2026-12-29 | 42.6 | 待核验 |
| [FuFu 小说创作助手](https://github.com/usagifufu/FuFu-Novel-Writing) · 许可注意 | 组织研究、世界观、大纲、伏笔、章节和审校的长篇写作流程。 | WorkBuddy 技能包 | 5 | 4 | 2026-10-19 | 26.1 | 待核验 |
| [novel-writing-framework](https://github.com/LAY-lgtm/novel-writing-framework) ★ | 把大纲、逐章写作、自检和平台适配整理成工程化写作方法。 | 方法论 / Agent 技能 | 291 | 0 | 2026-05-31 | 22.0 | MIT |
| [long-novel-writer](https://github.com/jiaw-Zh/long-novel-writer) · 许可注意 | 围绕分层摘要和故事事实管理组织长期连载。 | 长篇写作 Skill | 94 | 0 | 2026-05-15 | 17.7 | 待核验 |
| [Novel Writer Skill 小说写作助手](https://github.com/xin-yi33/-novel-writer-skill) | 覆盖细纲、长篇记忆、卡文助手与自动发布的网文创作 Skill，特色在于内置 J1–J8 八大维度中文小说写作质量指南（四段结构/潜台词对话/白描留白/节奏波浪）。 | Skill 技能包 | 3 | 0 | 2026-09-18 | 12.5 | MIT |

### 文风提炼与写作风格管理

| 项目 | 用途 | 形态 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [xin-skills 小说文风锁定](https://github.com/oscar-wang-xin/xin-skills) | 基于正文样本量化统计与十维写作风格规范萃取小说文风锁定 Skill，覆盖番茄、金庸、古龙与网络文学名家等 139 个风格包。 | Skill 技能集 | 66 | 27 | 2026-11-27 | 50.1 | MIT |
| [Writing Voice Skill](https://github.com/shannhk/writing-voice-skill) · 许可注意 | 通过 6 层认知考古方法论分析任意文本的声音 DNA（表层模式、心理架构、潜意识节奏、句法指纹等），生成结构化 JSON 与风格分析报告。 | Skill 技能 | 32 | 1 | 2026-11-20 | 31.6 | 待核验 |
| [WriterDNA](https://github.com/liangjfblue/writer-dna) · 许可注意 | 从原始文章、聊天记录或参考作家语料中按「人格轨 + 技法轨」双轨蒸馏写作知识库，编译个人写作 Skill 并支持 L5 运行时纠错持久化。 | Skill 蒸馏工具 | 123 | 0 | 2026-04-13 | 18.1 | 待核验 |
| [写作风格炼金术 Style Alchemy](https://github.com/snowmays/style-alchemy) | 归一化一批中长文样本并自动提炼五通用维与场景增量维度，输出深度分析报告、机器可读 style_profile.yaml 与一键生成的 write-as-<id> Skill。 | Skill 技能包 | 50 | 0 | 2026-05-15 | 15.6 | MIT |
| [ai-novel-workspace](https://github.com/cminn10/ai-novel-workspace) | 平台无关的 AI 小说工作区：从样本文本提炼 9 通用维与 7 中文专属维风格指南，配合四级规则继承树与防吃书验证防止长篇风格漂移。 | 工作区与 Skill | 12 | 0 | 2026-02-25 | 9.7 | MIT |
| [style-extract-skill](https://github.com/atifmanzoorali/style-extract-skill) · 许可注意 | 针对缺少纯净样本的冷启动场景，通过 5 板块 15 个深度编辑访谈问题萃取作者真实声口，产出可执行语气准则与 Never Do This 禁用清单。 | Skill 技能 | 0 | 0 | 2026-05-13 | 1.9 | 待核验 |

### 文风修订、去模板化与质量检查

| 项目 | 用途 | 形态 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [DeepSeek Harness Prose Standard](https://github.com/deepseek-ai/deepseek-harness) | DeepSeek 官方 deepseek-harness 仓库内的 `dsh-prose-standard` Skill：为仓库文档、JSDoc/代码注释、测试说明、README、Agent Notes、Prompt 与 UI 文案规定按契约保留完整命题、删除推理过程/重复/装饰的编辑规范与审查流程。 | 仓库级写作规范 Agent Skill | 303,931 | 12,389 | 2027-01-01 | 99.7 | MIT |
| [Humanizer](https://github.com/blader/humanizer) | 根据常见 AI 写作特征检查并改写文本。 | 英文润色 Skill | 86,632 | 75 | 2026-12-30 | 88.1 | MIT |
| [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) ★ | 诊断并改写模板化 AI 文风，提供仅检测和原地编辑等模式。 | Agent Skill / 检查工具 | 7,144 | 297 | 2027-01-01 | 87.7 | MIT |
| [Humanize KR (im-not-ai)](https://github.com/epoko77-ai/im-not-ai) | 在不改动事实与数字前提下，按 10 大类 85 个子模式检测并改写韩文文本中翻译腔与机械排比的去 AI 味技能。 | 韩文去 AI 味 CLI Skill | 7,250 | 141 | 2026-12-15 | 79.3 | MIT |
| [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) | 让 LLM 用 ASD-STE100 受控英语写文档与回复：短句、主动语态、一词一义，默认通俗、按需严格。 | 受控英语写作 Skill | 4,965 | 58 | 2026-12-25 | 75.4 | MIT |
| [Sepia](https://github.com/Nanako0129/sepia) ★ | 先修复小说叙事结构，再处理词句；其他文体按场合采用规则。 | Agent Skill | 4,284 | 107 | 2026-12-05 | 73.8 | MIT |
| [去 AI 味 qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | 清理简体中文长文与段落中机械套路、翻译腔和过度工整表达，在保留事实与声口前提下自然改写。 | 简体中文改写 Skill | 1,271 | 36 | 2027-01-02 | 70.2 | MIT |
| [STE80 Humanizer](https://github.com/Dodaios/ste80-humanizer) | 两遍改写文本：先按 Wikipedia「AI 写作特征」清单清掉 26 个机器味套路，再按 ASD-STE100 受控英语重搭短句。 | 英文改写 Skill | 1,485 | 16 | 2026-12-21 | 63.2 | MIT |
| [novel-revision-checker](https://github.com/xgmt1234/novel-revision-checker) | 中文网文改稿交付前核查：字数目标、与原文整句相同率与最长相同片段、重复句、AI套话与情绪标签词、导语与正文重复，输出可复算的交付门槛结论。 | 命令行 / 离线网页检查器 / Agent Skill | 0 | 18 | 2026-12-30 | 40.8 | MIT |
| [Inkmoss AI Reducer](https://github.com/JunZhaoNathan/inkmoss-ai-reducer) | 中英双语去 AI 腔 Agent Skill：审查说明书腔、防御性写作、假对比与翻译腔，保留作者判断与证据。 | Agent Skill | 0 | 1 | 2026-12-09 | 23.0 | MIT |
| [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 以中文化规则识别和修订机械、空泛的 AI 表达模式。 | 中文润色 Skill | 26,075 | 0 | 2026-09-23 | 43.4 | MIT |
| [qifeng-writing](https://github.com/Yuriloll/qifeng-writing) ★ | 诊断中文推文和文章的事实、结构、叙事与语言问题。 | 中文写作 Skill | 42 | 0 | 2026-08-31 | 19.4 | MIT |
| [llmlint](https://github.com/notnotype/llmlint) | 用规则扫描写作痕迹，为修订提供可定位的问题。 | 文本规则检查器 | 13 | 0 | 2026-08-15 | 14.4 | AGPL-3.0 |

### 剧本、短剧改编与影视解说

| 项目 | 用途 | 形态 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) | 开源 AI 短剧与漫剧制作平台，融合无限画布、剧本创作、智能分镜、角色与场景资产管理、图像与视频生成，支持本地部署、自选模型、MCP 与插件扩展。 | 跨平台桌面端 AI 短剧/漫剧创作平台 | 26,112 | 147 | 2026-12-31 | 88.0 | MIT |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | 面向编剧与漫剧工作室的 AI 短剧/漫剧创作技能包（12 个 Skill，v0.14.3）：从原著/点子做原著分析、分集剧本、视觉设定、图片提示词与分镜、视频提示词、确认后生产、剪辑成片到审查；维护剧本/视觉设定/分镜/图片提示词/视频提示词/剪辑单六份 Markdown 文档，并自动检查跨镜连戏锁与跨文档引用。 | 短剧制作技能包 | 6,572 | 135 | 2027-01-01 | 82.9 | MIT |
| [shuohao-skills](https://github.com/eternityspring/shuohao-skills) ★ | 七个短剧制作技能：novel-outline 改编大纲、novel-characters 人物圣经、novel-art 场景与道具设定、novel-script 剧本、novel-staging 开场调度、novel-storyboard 分镜，外加独立可用的 character-refs 角色参考图生成。 | 短剧制作技能包 | 8,181 | 35 | 2026-12-29 | 75.4 | Apache-2.0 |
| [Story Architect (starc)](https://github.com/story-apps/starc) | KIT Scenarist 原班团队用 C++/Qt 开发的专业故事与编剧软件，支持剧本、小说、卡片大纲、Fountain 与 Final Draft 互导。 | 跨平台桌面编剧与故事软件 | 450 | 139 | 2026-12-30 | 73.3 | GPL-3.0 |
| [Video Recap Skills](https://github.com/zenstory-ai/video-recap-skills) | 面向编程 Agent 的视频剪辑与解说技能包（2 个 Skill，v1.1.0：video-recap、video-reference）：读取本地视频/字幕，按四套片型（高燃卡点混剪 30–60s、原声对白快剪 30–90s、快节奏剧情解说 1–2m、长篇跨集连续解说 15–40m）做拉片、写稿、精剪、Demucs 人声分离、频谱卡点、横转竖构图、YuNet/YOLOX 人脸与人体检测、配音混音（-14 LUFS）、Remotion 花字、硬字幕与本地 QA 看片报告；可导出可继续精修的剪映/CapCut 多轨草稿（保留竖屏构图、花字、混音轨与静音分轨），并提供参考片拆解工具生成无剧透参考笔记。 | 视频解说与剪辑技能包 | 749 | 47 | 2026-12-31 | 69.2 | MIT |
| [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | 遵循 agentskills.io 标准的 27 项编剧、电视剧写作与戏剧构作技能集，支持 Claude Code 与 Codex。 | 编剧与戏剧构作 Agent Skills 集 | 2,475 | 6 | 2026-11-24 | 54.3 | MIT |
| [Talking Head Script Skill](https://github.com/anvilreason/talking-head-script-skill) | 面向短视频口播文案与逐字稿的单文件 Agent Skill（v4.9.0）：以“灵魂五问”锁定受众与口径，按 60:30:10 区分破圈流量款/专业信任款/私域转化款，用 3–5 秒钩子、双模式篇幅（700–900 字或 1,400–1,800 字）、去 AI 味口语规则、分平台 CTA 隔离与小红书素材红线写成口播稿，并按统一宋体版式输出 `.docx` 供提词器或打印；支持 Claude Code、Codex、Cursor、Antigravity 等 Agent。 | 口播文案 Agent Skill | 50 | 17 | 2026-12-25 | 52.9 | MIT |
| [juben / ai-juben](https://github.com/VanGong1999/juben) ★ | 以专业 Agent 工作流辅助影视策划、剧本创作与评估。 | 剧本 Agent 平台 | 209 | 9 | 2026-12-16 | 52.2 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) ★ | 指导 Agent 调用 CLI 完成影视解说制作。 | CLI 配套 Skill | 3,541 | 0 | 2026-07-05 | 31.8 | MIT |
| [ai-short-drama](https://github.com/Hao0321/ai-short-drama) | 面向 AI 短剧的剧情设计与剧本创作技能。 | 编剧 Skill | 96 | 0 | 2026-08-13 | 21.1 | MIT |

### 创意写作评测工具

| 项目 | 用途 | 形态 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Longform Writing Bench](https://github.com/EQ-bench/longform-writing-bench) · 许可注意 | 评测模型的创意规划、修改与短中篇故事生成。 | 研究 / 评测工具 | 51 | 0 | 2025-10-26 | 13.9 | 待核验 |

## 如何选择

- 想先打开软件写作：看小说工作台，比较编辑与审稿体验、模型配置和备份方式。
- 想把分章写作做成可重复流程：看创作 Agent 与长篇技能，优先检查状态、伏笔和修订机制。
- 已经有正文，需要改稿：看 Sepia、avoid-ai-writing 等修订工具；一般文章规则不一定适合小说。
- 想把小说改成短剧：看剧本与改编分类；影视解说不等于原创剧本。

更具体的边界与来源见 [项目详表](docs/projects.md)，创作环节与分类见 [分类标准](docs/taxonomy.md)。

## 排序、数据与维护

- [综合 / Star / 活跃度 / 最近提交排序](docs/rankings.md)
- [排序公式与局限](docs/methodology.md)
- [检索过程、项目更名和种子映射](docs/research.md)
- [数据 JSON](../../data/projects.json) · [指标 JSON](../../data/metrics.json) · [排序 CSV](../../data/rankings.csv)
- [贡献指南](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py   # 需要 gh 登录或 GH_TOKEN
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

GitHub Actions 每日刷新已收录仓库的指标与排序。新增项目、分类、功能及许可判断经过人工核验后更新。API 查询不完整时保留上一份完整快照。

## 许可与致谢

本目录原创整理与脚本采用 [MIT](../../LICENSE)，链接到的项目依各自许可。公开源码、README 的开源宣称和 GitHub 识别出的许可证需要结合项目附加说明阅读。未核验的许可不会默认写成 MIT。

排序与更新实现沿用 [awesome_bot](https://github.com/ZanePoe/awesome_bot)。发现线索参考 [Awesome Novel Tools](https://github.com/yutingzhao1991/awesome-novel-tools) 和 [Awesome Novel Skills](https://github.com/UnderleveledBuilder/awesome-novel-skills)，最终介绍回到原始仓库核验。

[变更记录](../../record/) 保留核验当时的原文（中文），用于审计每条判断的来源和当时的措辞。
