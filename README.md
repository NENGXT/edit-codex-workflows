# 广告剪辑与日语字幕 · Codex Skills

中文 · [日本語](README.ja.md) · [English](README.en.md)

我把剪辑和审片时反复用到的判断写成了两套 Skill。下面可以直接打开工作流程，也可以从实际项目看我怎样使用它们。

## [达人游戏广告剪辑](skills/edit-gameplay-ads/SKILL.md)

拍摄前，按脚本和游戏素材批量做提词片。剪辑时，先找到解锁、收钱等动作发生的那一帧，再对齐达人小窗、对白和字幕。返修时对照原拍听完句尾，检查抠像边缘和花字，最后回看导出的成片。

[拍摄提词片](skills/edit-gameplay-ads/references/tools.md#拍摄提词片) · [抠像与花字](skills/edit-gameplay-ads/references/picture.md) · [对白与混音](skills/edit-gameplay-ads/references/revision.md) · [工程与交付](skills/edit-gameplay-ads/references/delivery.md)

[制作案例 · Whiteout Survival 日语游戏广告](docs/edit.md)

## [日语短剧字幕校对](skills/review-japanese-subtitles/SKILL.md)

按集生成带时码的字幕初稿，回到原镜头排查漏句、复听难句。我结合表演和语境定词，再看字幕是否跟上了说话的节奏。

[制作案例 · 《桜乱》第 3–10 集，7 份源片、150 条候选字幕](docs/dialogue.md)

## 在自己的项目中使用

把需要的 Skill 目录复制到制作项目的 `.agents/skills/`，在 Codex 中点名使用它，再提供对应片源、当前版本和交付要求。[Codex Skill 使用说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 制作证据与复现

- [逐轮制作记录](docs/conversations.md)收录当时给的指令、输出和下一轮修改。
- [制作工具](docs/production.md)包括字幕压制、导出核验、三语解说和模板。短剧的[本地识别方法](models/README.md)附可复跑的样音和数据。
- 公开练习样音取自 Lingua Libre，由 Fukujinzuke 录制。[署名与许可](examples/speech/CREDITS.md)
