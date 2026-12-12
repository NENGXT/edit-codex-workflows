# 游戏广告剪辑与日语字幕校对

中文 · [日本語](README.ja.md) · [English](README.en.md)

我在剪辑中用的两套 Codex Skill。每套都附有实际案例、36 秒演示和试用指令。

## 达人游戏广告剪辑

我选表演、定剪点。Codex 逐句核对游戏动作、达人反应和字幕，返修后比对两版，排查误改。

《Whiteout Survival》有一次只要放大一张字幕卡。我让 Codex 逐张比对，确认 **47 张里只改了指定的那一张**。

**[查看剪辑 Skill](skills/edit-gameplay-ads/SKILL.md)** · [36 秒演示（MP4）](https://github.com/NENGXT/edit-codex-workflows/raw/refs/heads/main/examples/films/edit.mp4) · [看剪点和返修对比](docs/edit.md)

## 日语短剧字幕校对

Codex 按集生成带时码的字幕初稿，标出可能漏听的对白。我回到原镜头复听，结合表演定词，再核对字幕出现的时机。

我用《桜乱》第 3–10 集的 7 份源片整理出 **150 条候选字幕**。有一场戏里，角色在请人帮忙，答应给对方报酬。我把初稿的「ごめん」（抱歉）改成了「ご褒美」（奖励）。

**[查看字幕 Skill](skills/review-japanese-subtitles/SKILL.md)** · [36 秒演示（MP4）](https://github.com/NENGXT/edit-codex-workflows/raw/refs/heads/main/examples/films/dialogue.mp4) · [看原声、识别稿和修订](docs/dialogue.md)

## 在自己的项目里试

从 [skills](skills/) 里选一套，把整个文件夹复制到项目的 `.agents/skills/` 下。用 Codex 打开项目，提供对应素材，试试下面任一条指令。

**检查达人反应是否早于游戏画面**

```text
用 $edit-gameplay-ads 检查这版广告。找出达人先喊成功、画面才出现结果的地方。
列出对白起音、游戏动作首次出现的时码和修改建议。先别动时间线。
```

**查字幕漏句**

```text
用 $review-japanese-subtitles 对照本集视频和 SRT，找出有人说话却没有字幕的片段。
列出时码、听到的日语和需要我复听的地方。保留原稿。
```

实际剪辑需要连接编辑器，语音识别需要可用的听写工具。我的项目里分别用过 ChatCut 和 Whisper。

<details>
<summary>制作记录、工具与署名</summary>

- [逐轮制作对话](docs/conversations.md) · [制作与导出工具](docs/production.md) · [字幕识别实测](models/README.md)
- [拍摄提词片](skills/edit-gameplay-ads/references/tools.md#拍摄提词片) · [抠像与花字](skills/edit-gameplay-ads/references/picture.md) · [对白与混音](skills/edit-gameplay-ads/references/revision.md) · [工程与交付](skills/edit-gameplay-ads/references/delivery.md)
- [Codex Skill 使用说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
- 公开练习样音由 Fukujinzuke 录制，来自 Lingua Libre。[署名与许可](examples/speech/CREDITS.md)

</details>
