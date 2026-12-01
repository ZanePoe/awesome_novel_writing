# 2026-12-02 复核并更新 shuohao-skills 条目

用户要求把 <https://github.com/eternityspring/shuohao-skills> 加入本合集。核对后确认它**早已收录**：`data/projects.json` 中 `eternityspring/shuohao-skills`，分类「剧本、短剧改编与影视解说」(`screenplay`)、`scope: adjacent`、`seed: true`（属于 2026-11-05 的用户参考项目），首版只有一条证据固定在提交 `5612d2a0bd5f19d978c3ee19d1e42840335e3b4b`。因此本次不新增条目，而是把这条陈旧记录按当前 README 复核重写。

## 更新内容

| 字段 | 旧 | 新 |
| --- | --- | --- |
| `evidence_commit` | `5612d2a0…` | `8af10e0ea1a550e4575666884f4deef780bf38ff`（当前默认分支头） |
| `evidence` | README L5 一条 | README L48、L98、L186、L188、L190 五条 |
| `reviewed_at` | 2026-11-05 | 2026-12-02 |
| `description` | 「从小说改编大纲、人物和剧本延伸到场面调度与分镜交付」 | 逐个列出七个技能与其产物 |
| `boundary` | 「主方向是小说改编和短剧制作；图像、视频生成有额外工具依赖」 | 写清依赖、语言、交接缺口与导流 |
| `license_review.source` | `api.github.com/repos/…/license` | 固定在 `8af10e0e…` 的 `LICENSE` blob（Apache-2.0，11,359 字节） |

分类、`scope`、`form`、`seed` 不变；四语 `locales/{en,es,hi,fr}/entries.json` 同步重写 `description`/`form`/`boundary`/`license_label`/`license_note`，`zh` 回落 `data/projects.json`。

## 复核到的事实（均取自固定提交的 README）

- 现在是 **七个技能**：六个生产环节 `novel-outline`、`novel-characters`、`novel-art`、`novel-script`、`novel-staging`、`novel-storyboard`，加独立可用的 `character-refs`（真的生成角色参考图），不再是「大纲—人物—剧本—分镜」四步（L46–L48、L67–L75）。
- 依赖很轻：Node ≥18、脚本只用标准库、无 npm 依赖；用当前会话额度、**不需要 API key**；只有 `character-refs` 需要图像模型（自有 ComfyUI 的 Qwen Image、codex 本地图或 OpenAI 密钥）（L183–L188）。
- **中文优先**：`novel-characters` 对英文原著也产出中文人物档案，报告界面默认中文，`render --lang en` 才出英文（L77、L190）。
- 交接缺口由作者自陈：分镜**尚未自动导入** `staging.json`，要人工把每场开场调度句复制进首个 segment（L98）；一页汇总器只覆盖 outline/characters/art/script/storyboard 五份报告，不含 staging 报告与 character-refs 画廊（L102）。
- 时长上限：segment 单次生成 ≤15 秒、cut 2–5 秒（L75）。
- 安装用 symlink 装入 Claude Code 与 Codex，`git pull` 即生效（L156–L164）。
- 商业化痕迹：README 顶部有赞助商 APIMart 导流链接、作者付费产品 Reelbench Studio 与微信「赛博班底」小程序、Ko-fi 打赏与求职信息（L13–L40）。技能本身 Apache-2.0 免费开源，这些不影响许可，但记录在案。
- 指标：7,398 Stars、1,050 forks、90 天 54 次提交（近 30 天 1 次）、最后提交 2026-11-09；无 release。

## 校验

`python scripts/refresh_metrics.py` → 59/59；`python scripts/build.py` → 16 个生成文件、59 个项目、5 语；`python -m unittest discover -s tests` → Ran 23 tests, OK；`python scripts/build.py --check` 幂等。
