# 广告剪辑与日语字幕 · Codex 制作案例

中文 · [日本語](README.ja.md) · [English](README.en.md)

我把做片时反复用到的判断、操作和检查写成了两套 Codex Skill。这里用两件真实作品说明方法怎么来的，也提供可以复用的步骤和样例。

## Whiteout Survival · 日语游戏广告

我把演员的「できた！」放在游戏第一次出料之后，让观众先看见结果，再听到反应。返修时把小窗、对白和字幕一起核对，导出后再检查成片的起音和时长。

[看广告案例与演示](docs/edit.md) · [打开达人游戏实况广告剪辑 Skill](skills/edit-gameplay-ads/SKILL.md)

## 《桜乱》· 日语短剧字幕

第 3–10 集的 7 份源片先按集整理出 **150 条候选字幕**。听不清的句子可以按时间码回到镜头。复听和确认角色语境后，我再定词、调整字幕入点。

[看短剧案例与演示](docs/dialogue.md) · [打开日语短剧字幕校对 Skill](skills/review-japanese-subtitles/SKILL.md)

## 在自己的项目中使用

把需要的 Skill 目录复制到制作项目的 `.agents/skills/`，在 Codex 中点名使用它，再提供对应片源、当前版本和交付要求。[Codex Skill 使用说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 制作证据与复现

- [逐轮制作记录](docs/conversations.md)收录当时给的指令、输出和下一轮修改。
- [制作工具](docs/production.md)包括字幕压制、导出核验、三语解说和模板。短剧的[本地识别方法](models/README.md)附可复跑的样音和数据。
- 公开练习样音取自 Lingua Libre，由 Fukujinzuke 录制。[署名与许可](examples/speech/CREDITS.md)
