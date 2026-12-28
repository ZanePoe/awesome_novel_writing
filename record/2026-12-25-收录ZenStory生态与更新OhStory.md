# 2026-12-25 收录 ZenStory 生态与更新 Oh Story

- 帖子:<https://x.com/RachidSettas/status/2136429248055574830>
- 组织:<https://github.com/zenstory-ai>
- 许可:各仓库独立（Oh Story / Drama Skills / NovelToGame / Video Recap Skills / Oh Story DSH 为 MIT；ZenStory 根仓库为 AGPL-3.0，CLI 独立 MIT）

## 核验结论

帖子称「整个生态包含 6 个开源项目」，与组织当前 6 个功能仓库一致（另有一个 `.github` 组织主页仓库）：

| 项目 | 核验提交 | 版本/状态 | 快照 | 归类处理 |
|---|---|---|---|---|
| `zenstory-ai/oh-story` | `d1a6e91d39f381055a374bbe17ae895d6b6578c1` | Oh Story 0.14.0，14 Skills | 9,819 stars / 1,360 forks | 既有条目更新（`skills` / `core`） |
| `zenstory-ai/drama-skills` | `fd7aaa78515c11b13c53f8fffd3ad07f5dd19a25` | 0.14.3，12 Skills | 6,258 / 979 | 既有条目更新（`screenplay` / `adjacent`） |
| `zenstory-ai/oh-story-dsh` | `9846226c8e02252efa0e42c85f61521f87a8e2c4` | DSH 插件 0.2.0，4 个工作台 | 953 / 137 | 既有条目更新（`skills` / `core`） |
| `zenstory-ai/zenstory` | `76da22ea834bcb9298f086b15539ac7af93daf3f` | Web 工作台，内置 14 Skills | 134 / 50 | **新增**（`workspace` / `core`） |
| `zenstory-ai/novel-to-game` | `6f0898a074182f6153abbb62fd0b2911f9fa7276` | 0.10.0，5 Skills | 1,451 / 205 | **新增**（`skills` / `adjacent`） |
| `zenstory-ai/video-recap-skills` | `d52e6f6d6498503f13ae60861ce51587e015f872` | 1.1.0，2 Skills | 718 / 123 | **新增**（`screenplay` / `adjacent`） |

- **Oh Story 帖子说法基本属实**：14 Skills、扫榜、长短篇拆文、大纲细纲、正文、旧稿导入、审稿、发布资料、去 AI 味、封面；文件系统记忆 + `追踪/_tracking-state.json`，7 个角色与 62 份题材包（38 长篇 + 24 短篇），核心脚本 Node.js 18+ 零依赖，适配 Claude Code/Codex/Google Antigravity/OpenCode/ZCode/OpenClaw/Reasonix。原有条目停留在更名前提交 `0b5cf2a7`（2026-11-05），本次按最新提交重新核验并取消该过期边界。
- **Drama Skills**：12 Skills，v0.14.3，7 个带脚本 Skill 需 Python 3.9+，剪辑/测量需 ffmpeg/ffprobe，可选 Remotion；先预览再确认后调用付费外部媒体接口；README 含 HiAPI 赞助/专属注册链接。原有条目仅为 2026-11-05 旧提交，本次更新。
- **NovelToGame**：5 Skills，v0.10.0，输出可玩游戏与策划文档而非小说正文；支持网页、互动影游、微信/抖音小游戏、TapTap 制造（UrhoX+Lua）；安装需 Claude Code/Codex/Kimi Code 与 Node/npx；示例《西游记》《金瓶梅》为公版改编原型。作为 IP 改编相邻项保留（`skills` / `adjacent`）。
- **Video Recap Skills**：2 Skills（`video-recap`、`video-reference`），v1.1.0，四套片型（30–60s 混剪、30–90s 原声对白快剪、1–2m 快节奏解说、15–40m 跨集解说），默认本地运行，Python 3.10+ 与 ffmpeg/ffprobe；可导出剪映/CapCut 多轨草稿。作为影视解说相邻项保留（`screenplay` / `adjacent`）。
- **ZenStory Web 工作台**：根仓库 AGPL-3.0（Copyright 2024-2026 ZenStory），`apps/cli` 独立 MIT，ZenStory 名称/标识不在开源许可内；在线版需注册登录，自部署需 Docker 或 Node 20.19+/Python 3.12/pnpm 及 DeepSeek/MiniMax Key；可选 PostgreSQL/Redis、Resend、Google 登录、腾讯云语音、Prefect、Zpay。工作台含 14 个内置技能、按章保存与撤销、AI 记忆（约 32k 最近聊天 + 32k 相关稿件）、参考小说 TXT 拆解（≤30 万字）。
- **Oh Story DSH**：DSH 社区插件 v0.2.0（与 DeepSeek 官方无隶属/合作/背书关系），需 Node.js 24.22.3+/26.13.1+ 与 DSH 0.3.0-rc.4（也支持 rc.5/0.4.0-alpha.1）；四个工作台，随插件打包上述四套技能固定版本；媒体 Key 存本地 DSH 凭据存储且各项目共享，本机执行媒体工具；新增更新到 2026-12-25 提交。
- **帖子与官网数据的差异**：
  - 帖子说「近 60 种题材、追妻火葬场 404 / 世情打脸 332 / 宅斗宫斗 279 / 都市玄学 253 / 仙侠奇幻 234 / 都市反杀 219」。2026-12-25 访问 zenstory.ai/zh/research 的短篇页：追妻火葬场 404、世情打脸 332、宅斗宫斗 279、仙侠奇幻 234 与帖子一致；`nanpin-dushi-fansha` 为 80、`dushi-xuanxue` 为 81，与帖子 219/253 不一致；可能是统计口径或页面版本变化。
  - 帖子说官网公开「58 篇实战教程」，2026-12-25 访问 `/zh/guides` 的页面描述为「60 篇小说、短剧、游戏与视频实用方法」，非 58。
  - 上述故事原型图谱与指南是官网内容，不固定于 GitHub 提交，不在仓库内可离线数据；已在 Oh Story 边界中标注。
  - 帖子未点名的 `oh-story-dsh` 与 `zenstory` 工作台也在 6 个功能仓库中，本次一并更新/收录。
- **许可**：五套技能/插件仓库根 LICENSE 均为 MIT；ZenStory 根仓库为 AGPL-3.0，CLI 为 MIT 但品牌名/标识不在许可内；所有仓库的第三方模型、API、平台条款、示例素材与字体各自另计。未安装、未实跑。

## 校验

`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`；`locales/{en,es,fr,hi}/entries.json` 同步 6 个条目（3 改写 + 3 新增），非中文条目 CJK 检查为 0。
