---
name: "vintageJS"
genre: "other"
url: "https://github.com/rendro/vintageJS"
repo: "rendro/vintageJS"
license: "MIT"
stars: 845
language: "TypeScript"
created: "2011-03-07"
updated: "2026-11-07"
forks: 111
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 4339
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/dextune/status/2120818903316402522"]
fetched_at: "2026-12-06T16:41:30.830458+00:00"
---

# vintageJS

## 出来ること

- HTML5 canvasを使って画像にレトロ／ビンテージ風エフェクトを適用するTypeScriptライブラリ。READMEではbrightness、contrast、saturation、vignette、lighten、sepia、gray、grain、lightLeakなどの設定を説明している。READMEによるとgrainは画像サイズに応じてスケールし、実行ごとに同一になる。

## 目的・背景

- 画像サイズの異なるプレビューとフルサイズ画像で一貫したgrain表現を得ることを目的とする、とREADMEは説明している。効果の品質や実用性は独立検証していない。

## 依存関係

- READMEはnpmによるインストールを案内している。実行時依存関係の詳細は添付READMEに記載がない。

## 実行条件

- READMEではブラウザーのcanvas対応を案内している。Web WorkerではImageBitmapまたはOffscreenCanvasを入力に使い、出力はOffscreenCanvasとなる。ピクセル単位でエフェクトを適用するため、大きな写真ではメインスレッドをブロックし得るとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install vintagejs で導入し、vintagejs('./path/to/picture.jpg', { brightness: 0.2 }) を呼び出す。返されるPromiseの結果に対してgenImage()を呼び、生成画像を表示できる。Web WorkerではREADMEの例に従い、ImageBitmapをworkerへ渡し、vintagejs(bitmap, effect)を実行する。

## 変更履歴

- 2026-12-06: 初回登録
