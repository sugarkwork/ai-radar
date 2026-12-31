---
name: "Sprite Lift"
genre: "other"
url: "https://github.com/PIXLORA-IO/sprite-lift"
repo: "PIXLORA-IO/sprite-lift"
license: "MIT"
stars: 7
language: "TypeScript"
created: "2026-12-23"
updated: "2026-12-27"
forks: 1
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 5584
archived: false
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/dextune/status/2137836042212319498"]
fetched_at: "2026-12-31T22:09:30.219477+00:00"
---

# Sprite Lift

## 出来ること

- 装飾付きゲーム素材シートまたはゲーム画面のスクリーンショットを処理し、透明PNGの切り抜き、座標や設定を含むJSONマニフェスト、任意のQAオーバーレイやコンタクトシートを出力する。シート処理では背景・グリッド線・フレーム・ラベル等を除去して近接パーツをグループ化し、シーンモードではオブジェクトを分割する。README記載の機能説明であり、独立した実機評価ではない。

## 目的・背景

- 装飾要素を含む素材シートやゲーム画面から、素材として扱いやすい透過画像を切り出すためのCLIおよびTypeScriptライブラリ。READMEはオフライン処理、外部AI API不要と説明している。

## 依存関係

- READMEによると実行時依存は `pngjs` と `commander` の2つで、ネイティブ依存はない。

## 実行条件

- Node.js 18以上。READMEにはWindows、macOS、Linuxで同じ動作をする内部glob展開の説明がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 18以上の環境で `npx sprite-lift sheet.png` を実行すると、入力の隣に `sheet-sprites/` を作成し、切り抜きPNGと `manifest.json` を出力する。出力先とQAオーバーレイを指定する例は `npx sprite-lift sheet.png -o ./sprites --overlay --contact-sheet`。

## 変更履歴

- 2026-12-31: 初回登録
