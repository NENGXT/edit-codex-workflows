# ゲーム広告編集と日本語字幕 · Codex Skills

[中文](README.md) · 日本語 · [English](README.en.md)

編集や試写で繰り返し使う判断基準を、二つの Codex Skill にまとめました。手順書は中国語で、制作事例は日本語で読めます。

## [出演者のリアクションを生かしたゲーム広告編集](skills/edit-gameplay-ads/SKILL.md)

撮影前に台本とプレイ映像を照合し、セリフを表示する撮影用のガイド動画をまとめて作ります。編集では、エリアが解放された瞬間や最初の報酬を受け取ったフレームに、出演者のワイプ、セリフ、字幕を合わせます。修正時は元の音声と聞き比べて語尾の欠けを防ぎ、切り抜きの輪郭やテロップの動きを書き出し後にも確認します。

[撮影用ガイド動画](skills/edit-gameplay-ads/references/tools.md#拍摄提词片) · [合成とテロップ](skills/edit-gameplay-ads/references/picture.md) · [セリフと整音](skills/edit-gameplay-ads/references/revision.md) · [プロジェクトの引き継ぎと書き出し](skills/edit-gameplay-ads/references/delivery.md)

[制作事例 · Whiteout Survival 日本向けゲーム広告](docs/edit.ja.md)

## [日本語ショートドラマの字幕校正](skills/review-japanese-subtitles/SKILL.md)

各話のタイムコード付き字幕案を一括で作り、元の映像に戻ってセリフの抜けや聞き取りにくい箇所を確認します。芝居や前後の文脈を踏まえて表記を決め、字幕の入りを発話に合わせます。

[制作事例 · 『桜乱』第3〜10話、素材7本から字幕候補150件](docs/dialogue.ja.md)

## 自分のプロジェクトで使う

使いたい Skill のフォルダを、制作プロジェクトの `.agents/skills/` にコピーします。Codex でその Skill を指定し、素材、現在の編集版、納品要件を渡してください。[Codex Skill の設定方法](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 制作記録と再現資料

- [編集セッションの記録](docs/conversations.ja.md)には、指示、出力、次の修正を残しています。
- [制作ツール（中文）](docs/production.md)には、字幕の焼き込み、書き出しの検証、三言語の解説映像の作り方をまとめています。[字幕の実測と再現手順（中文）](models/README.md)には練習用の公開音源があります。
- 練習音源は Lingua Libre の Fukujinzuke 氏による録音です。[クレジットとライセンス](examples/speech/CREDITS.md)
