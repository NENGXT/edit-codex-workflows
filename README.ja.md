# ゲーム広告の編集と日本語字幕の校正

[中文](README.md) · 日本語 · [English](README.en.md)

私が映像編集で使っている2つの Codex スキルです。それぞれに制作事例、36秒のデモ、試せる指示文を添えました。スキル本体は中国語で書いています。

## ゲーム実況広告の編集

私がテイクとカットの位置を決め、Codex がセリフごとにゲームの動きと出演者の反応、字幕のタイミングを照合します。修正後は前の版と比べ、意図しない変更がないか確認します。

『Whiteout Survival』の広告で、テロップを1枚だけ大きくする依頼がありました。Codex で **全47枚** を照合し、残りの46枚に変更がないことを確認しました。

**[編集スキル](skills/edit-gameplay-ads/SKILL.md)** · [36秒のデモ（MP4）](https://github.com/NENGXT/edit-codex-workflows/raw/refs/heads/main/examples/films/edit-ja.mp4) · [カット位置と修正前後の比較](docs/edit.ja.md)

## 日本語ショートドラマの字幕校正

Codex が各話のタイムコード付き字幕案を作り、セリフが抜けていそうな箇所を挙げます。私がその場面を聞き直し、芝居に合わせて表記と字幕の入りを決めます。

『桜乱』第3〜10話では、7本の素材から **150件の字幕候補** を作りました。協力を頼む相手にお礼を約束する場面で、文脈に合わせて初稿の「ごめん」を「ご褒美」に直しました。

**[字幕スキル](skills/review-japanese-subtitles/SKILL.md)** · [36秒のデモ（MP4）](https://github.com/NENGXT/edit-codex-workflows/raw/refs/heads/main/examples/films/dialogue-ja.mp4) · [現場音、文字起こし、修正後の字幕を比較](docs/dialogue.ja.md)

## 自分の素材で試す

[skills](skills/) から使いたいフォルダを選び、プロジェクトの `.agents/skills/` にフォルダごとコピーします。Codex でプロジェクトを開き、素材を指定して、次の指示文を試してください。

**リアクションが早すぎる箇所を探す**

```text
$edit-gameplay-ads で、ゲームの結果が映る前に出演者が喜んでいる箇所を探してください。
セリフの開始時刻、結果が初めて映る時刻、修正案を一覧にしてください。
タイムラインは変更しないでください。
```

**字幕の抜けを探す**

```text
$review-japanese-subtitles で本編と SRT を照合し、声は聞こえるのに字幕がない箇所を探してください。
タイムコード、聞き取れた日本語、私が聞き直す箇所を一覧にしてください。元の字幕は残してください。
```

実際の編集には動画編集ソフトとの接続が、文字起こしには音声認識ツールが必要です。これらの事例では ChatCut と Whisper を使いました。

<details>
<summary>制作記録、ツール、クレジット</summary>

- [編集時のやり取り](docs/conversations.ja.md) · [制作ツール（中国語）](docs/production.md) · [音声認識の検証（中国語）](models/README.md)
- 編集ガイド（中国語） · [撮影用ガイド動画](skills/edit-gameplay-ads/references/tools.md#拍摄提词片) · [合成とテロップ](skills/edit-gameplay-ads/references/picture.md) · [セリフと整音](skills/edit-gameplay-ads/references/revision.md) · [納品と引き継ぎ](skills/edit-gameplay-ads/references/delivery.md)
- [Codex スキルの設定方法](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
- 練習用音声は Lingua Libre で Fukujinzuke 氏が録音したものです。[クレジットとライセンス](examples/speech/CREDITS.md)

</details>
