# Gameplay ad editing and Japanese subtitle review

[中文](README.md) · [日本語](README.ja.md) · English

I use these two Codex skills when editing video. Each comes with a real project, a 36-second demo and a prompt to try. The skill files are in Chinese.

## Gameplay ads with on-camera creators

I choose the takes and cut points. Codex checks each reaction and caption against the gameplay, then compares revisions for unintended changes.

One revision of a *Whiteout Survival* ad called for a single caption to be larger. I had Codex compare **all 47 captions**. Only the requested one changed.

**[Editing skill](skills/edit-gameplay-ads/SKILL.md)** · [36-second demo (MP4)](https://github.com/NENGXT/edit-codex-workflows/raw/refs/heads/main/examples/films/edit-en.mp4) · [See the cuts and revisions](docs/edit.en.md)

## Japanese short drama subtitles

Codex drafts timed subtitles for each episode and flags possible omissions. I listen again in context, settle the wording and check when each cue appears.

For episodes 3–10 of *桜乱*, seven source files yielded **150 draft cues**. In one scene, a character offers a reward for help. That context led me to change the draft’s 「ごめん」 (“sorry”) to 「ご褒美」 (“a reward”).

**[Subtitle skill](skills/review-japanese-subtitles/SKILL.md)** · [36-second demo (MP4)](https://github.com/NENGXT/edit-codex-workflows/raw/refs/heads/main/examples/films/dialogue-en.mp4) · [Compare the audio, transcript and revision](docs/dialogue.en.md)

## Try a skill on your footage

Choose a folder in [skills](skills/) and copy the whole folder into your project’s `.agents/skills/` directory. Open the project in Codex, provide the relevant files and try one of these prompts.

**Find reactions that come too early**

```text
Use $edit-gameplay-ads to find moments where the creator celebrates before the result is visible.
List when the line starts, when the result appears and how to fix the timing.
Leave the timeline untouched.
```

**Find missing subtitles**

```text
Use $review-japanese-subtitles to compare this episode with its SRT and find speech with no subtitles.
List timecodes, the Japanese you hear and any lines I should replay.
Keep the original file intact.
```

Editing requires access to a video editor. Transcription requires a speech recognition tool. I used ChatCut and Whisper in these projects.

<details>
<summary>Production notes, tools and credits</summary>

- [Editing sessions](docs/conversations.en.md) · [Production tools (Chinese)](docs/production.md) · [Transcription tests (Chinese)](models/README.md)
- Editing guides in Chinese · [Cue videos](skills/edit-gameplay-ads/references/tools.md#拍摄提词片) · [Compositing and captions](skills/edit-gameplay-ads/references/picture.md) · [Dialogue and mixing](skills/edit-gameplay-ads/references/revision.md) · [Handoff and export](skills/edit-gameplay-ads/references/delivery.md)
- [Codex skill setup](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
- Practice recording by Fukujinzuke via Lingua Libre. [Credits and license](examples/speech/CREDITS.md)

</details>
