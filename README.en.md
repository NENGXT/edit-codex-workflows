# Game ad editing and Japanese subtitles with Codex

[中文](README.md) · [日本語](README.ja.md) · English

These two productions show the editing decisions I made, the steps I delegated to Codex, and the checks I ran before handing work over. I turned the repeatable parts into two Codex skills.

## Whiteout Survival · Japanese game ad

I edited and revised this Japanese game ad. I started with a portrait rough cut and timed each reaction to the gameplay. I then used Codex to adjust the inset, dialogue, and captions together at the timecodes I marked in review. Once we had settled the portrait edit, I adapted it to the requested landscape and 4:5 formats and checked each export.

[See the editing workflow and export checks](docs/edit.en.md) · [Game ad editing skill in Chinese](skills/edit-gameplay-ads/SKILL.md)

## 桜乱 · Japanese drama subtitles

Seven source files for episodes 3–10 yielded **150 draft cues**. The timecodes let me return to the exact shot when a line was hard to hear. I checked the performance and context before editing the words and cue timing.

[Watch the demo and read the case](docs/dialogue.en.md) · [Japanese subtitle review skill in Chinese](skills/review-japanese-subtitles/SKILL.md)

## Use a skill in your project

Copy the skill folder you need into your project’s `.agents/skills/`. Select the skill in Codex and provide the footage, current edit version, and delivery requirements. [Codex skill setup](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Production records and reproduction

- [Edit-session notes](docs/conversations.en.md) follow the instructions, output, and next revision.
- The [production tools in Chinese](docs/production.md) include subtitle rendering, export checks, and how the trilingual demos were made. The [subtitle reproduction guide in Chinese](models/README.md) includes a public practice sample and benchmark.
- The practice recording is by Fukujinzuke via Lingua Libre. [Credit and license](examples/speech/CREDITS.md)
