---
name: "Stickman Skill"
genre: "video-gen"
url: "https://github.com/krishnagoswami52/stickman-skill"
flags: ["unverified"]
risk_notes: "READMEは無料プラン対応と説明する一方、長い動画では利用制限に達する可能性を記載している。生成時間・音声品質は作者の報告であり、独立実測は未実施。"
repo: "krishnagoswami52/stickman-skill"
stars: 164
forks: 36
open_issues: 2
size_kb: 1680
language: "Python"
created: "2026-11-10"
updated: "2026-11-10"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2133721153546097117"]
fetched_at: "2026-12-25T01:32:35.214955+00:00"
---

# Stickman Skill

## 出来ること

- Claudeに題材や台本を渡し、2D・3Dの棒人間動画をMP4にレンダリングするスキル。絵コンテのプレビュー、効果音、ナレーションの組み込みを作者が説明している。音声はKokoroで生成でき、既存のMP3にも動画を合わせられる。

## 目的・背景

- コードによる棒人間アニメーション制作をClaudeから操作するためのスキル。作者は既存のstickman-skillを基に、音声合成機能を追加したと説明している。

## 依存関係

- READMEによるとPython、ffmpeg、Playwright経由のChromium、numpy、scipy、Pillowを使用する。3DではNodeも必要。音声合成にはkokoro-onnxと約350 MBの音声モデルを使用し、espeak-ngも導入される。

## 実行条件

- Windows、macOS、Linux対応と作者は記載。Claude CodeではPython 3が必要で、音声合成用kokoro-onnxはPython 3.10～3.13を要求すると説明している。Claudeアプリではファイル作成・編集のコード実行機能を有効にする。音声モデルは初回ダウンロード後にオフライン利用可能との記載がある。

対応言語: 音声合成では米英英語とヒンディー語の音声を記載。ヒンディー語はデーヴァナーガリー文字を読み、ローマ字表記のHinglishはClaudeが変換すると説明。（出典: https://github.com/krishnagoswami52/stickman-skill）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claudeアプリまたはclaude.aiでstickman.zipを展開せずに取得し、Customize > Skills > Create skill > Upload a skillから登録して有効化する。新しいチャットで `/stickman a 30 second story about a lighthouse keeper who finds a message in a bottle, with voiceover` と入力する。Claudeの案内に沿って映像形式や音声、絵コンテの有無を選ぶ。

## 変更履歴

- 2026-12-25: 初回登録
